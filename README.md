# openflexo-kafka — Kafka technology adapter

**Status:** POC <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Sends and receives Kafka records: a resource holds the server configuration, actions send records and start or stop consumers.

| | |
|---|---|
| Technology | Apache Kafka, through kafka-clients |
| Libraries | `kafka-clients` 4.4.0 |
| Family | `SVC` · `R/W stream` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `KafkaResourceFactory` |
| Test resource center | none yet |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `KafkaModelSlot` | `KafkaModelSlot` | `KafkaListenerRole` | `CreateKafkaResource`, `SendRecord`, `CreateConsumer`, `StartConsumer`, `StopConsumer` | — |

## Example

No VirtualModel nor script in the test resource center yet.

## Modules

| Module | Content |
|---|---|
| `kafka-ta` | adapter, model slots, resources, domain model, dictionaries |
| `kafka-ta-ui` | controller, icons, module views, inspectors |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-kafka:kafka-ta:cleanTest :openflexo-kafka:kafka-ta:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`KAFKA-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`KAFKA-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-kafka/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
