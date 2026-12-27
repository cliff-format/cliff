# CLIFF Implementations

This page registers CLIFF implementations and their conformance level, in
the style of the TOML and YAML implementation lists. To list a project, open
a PR adding it here with a link and the conformance row it passed.

## Conformance levels

| Level | Requirement |
| --- | --- |
| **Validator** | Parses the ABNF grammar and enforces every semantic constraint of the specification; reports line-numbered, categorized errors. |
| **Parser** | Tolerant parser: accepts valid documents and ignores unknown `x-` fields with warnings. |
| **Tolerant parser** | Additionally implements the opt-in tolerant mode of the specification's Appendix C: the seven permitted relaxations, deterministic identifier normalization, documented collision handling, and a report for every repair. |
| **Serializer** | Produces canonical output for the declared version (§17 Serialization). |
| **Style checker** | Reports deviations from `style/README.md` as warnings; it MUST NOT report a style deviation as an error. |
| **Converter** | Bidirectional mapping to another format (XLIFF, PO, Fluent, JSON, CSV), documented lossy conversions. |

## SDK verification

The [1.2 dataset check](https://github.com/cliff-format/cliff-test/blob/main/benchmark/offline-v1.2/report.md)
compares [Python](https://github.com/cliff-format/cliff-python),
[JavaScript](https://github.com/cliff-format/cliff-js) and
[.NET](https://github.com/cliff-format/cliff-dotnet). All three agreed on the
tested fields and canonical output for 7,313 documents each. This check
covers valid corpus inputs. See the [conformance vectors](https://github.com/cliff-format/cliff-test/tree/main/tests/conformance/1.2)
for malformed inputs and message validation.

## Reference implementation

| Project | Language | Level | Notes |
| --- | --- | --- | --- |
| [cliff-python](https://github.com/cliff-format/cliff-python) (cliff-python) | Python 3.11+ | Validator, Parser, Tolerant parser, Serializer, Style checker, Converter | MIT, zero runtime dependencies; strict and tolerant modes (`--tolerant`), style checking (`--style`), opt-in layout enforcement (`--check-layout`); bidirectional converters for XLIFF, PO, Fluent, JSON, YAML, CSV, Android, iOS |
| [cliff-test/tools/cliff_validator.py](https://github.com/cliff-format/cliff-test/blob/main/tools/cliff_validator.py) | Python 3.11+ | Validator, Style checker, Tolerant parser (delegates to cliff-python) | Reference validator used by the conformance fixtures |

## Test and benchmark tooling

The [six-label UI study](comparison.md#ui-translation-quality-and-value)
provides the translation quality and value ranking. See the
[evidence index](comparison.md#evidence-and-reproduction) for the exact
test revision and dataset. Relay and round-trip results are supplementary.

| Project | Location |
| --- | --- |
| Conformance fixtures | [Valid and invalid documents](https://github.com/cliff-format/cliff-test/tree/main/tests/fixtures) |
| Edit robustness protocol | [Ordered edit tasks](https://github.com/cliff-format/cliff-test/tree/main/tests/edit-robustness) |
| CLIFF 1.2 offline benchmark | [File size, fidelity and SDK behavior](https://github.com/cliff-format/cliff-test/blob/main/benchmark/offline-v1.2/report.md) |
| CLIFF 1.2 external audit | [Text preservation across ten sources](https://github.com/cliff-format/cliff-test/blob/main/benchmark/external-v1.2/report.md) |

### Historical experiments

| Project | Location |
| --- | --- |
| Token benchmark | [Version 1.1 token counter](https://github.com/cliff-format/cliff-test/blob/v1.1/tools/token_benchmark.py) |
| Document translation corpus | [Version 1.1 fixtures](https://github.com/cliff-format/cliff-test/tree/v1.1/tests/quality) |
| Historical CLARION study | [Original results](https://github.com/cliff-format/cliff-test/blob/v1.1/BENCHMARK.md) |
| Benchmark data bundle (raw + computed) | [cliff-test/benchmark/clarion-2026-09-21](https://github.com/cliff-format/cliff-test/tree/v1.1/benchmark/clarion-2026-09-21) |
| Benchmark tooling | [Audit](https://github.com/cliff-format/cliff-test/blob/v1.1/tools/audit_report.mjs), [quality estimation](https://github.com/cliff-format/cliff-test/blob/v1.1/tools/qe_score.py) and [packaging](https://github.com/cliff-format/cliff-test/blob/v1.1/tools/package_benchmark.py) |

## Third-party implementations

None registered yet. Please submit a PR with a fixture-suite result.
