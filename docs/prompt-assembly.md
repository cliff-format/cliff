# CLIFF Prompt Assembly for AI Translation

CLIFF 1.2 is designed so a translation model can read the same file it will
edit. No intermediate JSON wrapping is needed. This document defines the
recommended (non-normative) prompt assembly.

## 1. Presentation

Send the model:

1. the `CLIFF 1.2` version line and the header;
2. the current section header and its group metadata;
3. the batch of entries to translate (each with its effective context);
4. instruction lines built from the header `standard` fields;
5. the referenced glossary entries relevant to the batch (from the files
   listed in `dependency`), in CLIFF `variant: glossary` form.

Omit CLIFF developer comments from the prompt. Preserve line boundaries
when removing them. For PO imports, map extracted comments and references
to [CLIFF fields](../spec/cliff-1.2.0.md#18-interoperability) before
assembling the prompt.

## 2. Effective context computation

Resolve the complete file before selecting a batch. Include the ancestor
groups that contribute metadata, even when their declarations come later in
the file. Preserve assignments, replacements and clears. For each entry,
check `format`, `context`, `type`, `emotion` and `max-width`. Keep absent
values distinct from explicit empty values. Include relevant glossary terms.

When authoring an ambiguous label, put details specific to that label in
its entry. For example, explain that *Add* combines color channels. Keep
shared instructions on the group. If a batch relies on inherited context,
explain which entries the group fields cover. The [UI study](comparison.md#ui-translation-quality-and-value)
tested one label per request. Check multi-entry batches separately.

## 3. Recommended prompt

```text
Translate the following localization file from <source-language> to
<target-language>.

Rules:
- Keep the CLIFF structure exactly: version line, header keys, group paths,
  entry ids, field keys, and the order of entries.
- Copy every identifier byte-for-byte. Do not recapitalize an entry id, do not
  add or remove underscores, and do not "tidy" a group path: the id is the
  match key, and a renamed id throws away the existing translation.
- Fill in target for each entry and set the correct status.
- Use the same declared format for source and target. Treat braces in plain
  text as literal. Preserve arguments and selectors in mf1 and mf2 messages.
- Follow the standard lines and the attached glossary entries.
- Match the declared type and emotion tags.
- Respect max-width display cells (Latin/digit=1, CJK/fullwidth/emoji=2).
- Translate with faithfulness, expressiveness, and elegance: keep wordplay
  and register; use natural <target-language> word order.

<CLIFF document here>
```

## 4. Batch boundaries

Batch by section. Never split an entry, and always repeat the section header
and its group metadata in each batch. Entries carry their own context, so
cross-section dialogue dependencies should be summarized by the authoring
tool in the entry `context` field.

## 5. Validation feedback loop

After the model edits the file, run the validator. Because every error
reports a line number and the allowed values, the corrective prompt is:

```text
The file failed validation. Fix only these lines:

<validator output>

<original or minimal surrounding CLIFF lines>
```

Do not ask the model to reformat the whole file; line-local repair is CLIFF's
failure-recovery model.

If the model output must be salvaged rather than sent back — a batch job, a
long file, a model that cannot be re-prompted — parse it in tolerant mode
(`cliff_format parse --tolerant`, or `validate --tolerant`) and feed the
resulting repair report back as the corrective prompt. Appendix C of the
specification defines exactly what tolerant parsing may and may not repair;
it never guesses a missing field, a tag outside its vocabulary, or an
invalid message. Review each repair and validate the result before saving.
