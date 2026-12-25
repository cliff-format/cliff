# Comparing CLIFF 1.2 with other localization formats

Choose a format based on what has to survive the next edit. A compact
key-value file can be a good delivery format. A working file may also
need a review state, inherited context, width constraints and a declaration
that distinguishes literal braces from MessageFormat syntax.

## File size and fidelity

The [1.2 benchmark](https://github.com/cliff-format/cliff-test/blob/main/benchmark/offline-v1.2/report.md)
uses 16 documents with 392 entries. The first two columns count untranslated
file tokens with `o200k_base`. The last two count shared facts and effective
MF1 declarations recovered after exporting and reopening bilingual files.

| Export | Stripped input | Native context | Facts / 2,464 | MF1 / 20 |
|---|---:|---:|---:|---:|
| cliff | 24,198 | 47,375 | 2,464 | 20 |
| po | 26,738 | 61,484 | 2,414 | 0 |
| json-plain | 20,423 | 61,923 | 2,023 | 0 |
| yaml-cliff | 23,676 | 63,276 | 2,464 | 20 |
| json-cliff | 26,764 | 73,785 | 2,464 | 20 |
| fluent | 39,659 | 74,556 | 2,414 | 0 |
| ios | 41,028 | 75,925 | 2,414 | 0 |
| android | 43,479 | 77,980 | 2,414 | 0 |
| xliff-2.1 | 29,624 | 105,932 | 2,464 | 0 |
| csv | 28,684 | 140,469 | 2,464 | 0 |

CLIFF had the smallest context-carrying files. It used 22.9% fewer tokens
than PO, which also lost 50 shared facts in this round trip. The three
CLIFF representations preserved all 20 MF1 declarations. The other adapters
can retain literal pattern text without returning the declaration. This
distinction matters when reopening a file for another round of editing.

Plain JSON used the fewest tokens on stripped files. Adding the same brief
to each stripped file in a prompt is a separate experiment. For example, the
brief prompts used 49,574 tokens for plain JSON and 53,429 for CLIFF.

These results depend on the converters and payloads. JSON-CLIFF and
YAML-CLIFF include the SDK's operation maps. The tested CSV dialect carries
metadata in columns. Alternative schemas and tools may give different results.

## Text preservation

The [external audit](https://github.com/cliff-format/cliff-test/blob/main/benchmark/external-v1.2/report.md)
checked 28,437 records from ten sources. All ten exporters passed every
applicable source, edit and reference check. This test measures exact
recovery of the supplied text. It does not assess translation quality.

## Interoperability

Use the [interoperability mappings](../spec/cliff-1.2.0.md#18-interoperability)
to review which fields a destination supports. Before discarding the working
file, compare the recovered IDs, effective fields and message declarations.
