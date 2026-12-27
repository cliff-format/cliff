# Editing CLIFF 1.2 with a model

The [offline benchmark](https://github.com/cliff-format/cliff-test/blob/main/benchmark/offline-v1.2/report.md)
checked 100 sequential CLIFF edits and 304 applicable CLIFF edits across
the core corpus. All passed. A deterministic editor applied these changes.
The [UI translation study](comparison.md#ui-translation-quality-and-value)
scored individual translated labels. Neither test estimates how often a
model edits a complete file correctly.

## 1. Preserve identity

Compare the namespace, clan, group path and local ID before merging work.
A case change renames a key. A local name can appear in multiple groups.
Reject unexpected additions, omissions, duplicates and moves.

## 2. Preserve effective fields

Resolve the complete document before splitting a batch. Keep ancestor
declarations and the difference between assignment, replacement and clearing.
A valid edit to one group can change the interpretation of many entries.

## 3. Validate the result

| Edit | What to check |
| --- | --- |
| Change a quoted value | Check outer escapes and the declared message format. In plain text braces are literal. |
| Change a marker | Compare IDs, effective metadata and entry order after parsing the entire document. |
| Change whitespace or comments | Check continuation boundaries. A blank or comment line can end a continuation. |
| Change `format` | Validate both source and target under the new declaration. |
| Fill in a translation | Check status, source preservation, placeholders, terminology and display width. |

## 4. Handle diagnostics

Use [strict validation](../spec/cliff-1.2.0.md) for deliverables. Keep
incomplete checks visible. A tolerant import must record its repairs.
Review them before merging and revalidate the canonical file. Keep the
original if validation or export fails. Check rendering separately.

## 5. Prepare a batch

Keep the header, relevant ancestor groups and glossary terms. When removing
a comment, keep the line boundary so it cannot join two values. Treat the
resource as data. See [prompt assembly](prompt-assembly.md) for a sample.

## 6. Reproduce the edit test

The [ordered tasks](https://github.com/cliff-format/cliff-test/blob/main/tests/edit-robustness/tasks.json)
cover changes to translations, tags, metadata, spacing, order and identity.
The validator checks the parsed state and canonical output after each step.
Of the 100 steps, 97 changed the text and three already met the stated goal.
The [negative fixtures](https://github.com/cliff-format/cliff-test/tree/main/tests/conformance/1.2)
exercise rejection and diagnostic behavior separately.
