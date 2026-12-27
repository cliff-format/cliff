# CLIFF Design Rationale

This document records **why** CLIFF looks the way it does. It follows the
tradition of the YAML and TOML design documents: every syntax decision has a
recorded reason.

## 1. Why a working format, not an interchange format

XLIFF calls itself an "Interchange File Format": its job is moving data
between tools. CLIFF's job is bigger: **one lossless file for the whole
lifecycle** — extraction, translation, review, delivery. Interchange is one
function of that file, not its identity.

CLIFF is named **Integrated** because it is a working format, not merely an
interchange wrapper, and its README states goals, non-goals, and implementation
artifacts the way TOML, YAML, WHATWG HTML, and GeoJSON do.

## 2. Why line-oriented, not tree-shaped

XLIFF is a tree (`<file><group><unit>...`) and JSON is a tree. Trees are
machine-friendly but hostile to autoregressive LLM editing: a deep edit must
keep every ancestor open and align every closing tag.

CLIFF is a flat sequence of typed lines. The current section sets the context
path; the `<id>` marker starts a record; `key: value` lines attach to the
nearest record positionally, and their indentation carries no meaning.
Changing one field requires no matching section end tag. A misplaced marker
can still change the identity or inherited context of later entries. Check
the complete set of canonical IDs and effective values after an edit.

## 3. Why `[group.path]` sections

- INI-style sections are decades old, unambiguous, and need no closing mark.
- Dotted paths make nesting explicit in every line: `[video]`,
  `[video.advanced]`. No nested brackets, and no ambiguity about where a moved
  line belongs.
- The path participates in the canonical ID
  (`namespace.clan.group-path.entry-id`), satisfying the family → group →
  entry key model without a separate `id` field.

A group can provide shared context once. An entry can add a detail that
distinguishes its meaning from a similar label. In the [UI translation
study](comparison.md#ui-translation-quality-and-value), the tested model
used the same scene more reliably on an entry than on a group. Both
placements resolved to the same effective context in the test files.

## 4. Why `:` and `=` both, and why canonical is `key: value`

- `key: value` is the CLIFF-native form; `key = value` is what INI/TOML users
  expect and what many humans reflexively type.
- Accepting both costs a parser one token of lookahead ("first `=` or `:`
  outside a string") and costs nothing in ambiguity, because keys are
  lowercase names that never contain either character.
- Surrounding whitespace is tolerated for hand-written files, but the
  canonical serializer always emits `key: value` with exactly one space. This
  keeps determinism for machines while being forgiving to humans — the YAML
  lesson applied in the opposite direction: YAML paid a huge complexity price
  for permissive whitespace, so CLIFF permits whitespace only where it cannot
  change meaning.
- Long values may wrap across physical lines as C-style adjacent quoted
  strings for any scalar string field (`source`, `target`, `info`,
  `standard`, `context`, …), concatenated verbatim with no inserted
  character; `\n` remains the only real line break. List fields may wrap as
  bare single-line lists that merge in order, so no bracket pair ever spans
  lines. Continuation lines may be indented to align with the opening
  quote/bracket so wrapped values remain easy to scan. Repeated fields are
  rejected outright — every key appears at most once per scope — so
  "multi-line" always means continuation, never duplicate keys. Text blocks
  are deliberately rejected.

## 5. Why identifiers have a character set but no style rule

CLIFF 1.0 restricted all names to lowercase kebab-case everywhere: keys, IDs,
group segments, and fixed tags. The reason was real:

- LLMs drift between `InvSwordIron`, `inv_sword_iron`, and `inv-sword-iron`,
  silently breaking translation-memory keys.
- Case-sensitive uniqueness checks then produce duplicate keys with identical
  meaning.

CLIFF 1.1 keeps the concern and splits the answer.

**What the format decides** is the character set and the identity rules: a name
may use ASCII letters, digits, `_`, and `-`, must contain at least one
character, must not contain `.`, and is case-sensitive and **never rewritten by
a parser**:

```
name-char = ALPHA / DIGIT / "_" / "-"
```

**What the project decides** is style: kebab-case, PascalCase, or the mixed
habits an existing engine manifest already uses. `style/README.md` records the
recommendation; nothing enforces it.

Two things convinced us the 1.0 rule was backwards:

1. **An identifier is a translation match key, not a display string.** It is
   the string a translation memory, an engine manifest, or a downstream
   resource already uses. When a project imports `Menu.Button.Save` from an
   engine, or keeps a glossary called `TheBlockOfGrass`, enforcing CLIFF's
   spelling means *rewriting the keys* — and a rewritten key is a lost
   translation. The format was making a style decision on behalf of data that
   already had one.
2. **The drift problem is a recommendation's job.** Consistency is still worth
   having within a file, and a style guide plus an opt-in lint (`--style`)
   delivers it without turning a cosmetic choice into a parse error. A
   validator that rejects `bad_id` cannot also be the validator for a project
   whose ids came from Android resource names.

What did **not** relax is equally deliberate. Fixed-vocabulary tags (`type`,
`emotion`, `status`, `variant`) stay lowercase kebab-case words from closed
sets. Those are not identifiers a project chooses; they are slots this
specification defines, and a closed set that tolerates `Final` next to `final`
is not closed (§12).

`.`, however, stays forbidden inside a name even though it is a natural
separator for dotted keys imported from i18n JSON. The dot is the separator of
group paths and of canonical IDs, and a name that could contain one would make
`namespace.clan.group.entry-id` ambiguous in both directions — the identity
model is the one thing this format cannot make fuzzy. Importers fold a dotted
key into a group path, or replace the dot; both are reported.

Language tags remain BCP 47 and keep their own casing rules, because they are
not names.

## 5a. Why one optional trailing `,` or `;` is standard but not canonical

Hand authors and models punctuate reflexively. In 1.0, one stray comma at the
end of a line rejected the whole document, which is a bad trade: the comma
carries no information, and the error costs a full validation round trip.

1.1 therefore makes at most one trailing `,` or `;` legal on every line, with
three deliberate boundaries:

- **One, not many.** `;;`, `,,`, and `, ;` stay errors. Accepting a run would
  make the boundary between a value and punctuation undecidable, and
  "decidable" is the property the format is selling.
- **Only after the closing quote or bracket.** The terminator is recognized
  when the line's value has been consumed, so `source: "a,b;"` keeps its value
  intact. A separator that can appear inside data and also terminate it is
  exactly the kind of ambiguity §4 avoids.
- **Never canonical.** The serializer does not emit it, so it cannot spread
  through a file by copy-paste. Accepting input liberally while writing
  canonically is the same posture as `key = value`. It is also why the style
  guide tells writers not to use it: legal is not the same as recommended.

## 5b. Why a key is never quoted, and why tolerant parsing accepts one

The grammar settles the first half without a rule of its own: `key = name`
(§5.5), and a `name` is `[A-Za-z0-9_-]+`, so `"status": final` is not a field line
at all. A `name` also carries no payload that quoting could protect — no legal key
contains a space, a colon, a quote, or anything else a writer would escape — so
there is nothing a quoted key could express that a bare one cannot.

**That is why §6.1 states no rule about it.** The section does have to state that
tags are never quoted (C.2.3) and that list-typed fields are always written as
lists (C.2.1), and the reason is the opposite one: `"final"` *is* a well-formed
`value` and `objective` *is* a well-formed `name`, so without a sentence saying
otherwise both lines read as legal. A quoted key has no such reading, and every
clause lives where the grammar leaves a gap. Adding a symmetric bullet for keys
would state a rule the grammar already enforces and imply that the two cases are
alike when the whole point is that they are not.

There is a second reason the quotes stay out, and it is about where the line
starts. A line whose first token is a quoted string is already meaningful in
CLIFF: it is a continuation of the preceding string field (§6.1). If `"source":`
were well formed, a parser would have to decide whether a leading `"` opens a key
or continues a value, and a wrapped value line like `"…" "…"` would sit one colon
away from being a field. The format's core promise is that a line's shape tells
you what it is, so the first token keeps exactly one meaning.

Tolerant parsing accepts the form anyway, as Appendix C.2.7, because the deviation
is pure shape: removing the quotes around `"context"` yields `context` byte for
byte, with no inference about what the author meant. That is the same operation
C.2.3 already performs on a quoted tag and C.2.4 on a quoted entry id, and it is
the class of error a translation pipeline actually receives — quoting a key is a
reflex, and the repair costs nothing to decide.

Three boundaries keep the relaxation from widening anything:

- **The key sets are untouched.** The unquoted text is checked against the legal
  keys of the scope the line sits in, so `"context"` in a group is still a
  scope error and `"translater"` is still an unknown key (§C.5). The repair can
  remove quotes; it can never legalize a word.
- **The enclosed text must be a name.** Escapes are not processed and no
  character outside `name-char` is accepted, so the tolerant parser is never
  asked to guess where a quoted key ends.
- **Nothing here is style, and nothing is canonicalized differently.** A quoted key
  is rejected by the grammar rather than by a style recommendation, so it has
  nothing to say to `style/README.md`, exactly as identifier casing — which *is* a
  project style decision (§5) — has no bearing on whether a document conforms. §5a
  is the opposite case and worth keeping distinct: there the trailing terminator is
  legal input that only the style guide discourages. And because a serializer emits
  keys bare, the relaxed form cannot spread by copy-paste.

Two neighbouring designs were rejected. Making a quoted key *valid* rather than
tolerated would put two spellings of every line into the grammar and reintroduce
the leading-quote ambiguity for every strict parser, which is the cost CLIFF
refuses to pay elsewhere. Treating it as identifier normalization (C.2.5) would be
worse than useless: normalization rewrites characters outside `name-char`, but a
key is not an arbitrary identifier — a word that is not in the closed key set is
an unknown key, and normalizing it would launder a typo into a valid-looking
field. The relaxation therefore reports `name-quote` and then applies the
ordinary key rules unchanged.

## 6. Why the recommended layout is `<target-language>/<clan>.cliff`

- A large project has many clans and many languages. Unreal Engine's
  convention — one folder per language — makes the **delivery boundary** the
  **directory boundary**: the Japanese team checks out and ships `ja-JP/`,
  the Spanish team `es-ES/`, CI diffs stay inside one folder, and a language
  pack is the folder itself. The flat layout (`settings.zh-CN.cliff`) would
  put hundreds of mixed files in one directory.
- The flat name `<clan>.<target-language>.cliff` remains valid for
  single-language projects and small tools; the two layouts resolve to the
  same two facts (clan, target language) and conflict is a warning.
- The header is authoritative: `namespace`, `clan`, `source-language`, and
  `target-language` are all required, and authoring plugins/editors fill them
  in automatically. The layout is a delivery convention that SHOULD agree with
  the header; it never supplies missing header values. Files get renamed,
  moved, and pasted, so the header keeps the file self-describing.
- **Why the mismatch is a warning and not an error (1.1).** The layout is a
  convenience for humans and CI, not a property of the data. A file copied into
  a working directory, attached to a ticket, or written by a generator has lost
  its name without losing a single fact — the header still carries all four
  identity fields. Reporting a mismatch as an error made the *file's location*
  a conformance requirement, which is the one thing a self-describing format
  should not need. A project that wants it enforced turns on an explicit strict
  mode, so the choice is visible instead of implied.
- `source-language` and `target-language` must be valid BCP 47 tags; a
  per-entry language exception belongs in that entry's `context`, not in the
  header.

## 7. Why the header is small and generic

CLIFF keeps a small, generic header:

- identity (`namespace`, `clan`, `source-language`, `target-language`,
  `variant`) — all four identity/language fields are required, and authoring
  plugins/editors fill them in automatically;
- `title` — one short family description;
- `info` — free prose for anything the whole family needs to know (setup,
  audience, characters, domain);
- `standard` — translation policy lines;
- `dependency` — a list of relative paths to prerequisite glossaries and
  reference documents.

Terminology lives in a dedicated `variant: glossary` file. Structured
per-text attributes (`type`, `emotion`, `status`) live on the entry where they
belong. This matches the XLIFF 2.2 approach of optional modules and keeps the
core generic.

## 8. Why `type` is required and closed

Translation quality depends on knowing *what* is being translated: an isolated
noun, a UI label, narration, a pun. Free text ("kind of text") drifts; a
closed 26-tag set does not.

`type` is required per entry but inheritable from the group, so a screen of
labels pays the cost once. The closed set is deliberately split into three
families — word-level, phrase-level, text/function-level — because they map to
different translation strategies (dictionary lookups, term management, and
discourse translation).

## 9. Why `emotion` defaults follow `type`

Requiring `emotion` on every entry would add tokens without adding
information: a settings label is objective by default, and a line of dialogue
is neutral until annotated. CLIFF therefore:

- adds `objective` (informational default) and `mechanical` (robot delivery)
  to the emotion vocabulary;
- defaults non-speech types to `objective` and speech types (`dialogue`,
  `monologue`, `idiom`) to `neutral`;
- lets an explicit `emotion` always override the default.

## 10. Why `status` is required

`status` drives the whole lifecycle and is meaningless when guessed. A
required, explicit state removes the "which phase is this file in" ambiguity
that a default status created. The four tags — `initial`, `translated`,
`reviewed`, `final` — are identical to the XLIFF 2.x state model; `initial`
means "no target text yet" (extraction state) and is the only status that may
omit `target`. The cost is one short line per entry.

## 11. Why `speaker`/`listener`/`scene` are not fields

Speaker, listener, and scene are useful for game dialogue but not universal,
and an optional field would be skipped by developers exactly as often as a
free-text field. CLIFF folds attribution into `context` prose and does not
define a structured speaker field: when `type` is `dialogue`/`monologue`, the
model already knows someone is speaking, and `context` carries who.
Machine-readable identity can be reconstructed by tools from the canonical ID
and group path when needed.

## 12. Why CLIFF 1.2 declares the message format

A brace can be part of a message pattern, a code example or a literal
character in dialogue. In the [external text audit](https://github.com/cliff-format/cliff-test/blob/main/benchmark/external-v1.2/report.md),
two packets contained literal closing braces that CLIFF 1.1 rejected.
The same text passed in 1.2 using the default `plain` format. See the [archived audit](https://github.com/cliff-format/cliff-test/blob/v1.1/benchmark/external-v1.1/report.md).

For a pattern, declare `mf1` or `mf2` on the header, a group or an entry.
The effective declaration applies to both sides of an entry. On the
392-entry benchmark, declaring 20 MF1 patterns added 100 tokens compared
with 1.1 under the same workflow. Readers retain the old interpretation
when opening a 1.0 or 1.1 file.

## 13. Why messages live inside strings

The file grammar handles quoted strings. The selected message grammar
handles plurals, selectors and placeholders within the decoded values.
A tool can distinguish malformed file syntax from a message validation
error and report incomplete runtime checks separately.

## 14. Why `max-width` counts display cells

`"OK"` and `"确定"` are both two characters but two vs. four rendered cells.
UI overflow bugs are about rendered width, so CLIFF measures UAX #11 display
cells: Latin/digit/halfwidth = 1, CJK/fullwidth/emoji = 2, combining marks = 0.

## 15. Why comments are inert

CLIFF reserves `#` lines for developer notes. Store translation guidance in
`context` and source locations in `reference` so canonical serialization
preserves them.

PO uses structured comments for several kinds of metadata. Extracted
comments (`#.`) can describe the scene and reference lines (`#:`) identify
source locations. Preserve them when preparing PO input. The
[UI comparison](comparison.md#ui-translation-quality-and-value) retained
both. When importing PO into CLIFF, follow the [interoperability rules](../spec/cliff-1.2.0.md#18-interoperability).

## 16. Fields deliberately omitted

| Omitted field | Reason |
| --- | --- |
| `engine`, model name | Tool-chain metadata, not translation data |
| `confidence` | Runtime quality signal, not an interchange property |
| `date`, `author` | Filesystem/VCS metadata |
| `previous-source`/`previous-target` | VCS/diffing is the system of record |
| translation-memory data | Belongs in a TM database |
| `msgid_plural`/`msgstr[n]` | ICU MessageFormat replaces plural arrays |
| segment-level markup (`<mrk>`, `<ph>`) | ICU placeholders carry the same information without structural tags |
| `term` header lines | Handled by `variant: glossary` files referenced via `dependency` |
| `character`, `genre`, `audience`, `setting`, `register` | Folded into generic `info` prose |

## 17. How nested groups stay readable without closing tags

A tree format pays for nesting with closing delimiters; CLIFF pays with a
flatter look. The mitigation is a **Markdown-style outline**:

- `[group]` is the heading; the dotted path shows the depth.
- A blank line before every section and entry is the paragraph break.
- `<id>` is the list anchor; fields are flat, and indentation carries no
  meaning (INI/TOML style).
- Canonical serializers MAY indent nested section lines by two spaces per
  path depth — a purely cosmetic cue, because the path on the line remains
  authoritative and the parser ignores the indentation:

  ```cliff
  [video]
  context: "Video settings."

  [video.advanced]
  context: "Advanced video settings."
  ```

There is no closing marker to forget, and a reader never has to scan upward
to find one. Tool UIs render the dotted path as a tree; the file itself stays
flat and line-local.

## 18. Why the spec and tests are separate repositories

Following TOML (spec vs `toml-test`) and WHATWG (standard vs test suites),
the normative specification lives in `cliff/` while the reference validator,
fixtures, benchmarks, and quality rubrics live in `cliff-test/`. The
specification says *what*; the test project says *how well*.

The style guide lives **inside** the specification repository (`style/`) even
though it is informative. The split between normative and informative material
is a labelling question, not a repository question: the two documents must
agree about the character set, the canonical form, and the recommended shapes,
and the drift-guard test in the reference implementation reads both. Putting
them in one repository makes that agreement enforceable in one commit;
splitting them would make the style guide the one document most likely to go
stale without anyone noticing.
