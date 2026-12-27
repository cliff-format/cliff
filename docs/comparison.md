# Comparing CLIFF 1.2 with other localization formats

Choose a format based on what has to survive the next edit. A compact
key-value file can be a good delivery format. A working file may also
need a review state, inherited context, width constraints and a declaration
that distinguishes literal braces from MessageFormat syntax.

## UI translation quality and value

**Entry-level context ranked first for both quality and value** in a
comparison of three native layouts. The test used *Add*, *Start*, *Screen*,
*Home*, *Delete* and *Left* from Blender and Godot. Each label had two
documented uses. GPT-5.6 Luna at low reasoning effort translated each use
into Simplified Chinese, Japanese and German three times per layout.

Each request contained one label. The two CLIFF inputs differed only in
the position of the same `context` field. PO kept the scene in a `#.`
comment and the source locations in `#:` lines. All three layouts used the
same translation instruction. This comparison measures how the model used
the supplied scene. It cannot estimate the benefit of adding context to
an isolated label.

| Layout | Pass / fail / unresolved | Quality | Estimated credits per 1,000 translations |
| --- | ---: | ---: | ---: |
| CLIFF entry (E0) | 98 / 10 / 0 | **90.74%** | **15.92** |
| CLIFF group (G0) | 94 / 14 / 0 | 87.04% | 16.74 |
| PO with comments (P0) | 92 / 14 / 2 | 85.19–87.04% | 17.21 |

Only these 324 trials determine the ranking. Four additional prompt
conditions contributed 432 balanced trials. Another 294 trials examined
German *Add*, bringing the total to 1,050. Cross-language translation
chains and repeated round trips are separate tests. The earlier document
translation study is available for historical replay only.

### Interpreting the quality scores

GPT-6.3 Astra at high reasoning effort reviewed each distinct translation
twice without seeing the scene or format. Local checks used project
translations and competing meanings. Only unresolved cases received two
more readings with the scene visible. The reviewers still saw no format,
condition or prior score. All readings used the same model. The study
has no independent human assessment.

The lower bound counts passes. The upper bound also counts unresolved
trials. The entry layout led the group layout by **3.70 percentage points**
and PO by **3.70 to 5.56 points**. Three of the four net gains over the
group layout came from *Add*. Resampling the six English labels 2,000
times gave a central 95% range of 0 to +9.26 points for the entry–group
difference. The result applies to this small UI sample.

For example, *Add* can refer to a menu command that creates an item or
to a blend mode that combines color channels.
In the extended German sample, all three layouts passed every menu trial.
For color blending, the entry and PO layouts each passed 24 of 24 trials.
The group layout passed 14 of 24. Explicit instructions about group scope
raised that count to 22 of 24. Moving the field also changed its distance
from the source. These observations cannot establish what the model saw
during training.

### How the study assessed value

The study excluded layouts dominated on quality and cost. It then chose
the least expensive remaining layout whose worst possible paired quality
deficit was at most two percentage points. Only E0 qualified.

- **Terminology mattered.** Seven of eight newly accepted E0 trials kept
  English terms. Five retained *Home* or *Delete* as key names in Japanese.
  Two retained *Screen* as a blend mode in German.
  If all newly accepted English labels remained unresolved, no layout
  qualified. Rejecting all of them selected PO.
- **Cache use mattered.** The two CLIFF layouts averaged 122 local prompt
  tokens each. The cost estimate counts uncached input, cached input and
  output at the study's fixed rates. It excludes review calls. Charging
  all input at the uncached rate brought all three estimates to about
  43.6 credits per 1,000 translations. File token counts alone cannot
  predict this cost.

### Evidence and reproduction

The [CLIFF Test Suite](https://github.com/cliff-format/cliff-test) records
the study at revision `4170079`. In that checkout, see
`docs/context-study.md` for the procedure and `datasets/context-v1/focused.json`
for the selection. The report, aggregate data and comparison table are in
`benchmark/focused-v1.2/`. Filter `comparison.csv` to `scope=official` to
recover the three rows above. Replaying individual judgments requires the
original local receipts.

The experiment mapped the original PO keys to controlled inputs and
verified all 252 distinct prompts. A separate raw SDK round trip preserved
none of the 36 original key and translation pairs exactly. A changed key
alone can cause this mismatch. The study used the verified mapping for
every translation. Check key preservation separately when migrating a
project.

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
