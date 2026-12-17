# Decisions

One line per binding decision, with the date and the commit that introduced
it. A decision that is visible in the code today is stated in the present
tense; the commit is where it entered the history. Measurements behind a
decision are on the reference pages linked from the README.

| Date | Commit | Decision |
|---|---|---|
| 2026-10-13 | `b35a76e` | The tool is a hexagonal Python package: domain and use cases behind ports, every adapter behind a port of its own, one composition root; sources are outbound because the application opens and pulls them. |
| 2026-10-13 | `b35a76e` | The inclusion rule is a median measured rate of at least 1 event per second (`domain.policy.MINIMUM_RATE`). |
| 2026-10-13 | `b35a76e` | Coverage is gated at 100 % on the line and branch coverage of the tested tiers. |
| 2026-10-13 | `b35a76e` | Personal fields named by a source descriptor are masked, and e-mail addresses inside text values are replaced, in every output unless `--raw`. |
| 2026-10-13 | `d98ac64` | Credentials and settings are environment variables, read from the process environment first and then from a git-ignored `.env`, never stored in the repository. |
| 2026-10-13 | `d98ac64` | A source whose required key is missing is a candidate (`Group.CANDIDATE`) that reports `key-pending` instead of failing a run. |
| 2026-10-13 | `d98ac64` | A client library that turns a cancellation into another exception must not keep a retry loop alive (`raise_if_cancelling`). |
| 2026-10-17 | `36c5f92` | A round that delivered nothing or failed counts as 0 events/s in the median, so a bursty source cannot pass on its good rounds alone. |
| 2026-10-18 | `5c88cc6` | Each source declares a minimum measuring window, and every command extends a shorter requested window to it. |
| 2026-10-18 | `1f00112` | Every key the project holds stays in `.env`, including keys no source reads (`HELD_KEYS`), and a live test probes each one against its provider. |
| 2026-10-18 | `1bf0f58` | A source's verdict is fixed once the rounds still missing cannot move its median across the threshold; `sample` can stop early, resume, and be judged by `verdict`. |
| 2026-10-19 | `d32d44f` | Profiling a source reports field classes, event sizes, duplicates and the natural key; a source measured below 1 event/s is dropped or kept on that evidence. |
| 2026-10-19 | `e220e7a` | A source measured below 1 event/s is not deleted: it enters group E (`Group.LOW_RATE`) and keeps its tests. |
| 2026-10-19 | `4aa08eb` | Group E is left out of `check`, `sample` and `profile` unless a source is named (`Group.active`). |
| 2026-10-19 | `cf79a2c` | The outbound ports and adapters are grouped by purpose (providers, outputs, system); an adapter implements a port of its own group and never imports another. |
| 2026-10-19 | `571662d` | Events can be written as text (`jsonl`, `csv`, `tsv`, `json`, `pretty`) and to SQLite through one asynchronous sink port. |
| 2026-10-19 | `a0a2a6f` | Events can be written to Kafka, MQTT, NATS and ZeroMQ; brokers and databases share `BatchingEventSink`: 500 events, 1 s, and a flush on close. |
| 2026-10-19 | `3ebec15` | Events can be written to MongoDB, Cassandra, Redis, Neo4j and OpenSearch, under the name `stream_consumers`; a destination password is read from `STREAM_CONSUMERS_OUTPUT_PASSWORD` when the URI names no password. |
| 2026-10-19 | `53615cf` | The consume loop yields to the event loop after every event, so a source whose next record is always ready cannot starve the sources read beside it. |
| 2026-10-19 | `0c977c2` | Each end-to-end Kafka source uses its own consumer group, so one test cannot consume another test's records. |
| 2026-10-20 | `13fda74` | The first SIGINT or SIGTERM ends every command as if its window had ended, with outputs closed and reports written; the process ends by that signal (130 or 143), and a second signal quits at once. |
| 2026-10-20 | `c753557` | The public history carries no personal e-mail address: every commit uses the no-reply identity, and the pre-push check covers identities. |
| 2026-10-20 | `45cec34` | A NaN or infinite number is written as `null` in every output, because JSON has no such numbers. |
| 2026-10-20 | `19ab3d7` | SeedLink reads `rtserve.earthscope.org`, where EarthScope moved the service. |
| 2026-10-22 | `b6b7966` | Pushing is guarded by a versioned pre-push hook that refuses a secret, a personal e-mail address or a foreign commit identity; CI runs the checks that need no `.env`, and `main` refuses force pushes and deletion. |
| 2026-10-23 | `93c7d80` | Every dependency is pinned in `pyproject.toml` and locked in `uv.lock`; `websockets` 17.3 overrides the test broker's pin through `[tool.uv] override-dependencies`. |

The commit IDs are the ones the repository holds after the history rewrite of
2026-10-20 (`c753557`). Records written before that date cite the pre-rewrite
IDs, which no longer resolve.
