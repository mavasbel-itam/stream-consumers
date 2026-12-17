# stream-consumers

A command-line tool that reads 73 public real-time data streams, masks their
personal fields, measures each stream's rate in events per second, and writes
the events to the terminal, a file, a message broker or a database.

It is the instructor's tooling for the final project of COM-22102 *Bases de
Datos No Relacionales* (ITAM, Otoño 2026). It exists to answer three questions
before students build their own ingestion consumer: which public streams are
fast enough for the project (inclusion rule: a median of at least 1 event/s),
how fast each one actually is, and what the events look like. It also feeds the
course databases, so a class can query live data with the database each lab
teaches.

| | |
|---|---|
| Sources | 73 streams in 6 areas: transport (26), finance & blockchain (22), science & sensors (8), internet & software (7), games, media & social (5), weather & environment (5) |
| Transports | HTTP (33: 30 polled, 3 file drops), WebSocket (25), MQTT (6), TCP (3), Kafka (2), SSE (2), NATS (1), ZeroMQ (1) |
| Commands | `list`, `keys`, `consume`, `check`, `sample`, `verdict`, `profile` |
| Outputs | text (`jsonl`, `csv`, `tsv`, `json`, `pretty`), files, SQLite, Kafka, MQTT, NATS, ZeroMQ, MongoDB, Cassandra, Redis, Neo4j, OpenSearch |
| Quality gate | 100 % coverage on the unit and component tiers and on the end-to-end tier |

> [!WARNING]
> This repository is **public**. Keys live only in the git-ignored `.env`;
> never commit a key, password, token or personal value
> ([Publishing safely](#publishing-safely)).

## Prerequisites

| Need | For | Notes |
|---|---|---|
| [uv](https://docs.astral.sh/uv/) | everything | installs Python 3.13 (pinned in `.python-version`) when it is missing |
| Internet access | reading any source | 62 of the 73 sources need no key; 3 more take an optional one |
| Docker | the component and e2e test tiers | starts Kafka, NATS, MQTT and the five databases locally |
| POSIX signals | stopping a run cleanly | Ctrl+C and `kill` are SIGINT and SIGTERM; development and CI run on Linux |

Run every command from the repository root.

## Install

```bash
uv sync                 # create .venv with the locked dependencies
cp .env.example .env    # then fill in the keys you have; none are needed to start
```

`uv sync --locked` installs exactly `uv.lock`. `.env.example` is generated from
the source catalog (`uv run stream-consumers keys --template`) and names every
variable the code reads.

## Run

```bash
uv run stream-consumers consume coinbase --max-events 3
```

| Command | What it does |
|---|---|
| `list` | print the catalog, one JSON object per source |
| `keys` | print every credential and setting with its state, never its value |
| `consume <id>` | read one source and write its events to `--out` |
| `check [<id> …]` | read each source briefly and report whether events arrive |
| `sample [<id> …]` | measure every source once per round on wall-clock targets |
| `verdict <dir>` | median rate and verdict per source from recorded rounds |
| `profile [<id> …]` | keep a masked sample per source and describe its fields |

`--help` after a command lists its options with their defaults.
[operations.md](docs/operations.md) documents the configuration, every option,
the output formats and destinations, monitoring, stopping and troubleshooting.

## Tests

| Tier | What it covers | Needs | Coverage |
|---|---|---|---|
| unit | domain, decoders against real captured messages (`tests/fixtures/raw`), factories, sinks, the CLI in-process (stopped by real signals sent to the test process), the signal handling, the architecture rules, these documents against the code | nothing | 100 % gated, with component |
| component | services with scripted sources; every transport against a local server, Kafka against a real broker; sources with their own fetching logic against captured answers; every broker and database output writing into a real server and read back with that server's own client, also after a stop (every event the run report counts was stored; database tests are marked `databases`); every service stopped while waiting, between events, before starting and between rounds | Docker | (same gate) |
| e2e | the CLI as a subprocess against local servers for every transport (Kafka included), working and failing; SIGINT and SIGTERM for each of the nine transports (stopped within 2 s, report written); every text format and SQLite complete after a stop; `check`, `profile` and `sample` stopped and resumed; a second signal; a SIGINT ignored by a background job; Ctrl+C typed on a pseudo-terminal under a shell loop; the pre-push hook under a real `git push` (a clean push accepted; a secret of `.env` or a personal e-mail address refused) | Docker | 100 % gated on the CLI, services, ports and infrastructure adapters (`.coveragerc.e2e`) |
| live | every source against its real provider for 60 s, or its longer minimum window (groups A–D must deliver or wait for their key; a group E source may also deliver nothing, its measured state); every key in `.env` accepted and a damaged copy refused (`test_keys_live.py`); the secret check (`test_secrets_live.py`, [Publishing safely](#publishing-safely)) | Internet, `.env` | reported only (`.coveragerc.live`) |

```bash
uv run pytest --cov                                   # unit + component, fails under 100 %
uv run pytest -m databases                            # only the database outputs (about 2 min, five databases in Docker)
uv run coverage erase --rcfile=.coveragerc.e2e
uv run pytest tests/e2e
uv run coverage combine --rcfile=.coveragerc.e2e && uv run coverage report --rcfile=.coveragerc.e2e
uv run coverage run --rcfile=.coveragerc.live -m pytest tests/live -m live   # needs Internet; never in CI
uv run pytest tests/live/test_secrets_live.py -m live  # before every push (the pre-push hook): needs .env, not the Internet
uv run ruff check src tests && uv run ruff format --check src tests
```

CI (`.github/workflows/tests.yml`) runs lint, the unit and component tiers,
the database tests in their own job in parallel, and the e2e tier, and gates
the 100 % on the combined coverage of both test jobs; its `publishing` job
runs the checks of the secret test that need no `.env`
([Publishing safely](#publishing-safely)).

<details>
<summary>Test servers and images</summary>

The component and e2e tiers start servers with Docker, published on 127.0.0.1
only:

| Server | Image |
|---|---|
| Kafka (single node, KRaft) | `apache/kafka:3.9.1` |
| NATS | `nats:2.15.1` |
| MQTT, for an output stopped mid-run | `eclipse-mosquitto:2.1.2-alpine` |
| MongoDB | `mongo:7.0.43` |
| Cassandra | `cassandra:5.0.9` |
| Redis, one server and a three-master cluster | `redis:8.4.0-bookworm` |
| Neo4j | `neo4j:2026.04.0-community-ubi9` |
| OpenSearch, with TLS | `opensearchproject/opensearch:3.4.0` |

The database images are the ones labs-setup runs, pinned to the releases their
tags carried on 2026-10-20 (`tests/databases.py`). The other MQTT tests use
an `amqtt` broker inside the test process; the stopped-output test uses
Mosquitto because amqtt 0.12.1 forwarded only 8 to 29 of 58 acknowledged
messages of a burst to its subscriber, while Mosquitto delivered all 58 in 5 of
5 runs (2026-10-20).

</details>

`.coveragerc.e2e` leaves out of the e2e gate three paths that run where
coverage cannot record them: the second signal (the process ends by it), the
exception hook that hides the traceback after Ctrl+C (it runs after coverage
has stopped) and a Ctrl+C outside a run. The unit tier covers them and the e2e
tier checks their exit codes.

<details>
<summary>Fixtures</summary>

Fixtures are real messages captured on 2026-10-13 (`velib` and `cta_bus` on
2026-10-17; `cta_train`, `nta`, `mta_bustime`, `wmata`, `mastodon`, `aisstream`
and the MBTA stream on 2026-10-18; `blockchain`, `citibike`, `coinpaprika`,
`ogn`, `sharpe`, `ukflood`, `ndbc`, `entsoe` and `gfw` on 2026-10-19; `fink` on
2026-10-21), trimmed, with personal values replaced by `<masked>`; a test checks
that no fixture leaks a personal value or an e-mail address.

Fixtures of keyed sources (`aisstream`, `cta_bus`, `cta_train`, `entsoe`,
`fink`, `gfw`, `mastodon`, `mbta_v3_stream`, `mta_bustime`, `nta`, `wmata`)
were captured with the key and stored without it; a test checks that they say
when they were captured and that the key is not stored.

`lasair`, whose filter topic is not set, uses the provider's official
documentation example, marked with `origin`, `documentation_url` and the
`corrections` applied (a trailing comma removed), until a topic exists. The
`fink` fixture holds three ZTF alerts exactly as delivered (Avro body, schema in
the key), so its NaN features are kept and the tests check they are written as
`null`.

## Layout

```text
src/stream_consumers/
  domain/       models and pure rules: rates, change detection, back-off, masking, field profiles, errors
  ports/        inbound use cases and the outbound ports (providers, outputs, system)
  application/  one service per use case; depends on ports and domain only
  adapters/
    inbound/    cli.py (composition root), signals.py (SIGINT/SIGTERM as a stop request)
    outbound/   providers (sources, transports, decoders, HTTP, auth, registry),
                outputs (formats, sinks, batching, brokers, databases, history),
                system (clock, environment)
tests/          unit, component, live and e2e tiers, fixtures of captured messages
docs/           architecture, operations, decisions and reference pages
```

[docs/architecture.md](docs/architecture.md) explains the product tree, the
module responsibilities, the ports and adapters, and the external
dependencies.

## Publishing safely

The repository is public on GitHub as
[`mavasbel-itam/stream-consumers`](https://github.com/mavasbel-itam/stream-consumers),
so no key, password, token or personal value may ever be committed:

- every key stays in the git-ignored `.env`, and everything captured or
  measured stays in the git-ignored `data/`;
- personal values in fixtures and documents are written as `<masked>`;
- every commit is authored and committed as
  `mavasbel <28605223+mavasbel@users.noreply.github.com>` (set it with
  `git config user.email` in every clone).

Before every push the secret check runs; the versioned pre-push hook runs it
for you once a clone enables it:

```bash
git config core.hooksPath .githooks                   # once per clone: git push then runs .githooks/pre-push
uv run pytest tests/live/test_secrets_live.py -m live # what the hook runs; also by hand at any time
```

It fails when a secret of `.env`, whole or as a 12-character piece, or a known
token format is in any object git holds (every ref, reflog and unreachable
object) or in the files to publish; when any of them holds a personal e-mail
address; or when a commit's author or committer is not the no-reply address. A
12-character piece that lies wholly inside a public address the catalog itself
publishes (a documentation, terms, endpoint or sign-up URL) does not count. A
failure names the variable and the place, never the value, and refuses the
push; so do a missing `.env` (nothing to check) and a missing `uv`.

GitHub guards the published side as well:

| Guard | What it does |
|---|---|
| CI job `publishing` | runs the three checks that need no `.env` (personal e-mail addresses in any object or file, commit identities) on the full history; a pull request is checked at its own head commit |
| Secret scanning | GitHub scans every commit, history included, for provider token formats and lists findings under the repository's security alerts |
| Push protection | GitHub refuses a push holding a supported provider token |
| Dependabot alerts and security updates | GitHub reports a known vulnerability in `uv.lock` and proposes the fix as a pull request by `dependabot[bot]`, which is redone as an own commit (every commit carries the no-reply identity) |
| Protection of `main` | no force push and no deletion, administrators included; a history rewrite lifts it for its push and restores it after |

## Decision records

Every document of this repository, and what each one holds:

| Document | What it holds |
|---|---|
| [docs/architecture.md](docs/architecture.md) | product tree, module responsibilities, ports and adapters, external dependencies, failure modes |
| [docs/operations.md](docs/operations.md) | configuration, source catalog, measurements, commands and options, outputs, monitoring, stopping, troubleshooting |
| [docs/decisions.md](docs/decisions.md) | one line per binding decision, with its date and commit |
| [docs/reference/2026-10-17-15-13-api-key-gated-sources.md](docs/reference/2026-10-17-15-13-api-key-gated-sources.md) | status of every API key and keyed source, and how to get each key |
| [docs/reference/2026-10-19-18-27-sub-threshold-sources.md](docs/reference/2026-10-19-18-27-sub-threshold-sources.md) | every stream measured or screened below 1 event/s, with its evidence |
| [docs/reference/2026-10-21-03-28-known-behaviour.md](docs/reference/2026-10-21-03-28-known-behaviour.md) | the dated measurements behind the known-behaviour table |

The dates in a file name are the date the page was created; its change log lists
what changed after that.

## License

No `LICENSE` file is present in the repository, so no license is granted for
reuse. The source data keeps its own terms: each source's terms page is the
`terms_url` field of `uv run stream-consumers list` and the terms link in
[the catalog](docs/operations.md#catalog).
