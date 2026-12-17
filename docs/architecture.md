# Architecture

This document holds the product tree, the module responsibilities, the ports
and their adapters, the external dependencies and the failure modes of
`stream-consumers`. [operations.md](operations.md) covers configuration,
running, monitoring and troubleshooting; [decisions.md](decisions.md) records
why the structure is as it is.

## Product tree

The product is a Python package `stream_consumers` with one console entry
point, `stream-consumers`, and four layers. The domain and the application
services hold the logic; the adapters hold every connection to the outside
world; one module wires them together.

```mermaid
flowchart LR
  operator([operator, scripts, tests]) --> cli
  operator -->|SIGINT, SIGTERM| signals
  subgraph inbound [inbound: driving]
    cli[adapters/inbound/cli.py<br/>composition root]
    signals[adapters/inbound/signals.py<br/>stop request]
  end
  subgraph core [application and domain]
    usecases[ports/inbound.py<br/>use cases] --> services[application/<br/>one service per use case]
    services --> domain[domain/<br/>models and pure rules]
  end
  cli --> usecases
  signals -.->|StopRequestPort| services
  subgraph outbound [outbound: driven]
    providers[providers ports and adapters]
    outputs[outputs ports and adapters]
    system[system ports and adapters]
  end
  services -->|open, pull, close| providers
  services -->|write| outputs
  services -->|time, environment| system
  providers --> internet([public data providers])
  outputs --> destinations([terminal, files, brokers, databases])
```

| Part | Contents |
|---|---|
| Entry point | `pyproject.toml` `[project.scripts]` → `stream_consumers.adapters.inbound.cli:run` |
| Presentation | one line per event or per report on standard output and standard error; exit codes |
| Logic | 7 inbound use cases, 7 application services, the domain model and `domain/policy.py` |
| Configuration | environment variables of the process, then a `.env` file (`EnvSecretProvider`) |
| Storage | optional: SQLite, Kafka, MQTT, NATS, ZeroMQ, MongoDB, Cassandra, Redis, Neo4j, OpenSearch |
| Time | wall clock and monotonic time from `SystemClock` only |

## Module responsibilities

The rules the code enforces (`tests/unit/test_architecture.py`): the domain
imports nothing outside itself; ports and application import only domain and
ports; every adapter class extends a port; only the CLI names concrete classes;
an outbound adapter implements a port of its own group and never imports
another group.

### `domain/`

| Module | Responsibility |
|---|---|
| `models.py` | the vocabulary: `SourceDescriptor`, `Credential`, `Setting`, `HeldKey`, `Event`, `RawMessage`, `RunReport`, `SourceProfile`, `SamplingRound`, `RateVerdict`, and the enums `Transport`, `Delivery`, `Group`, `RunStatus`, `RateBasis`, `FieldClass`, `Verdict` |
| `policy.py` | pure rules: `PersonalDataMasker`, `ChangeDetector`, `Backoff`, `rate`, `median`, `MINIMUM_RATE`, `meets_minimum_rate`, `verdict`, `profile_sample`, `finite_numbers`, `flatten` |
| `outputs.py` | `--out` text read into `OutputTarget` (scheme, hosts, user, password, options), `parse_target`, `check_target`, `for_source`, `storable` |
| `errors.py` | `StreamConsumersError` and its subclasses: `UnknownSourceError`, `MissingCredentialError`, `DecodeError`, `TransportError`, `OutputTargetError`, `OutputRefusedError`, `OutputError` |

### `ports/`

| Module | Ports |
|---|---|
| `inbound.py` | `ListSourcesUseCase`, `ConsumeStreamUseCase`, `CheckSourcesUseCase`, `SampleSourcesUseCase`, `JudgeSamplingUseCase`, `ProfileSourcesUseCase`, `DescribeConfigurationUseCase`, `StopRequestPort` |
| `outbound/providers.py` | `EventSourcePort`, `SourceFactoryPort`, `SourceRegistryPort`, `DecoderPort`, `HttpClientPort`, `RequestAuthPort`, `HeldKeyCatalogPort`, plus the `SourceDependencies` and `HttpResponse` values |
| `outbound/outputs.py` | `EventSinkPort`, `EventSinkFactoryPort`, `EventFormatPort`, `EventEncoderPort`, `ReportSinkPort`, `SamplingHistoryPort` |
| `outbound/system.py` | `ClockPort`, `SecretProviderPort` |

### `application/`

One service per use case, each taking its collaborators as ports.

| Module | Service | What it does |
|---|---|---|
| `list_service.py` | `ListService` | the catalog, and the default sources of an active group |
| `consume_service.py` | `ConsumeService` | reads one source for a window or an event limit, masks, writes each event, and returns a `RunReport` |
| `check_service.py` | `CheckService` | reads each source briefly with bounded concurrency and writes a check report |
| `sample_service.py` | `SampleService` | repeated rounds on wall-clock targets, resumable, with early settling |
| `verdict_service.py` | `VerdictService` | median rate and `Verdict` per source from recorded rounds |
| `profile_service.py` | `ProfileService` | keeps a bounded masked sample per source and describes its fields |
| `configuration_service.py` | `ConfigurationService` | credential, setting and held-key status, the `.env` template, unknown variables |

### `adapters/`

| Module | Responsibility |
|---|---|
| `inbound/cli.py` | argument parsing, the `FORMATS` and `SINKS` registrations, exit codes; the composition root, the only module that names concrete classes |
| `inbound/signals.py` | `SignalStopRequest`: the first SIGINT or SIGTERM becomes a stop request; a second one at least `REPEAT_WINDOW_S` (1 s) later ends the process at once |
| `outbound/providers/sources/*.py` | one module per source: descriptor, decoder and `FACTORY`; `sources/__init__.py` exports `FACTORIES` and `HELD_KEYS` |
| `outbound/providers/sources/_base.py` | `BaseSourceFactory`, the shared factory base |
| `outbound/providers/sources/_families.py` | shared source families (sources built on the same provider pattern) |
| `outbound/providers/transports/*.py` | one module per transport: `websocket`, `sse`, `mqtt`, `nats`, `kafka`, `tcp`, `zeromq`, `http_poll`; `base.py` holds the class tree |
| `outbound/providers/decoders.py` | `BaseDecoder` and the decoders `JsonDecoder`, `LineDecoder`, `CsvDecoder`, `GtfsRealtimeDecoder`, `AvroSchemaInKeyDecoder` |
| `outbound/providers/http.py` | `AiohttpClient` |
| `outbound/providers/auth.py` | `OAuthClientCredentials` |
| `outbound/providers/registry.py` | `FactoryRegistry` |
| `outbound/providers/held_keys.py` | `StaticHeldKeyCatalog` and `HELD_KEYS`: credentials kept for re-testing that no source reads |
| `outbound/outputs/formats.py` | the formats `jsonl`, `csv`, `tsv`, `json`, `pretty` and their encoders |
| `outbound/outputs/sinks.py` | `BaseEventSink`, `NullEventSink`, `TextStreamEventSink`, `TextFileEventSink`, `TextFileSinkFactory`, `JsonReportSink` |
| `outbound/outputs/batching.py` | `BatchingEventSink`: batches of 500 events, 1 s maximum delay, a flush on close |
| `outbound/outputs/sqlite.py` | `SqliteEventSink` |
| `outbound/outputs/brokers.py` | `BrokerEventSink`, `KafkaEventSink`, `MqttEventSink`, `NatsEventSink`, `ZeroMqEventSink` |
| `outbound/outputs/databases.py` | `MongoDbEventSink`, `CassandraEventSink`, `RedisEventSink`, `Neo4jEventSink`, `OpenSearchEventSink` |
| `outbound/outputs/history.py` | `JsonSamplingHistory`: reads `round-*.json` for `verdict` and `--continue-from` |
| `outbound/system/clock.py` | `SystemClock` |
| `outbound/system/environment.py` | `EnvSecretProvider`: process environment first, then the `.env` file |

## Ports and adapters

| Port | Adapter | Adapter module |
|---|---|---|
| `StopRequestPort` | `SignalStopRequest` | `adapters/inbound/signals.py` |
| `ListSourcesUseCase` … `DescribeConfigurationUseCase` | the seven services above | `application/` |
| `EventSourcePort` | `BaseEventSource` → `DecodingEventSource` → `PushEventSource`, `PollEventSource`, `FileDropSource`; `MergedEventSource`; one source class per stream | `adapters/outbound/providers/transports/`, `adapters/outbound/providers/sources/` |
| `SourceFactoryPort` | `BaseSourceFactory` and one factory per source | `adapters/outbound/providers/sources/` |
| `SourceRegistryPort` | `FactoryRegistry` | `adapters/outbound/providers/registry.py` |
| `DecoderPort` | `JsonDecoder`, `LineDecoder`, `CsvDecoder`, `GtfsRealtimeDecoder`, `AvroSchemaInKeyDecoder` | `adapters/outbound/providers/decoders.py` |
| `HttpClientPort` | `AiohttpClient` | `adapters/outbound/providers/http.py` |
| `RequestAuthPort` | `OAuthClientCredentials` | `adapters/outbound/providers/auth.py` |
| `HeldKeyCatalogPort` | `StaticHeldKeyCatalog` | `adapters/outbound/providers/held_keys.py` |
| `EventSinkPort` | `NullEventSink`, `TextStreamEventSink` → `TextFileEventSink`; `BatchingEventSink` → `SqliteEventSink`, the broker and database sinks | `adapters/outbound/outputs/` |
| `EventSinkFactoryPort` | `TextFileSinkFactory` | `adapters/outbound/outputs/sinks.py` |
| `EventFormatPort`, `EventEncoderPort` | `JsonLinesFormat`, `CsvFormat`, `TsvFormat`, `JsonArrayFormat`, `PrettyJsonFormat` and their encoders | `adapters/outbound/outputs/formats.py` |
| `ReportSinkPort` | `JsonReportSink` | `adapters/outbound/outputs/sinks.py` |
| `SamplingHistoryPort` | `JsonSamplingHistory` | `adapters/outbound/outputs/history.py` |
| `ClockPort` | `SystemClock` | `adapters/outbound/system/clock.py` |
| `SecretProviderPort` | `EnvSecretProvider` | `adapters/outbound/system/environment.py` |

A source is outbound (driven): the application opens it, pulls `events()` for
as long as its window lasts and closes it. The transport classes put a
`DecoderPort` between the wire and the application, and `PollEventSource`
turns each snapshot into changes with a `ChangeDetector`.

## External dependencies

Every runtime dependency is pinned in `pyproject.toml` and locked in
`uv.lock`.

| Package | Used by | Purpose |
|---|---|---|
| `aiohttp` | `providers/http.py` | HTTP requests and streamed file drops |
| `websockets` | `transports/websocket.py` | WebSocket sources |
| `paho-mqtt` | `transports/mqtt.py`, `outputs/brokers.py` | MQTT sources and destinations |
| `nats-py` | `transports/nats.py`, `outputs/brokers.py` | NATS sources and destinations |
| `pyzmq` | `transports/zeromq.py`, `outputs/brokers.py` | ZeroMQ sources and destinations |
| `aiokafka` | `transports/kafka.py`, `outputs/brokers.py` | Kafka sources and destinations |
| `gtfs-realtime-bindings`, `protobuf` | `providers/decoders.py` | GTFS-Realtime feeds (transit sources) |
| `fastavro` | `providers/decoders.py` | Fink alerts: Avro body, schema in the message key |
| `cryptography` | `sources/ct.py` | X.509 parsing of Certificate Transparency entries |
| `pymongo` | `outputs/databases.py` | MongoDB destination |
| `cassandra-driver` | `outputs/databases.py` | Cassandra destination |
| `redis` | `outputs/databases.py` | Redis and Redis cluster destinations |
| `neo4j` | `outputs/databases.py` | Neo4j and Bolt destinations |
| `opensearch-py` | `outputs/databases.py` | OpenSearch destination |

`pyais` is declared in `pyproject.toml` but no module imports it; the AIS
source decodes the provider's JSON itself.

The providers themselves (73 streams) are external services reached over the
Internet; none is self-hosted. The test tiers start their own servers from
pinned images (`tests/servers.py`, `tests/databases.py`).

## Failure modes

| Failure | How the code handles it | What the operator sees |
|---|---|---|
| A provider connection fails or ends | `PushEventSource` reconnects with `Backoff`: 1 s, 2 s, 4 s, … up to 60 s, 5 attempts; the attempt counter resets when a message arrives | a longer run, or status `error` with the reason in `detail` |
| A message cannot be decoded | the decoder raises `DecodeError`, which the retry loop treats as a provider failure | status `error`, `detail` names the decode failure |
| A required credential is not set | `SourceFactoryPort.create` raises `MissingCredentialError`; `ConsumeService` turns it into a report | status `key-pending`, exit code 0 |
| A source cannot be built | the exception is caught and reported | status `error`, exit code 1 |
| A window ends with no event | no retry; the run is measured as it is | status `no-events`, exit code 1 |
| A polled snapshot is unchanged | `ChangeDetector` yields no event for an unchanged record | no event, so a silent window is possible on slow feeds |
| An output cannot be opened or written | the error is raised as `OutputError` and ends the run; the event loop is never blocked, blocking drivers run in a worker thread | `error: output <destination> failed: <reason>`, exit code 1 |
| A batch flush fails between writes | the failure is kept and raised by the next `write` or by `close` | the same `OutputError`, at the end of the run |
| An event is refused by a destination | `OutputRefusedError` with the first reason | the same `OutputError`, exit code 1 |
| An invalid argument, unknown source or unusable destination | rejected while parsing or before the run starts | `error: …`, exit code 2 |
| The operator stops the run | the window ends as if its time were up; the event being written is finished, every output is closed and reports are written | `stopping (SIGINT): …` on standard error, exit code 130 or 143 |
| A second stop | the process ends at once; outputs may be incomplete | `stopped immediately by a second SIGINT; …` |
| The reader of standard output closes the pipe | the program stops without a traceback | exit code 141 |
| A task is cancelled while a client library is unwinding | `raise_if_cancelling` re-raises `CancelledError` so a retry loop cannot outlive the stop | the run stops as requested |

A silent or slow provider is not a failure of the program: the known cases and
their workarounds are in [operations.md](operations.md#exit-codes-and-troubleshooting).
