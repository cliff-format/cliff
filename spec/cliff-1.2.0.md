# CLIFF 1.2.0 — Contextual Localization Integrated File Format

- **Version:** 1.2.0
- **File extension:** `.cliff`
- **Media type:** `text/vnd.cliff` (provisional, unregistered)
- **Encoding:** UTF-8 (BOM optional), LF preferred, CRLF accepted
- **Normative grammar:** [abnf/cliff-1.2.abnf](abnf/cliff-1.2.abnf)
- **Previous versions:** [1.1](cliff-1.1.0.md) and [1.0](cliff-1.0.0.md)
- **Recommended style:** [../style/README.md](../style/README.md) (informative, not normative)
- **License:** MIT

> CLIFF is the Contextual Localization Integrated File Format. CLIFF is not an
> interchange wrapper around other formats: it is the single lossless
> **working format** for the whole localization lifecycle.

All text in this specification is normative unless otherwise labeled.

---

## 1. Introduction

CLIFF is a **line-oriented, context-first data format for translators**. One
file describes one translation family (`clan`): a coherent body of content
such as all settings text of an application, one act of a game story, a film's
subtitles, or one product catalog.

A CLIFF file carries enough context natively — situation, content type,
emotion, glossary dependencies, translation standards, and width limits — that
a translator (human or LLM) never has to translate in the dark. It is designed
to support **faithfulness, expressiveness, and elegance** ("信达雅", also called the three elements of translation)
throughout the lifecycle: extraction, translation, review, and delivery all
use the same lossless file.

CLIFF is designed for two consumers whose needs usually conflict:

1. **Human translators and localization engineers**, who need rigor,
   type-checkable metadata, fixed vocabularies, and interoperability with
   XLIFF, PO, and Fluent toolchains.
2. **Large language models**, which edit text autoregressively and must never
   corrupt structure by producing unbalanced tags or brackets.

The format therefore uses **only line-local syntax**: every construct is one
line; there are no multi-line open/close pairs in the structural grammar.
The closed vocabularies for `type`, `emotion` and `status` let tools check
the content type, tone and review state.

**Implementation note (informative).** In a [study of six English UI labels](../docs/comparison.md#ui-translation-quality-and-value),
the tested model passed more trials when the same `context` appeared
on the entry than when it appeared on the group. All layouts
supplied context. The study did not test the effect of requiring metadata.

## 2. Goals and objectives

CLIFF exists to:

1. Provide **one lossless, self-contained file format** for the entire
   translation lifecycle — extraction, machine/human translation, review,
   delivery — instead of an interchange-only wrapper (XLIFF) or a runtime
   message format.
2. Put **context first**: situation, content type, emotion, glossary
   dependencies, and translation standards are first-class data, never
   comments, so "faithfulness, expressiveness, and elegance" is an actionable
   target rather than a slogan.
3. Be **optimized for LLM translation workflows**: minimal token cost,
   edit-safe line-local syntax, and enforced structured attributes.
4. Be **easy for humans to read and write**: markdown-like surface habits,
   tolerant `:` / `=` assignment, generous but deterministic whitespace rules,
   and instantly recognizable groups and entries.
5. Be **easy for machines to parse**: a line parser followed by document binding, an ABNF
   grammar, a reference validator, and a JSON-shaped data model. No parser
   needs a document-level stack.
6. Reuse **existing standards** instead of inventing new ones: BCP 47, XLIFF
   concepts, Unicode MessageFormat (MF1/MF2), UAX #11 display widths, CLDR.
7. **Let each project name its own identifiers.** 1.2 defines which characters
   an identifier may contain and stops there; casing and word-joining habits
   are a project style decision ([../style/README.md](../style/README.md)),
   not a conformance requirement.

### 2.1 Non-goals

- CLIFF is **not a runtime localization engine format**. It is an authoring,
  working, and delivery format; runtimes should consume compiled resources.
- CLIFF does **not store translation memories, revision history, engine
  confidence, dates, or authors**. Those are tool-chain/VCS data.
- CLIFF does **not define UI**. It defines data.
- CLIFF is **not a general serialization format** (unlike YAML/JSON). It has a
  fixed translation data model with a closed field vocabulary.
- CLIFF does **not define a naming convention** for identifiers or files. It
  defines the character set, the uniqueness rules, and the style guide that
  projects are recommended to follow.

## 3. Quick example

```cliff
CLIFF 1.2
namespace: demo
clan: settings
source-language: en-US
target-language: zh-CN
title: "Demo application settings"
info: "End-user UI strings of the demo app; shown in the settings screen."
standard: "Keep UI terms short; do not translate product names."
dependency: ["../shared/terms.zh-CN.cliff", "docs/style-guide.md"]

[video]
context: "Video settings screen."
type: label
emotion: [objective]
max-width: 12

<resolution>
source: "Resolution"
target: "分辨率"
type: noun
emotion: [objective]
status: final

<Fullscreen>
source: "Fullscreen"
target: "全屏"
type: noun
status: reviewed
context: "Toggle label on the video settings screen."
```

The same file is valid for humans (tolerant `=` and whitespace, optional
trailing `,` / `;`) and is canonicalized by any serializer to the form above.

## 4. Conformance

The keywords in capitals are interpreted as described in [BCP 14](https://www.rfc-editor.org/rfc/bcp/bcp14).

A 1.2 reader MUST support 1.0, 1.1 and 1.2. It MUST determine the declared version before interpreting fields and validate the original version line under the selected grammar. An unsupported version MUST be rejected. Message content MUST NOT determine the version.

A tool editing a 1.0 or 1.1 document MUST retain its declared version and applicable legacy grammar, message interpretation, validation and serialization rules. It MUST preserve independent legacy interpretations of source and target. An edit that cannot be represented in the declared version MUST fail explicitly when saving to that version. Implementations MUST NOT silently upgrade, downgrade, or erase a validation failure.

A structural reader MAY return unvalidated content. A strict validator MUST check the outer grammar, all field constraints and the static requirements below. An implementation unable to complete a required check MUST report an incomplete check and MUST NOT assert validity. A known validation error takes precedence over an incomplete check. Delivery verification MUST report its status separately.

A strict document validator MUST support the three formats. Its result is invalid for any known static error, incomplete if a required check remains undecided and no error is known, otherwise valid. A canonical export requires static validity, not delivery success. A tool MAY save clearly identified unverified source drafts. No failed export may replace the original. A diagnostic category tied to a version applies only to documents of that version. Tests of historical versions MUST use their native grammar even where a later reader was more permissive.

## 5. Lexical structure

### 5.1 Characters and encoding

Decode strict UTF-8 once. Ignore at most one initial BOM and reject a second adjacent BOM. Fold CRLF to LF, reject bare CR, and supply a missing final LF for parsing only. Only LF separates physical lines after folding. Within literals U+2028 and U+2029 are data. Unescaped C0, DEL and C1 are forbidden in literals. Escaped HT, CR and LF are permitted. WSP permits SP and HT wherever the grammar uses it, including between tokens. The version separator is exactly one SP. Determine the version from the first significant line only.

### 5.2 Physical lines and continuations

A blank line (optional WSP and at most one terminator surrounded by optional WSP) or a line starting with # after optional WSP ends continuation eligibility. Ignore the remainder of such comments. Preserve this boundary before removing these lines for grammar matching. Classify a strict section before a compatible continuation, both before any repair. Never reclassify a section because binding or validation fails. Join lists before testing field cardinality. Empty fragments contribute no items. Check every item and enforce aggregate limits. The final emotion list MUST be nonempty.

### 5.3 Whitespace and presentation

- **Canonical form:** no leading or trailing whitespace; exactly one space
  after `key:`; one space between list items; fields written flat with a
  blank line before each entry and each section for readability.
- **Wrapped continuation presentation:** when a long value is wrapped across
  physical lines for human-readable presentation, continuation lines SHOULD be
  indented so their opening quote or bracket aligns with the opening quote or
  bracket of the field value. Indentation remains non-semantic.

### 5.4 Comments

```cliff
# A full-line comment.
# Leading whitespace is allowed.
```

- A comment line starts with optional whitespace followed by `#`.
- There are **no inline comments**. `#` inside a quoted string or after a
  value is data or an error, never a comment.
- Comments are **developer notes only**. They MUST NOT carry information a
  translator needs; a translator MUST be able to delete every comment without
  losing translation context.
- Parsers MUST NOT preserve comments in the data model.

### 5.5 Names and tags

CLIFF 1.2 separates two kinds of bare word. They are different rules because
they answer different questions: a **name** answers "what is this thing
called" (chosen by the project), a **tag** answers "which of the fixed values
is this" (chosen by this specification).

A **name** is an ASCII identifier used for keys, entry IDs, group paths, and
the `namespace` / `clan` header values:

```
name      = name-char *name-char
name-char = ALPHA / DIGIT / "_" / "-"
```

- The character set is exactly: ASCII uppercase letters (`A`–`Z`), ASCII
  lowercase letters (`a`–`z`), ASCII digits (`0`–`9`), underscore (`_`), and
  hyphen (`-`). It is deliberately slightly wider than a conventional
  programming-language identifier: `InvSwordIron`, `inv_sword_iron`,
  `inv-sword-iron`, `Resolution`, and `200` are all names.
- A name MUST contain at least one character. An empty name (`<>`, `[]`) is a
  syntax error.
- A name MUST NOT contain a dot (`.`). The dot is the separator of group paths
  and of canonical IDs (§10.1); forbidding it inside names is what keeps
  `namespace.clan.group-path.entry-id` unambiguous in both directions.
- Names are **case-sensitive**: `Resolution` and `resolution` are two
  different identifiers and two different entries.
- A name MAY begin with a digit, a hyphen, or an underscore (`200`, `_x`,
  `x-` are names). A parser MUST NOT impose a stricter rule than the
  production above; a project that wants a narrower habit follows the style
  guide instead of expecting the validator to enforce it.
- **No case folding, no normalization.** A parser MUST NOT lowercase,
  upper-case, or kebab-case an identifier it read. The identifier is the
  translation match key (§10.3); silently rewriting it would break every
  translation memory that already uses it.

A **tag** is the value of a fixed-vocabulary field (`type`, `emotion`,
`status`, `variant`). Tags retain the original restrictions:

```
tag-name = %x61-7A *( %x61-7A / DIGIT / "-" )
```

Tags are lowercase kebab-case ASCII words drawn from the closed sets in §12 and
§13. `type: noun` and `status: final` are tags; `type: Noun` is an invalid tag
and a validator MUST report it as a vocabulary error. Tags stay narrow on
purpose: a closed vocabulary that tolerates spelling variants is not closed, and
the whole value of `type`/`status` is that a near-miss is loud (§12).

A **string** is a single-line string delimited by either double quotes or
single quotes. Both delimiters share identical semantics; the canonical
serializer always emits double quotes:

```cliff
"Resolution"
"Anvil says: \"That is a fine blade.\""
'Anvil says: "That is a fine blade."'
"Line one\nLine two"
```

Recognized escapes:

| Escape | Character | Valid in |
| --- | --- | --- |
| `\"` | U+0022 | double-quoted strings |
| `\'` | U+0027 | single-quoted strings |
| `\\` | U+005C | both |
| `\n` | U+000A | both |
| `\r` | U+000D | both |
| `\t` | U+0009 | both |

All other characters — including `#`, `{`, `}`, `<`, `>`, `[`, `]`, `:`, `=`,
`,`, `;`, and non-ASCII Unicode scalar values — may appear literally inside
strings, except that the closing delimiter itself must be escaped (an
unescaped `"` ends a double-quoted string; an unescaped `'` ends a single-quoted
one). A string MUST NOT contain a raw newline, raw tab, or unescaped control
character. Unknown escape sequences are errors. Note that English apostrophes
(`It's`) are fine inside double-quoted strings and must be written `\'`
inside single-quoted strings.

A **path string** (used by `dependency` and `reference`) is an ordinary quoted
string holding a relative POSIX-style path such as `"../shared/terms.zh-CN.cliff"`
or `"docs/style-guide.md"`. Forward slashes SHOULD be used; consumers MUST
resolve paths safely (see §19).

### 5.6 Line terminators

A version, blank, comment, section, entry, or field line MAY end with **at most
one** optional terminator character, `,` (U+002C) or `;` (U+003B), before any
trailing whitespace:

```cliff
namespace: demo,
[Video];
context: "Video settings.",
```

Rules:

- A terminator carries **no meaning**. It never separates, joins, changes, or
  truncates anything: the line means exactly what it would mean without it.
- Stripping is defined on the **closing quote**: the terminator is recognized
  only after the whole line's value has been consumed, so a `,` or `;` inside a
  quoted string is ordinary payload. `source: "a,b;"` has the value `a,b;`.
  Likewise the trailing comma inside a list (`emotion: [calm,]`) is the
  list's own optional trailing comma (§6.1) and not a line terminator.
- **At most one** terminator is permitted. `;;`, `,,`, and `, ;` are syntax
  errors, and so is any other trailing punctuation. Accepting one is
  leniency for hand authors and for models that reflexively punctuate;
  accepting a run of them would make the boundary between value and
  punctuation undecidable.
- Writers SHOULD NOT emit terminators, and the canonical serializer MUST NOT
  (§17.6). They exist so that a human or model habit does not become a
  validity error.
- Because the terminator is not part of any value, a parser MUST discard it
  before classifying the line, and MUST NOT report it as a repair.

## 6. Syntax

The first significant line MUST match `version-line` in the [grammar](abnf/cliff-1.2.abnf).

### 6.1 Fields

An inheritable key is exactly one of `format`, `context`, `type`, `emotion` or `max-width`. Groups and entries MAY declare any of the five keys. Of these keys, the header MAY declare only `format`. Each permitted position supports ordinary assignment, replacement and clearing. No other field, including an extension, may use the double colon. Neither a reset field nor a special reset value is defined.

Use the [1.2 outer grammar](abnf/cliff-1.2.abnf). The following productions replace the relevant field productions. A field whose key is `format` MUST additionally match `format-line` in full. Its only permitted values are the three case-sensitive bare tags shown below.

~~~abnf
field-line          = *WSP ( clear-field line-end /
                      valued-field line-end *continuation-line )
valued-field        = key assign-op value / inherited-key replace-op value
clear-field         = inherited-key replace-op
assign-op           = *WSP ( ":" / "=" ) *WSP
replace-op          = *WSP "::" *WSP
inherited-key       = %s"format" / %s"context" / %s"type" /
                      %s"emotion" / %s"max-width"
format-line         = *WSP %s"format" ( assign-op format-tag /
                      replace-op [ format-tag ] ) line-end
format-tag          = %s"plain" / %s"mf1" / %s"mf2"
~~~

After the key and optional horizontal whitespace, recognize contiguous `::` before `:`. A single `:` or `=` always requires a value. A double colon with a value replaces the inherited state. A double colon followed only by the permitted line ending, including optional whitespace and at most one terminator, clears it. An invalid value MUST NOT be reclassified as a clear. A clear closes the field immediately. No continuation may attach to it. A replacement with a value follows the original value type and continuation rules. A valid section header takes precedence over a list continuation. Blank and comment lines terminate continuation eligibility.

Every key MUST occur at most once per scope across all operators. All local declarations MUST be validated even when overridden or unused. These rules apply in both standard and glossary files. Inline operators do not apply to the contents of strings.

Both variants MUST contain at least one entry. A group MAY be empty. Header, group and entry fields MAY include x- extensions under §20. A strict validator MUST warn about unknown extensions and preserve them for writing. Other unknown keys are errors. Determine the value type by its field. Preserve spelling of opaque bare extension values and list items. Width is an ASCII decimal integer from 1 through 2147483647 inclusive, allowing leading zeros on input. No rounding or wrapping is permitted. Language tags MUST meet RFC 5646 well-formedness and BCP 47 validity under the declared registry snapshot. Report incomplete if required registry checks cannot be made. Preserve spelling on output. The reference SDKs use the [IANA registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) dated 2026-12-19.

- **Adjacent strings, C-style, across physical lines.** Any scalar string
  field (`source`, `target`, `title`, `info`, `standard`, `context`,
  `reviewer`, …) MAY continue onto following physical lines as additional
  quoted strings — the continuation lines repeat neither the key nor the
  separator, and may be indented to align under the opening quote:

  ```cliff
  info: "CLIFF is a translator-optimized, context-first data format for"
        "localization. It provides one lossless working file for the whole"
        "translation lifecycle — extraction, translation, review, delivery —"
        "and carries enough native context for faithful, expressive, elegant"
        "translation."
  ```

  Adjacent string literals are concatenated **verbatim, with no inserted
  character** — exactly like C. Writers own any spaces: include a trailing
  space at the end of a line, or a leading space at the start of the next,
  when the text needs one; CJK text typically needs none:

  ```cliff
  info: "CLIFF（Contextual Localization Integrated File Format，读作“cliff”）是一种"
        "面向翻译员优化的语境本地化数据格式。它为整个翻译生命周期（抽取、"
        "翻译、审校、交付）提供单一的无损工作文件格式，并原生提供充足语境"
  ```

Validate the merged value after binding (§9).

- **List continuation lines.** A list field (`emotion`, `dependency`,
  `reference`, …) may continue on following physical lines as bare lists —
  again no repeated key, and may be indented to align under the opening
  bracket:

  ```cliff
  dependency: ["../terms/terms.zh-CN.cliff"]
              ["docs/act3-script.md", "docs/style-guide.md"]
  ```

  Each `[...]` still opens and closes on the same physical line, so no
  bracket pair ever spans lines. The effective list is the ordered
  concatenation of all fragments. Strings inside a list never continue
  across lines.

See `continued-list` in the grammar. For example, `[calm]` starts a section and `[calm,]` continues a list. An orphan continuation is an error. Lists cannot nest.

### 6.2 Sections and groups

```abnf
section-line = *WSP "[" group-path "]" *WSP [ terminator ] *WSP LF
group-path   = name *( "." name )
```

- A section declares the **current group path** for all following entries
  until the next section or end of file.
- Nesting is expressed by path, never by nested brackets:
  `[video]`, then `[video.advanced]`. Each line carries the complete path, so
  a moved line never becomes ambiguous.
- **Human-friendly layout.** Section lines MAY be indented to *display* the
  nesting depth — two spaces per level, purely cosmetic — and the parser MUST
  ignore that indentation (the path itself remains authoritative):

  ```cliff
  [video]
  context: "Video settings."

  [video.advanced]
  context: "Advanced video settings."
  ```

  Top-level sections SHOULD sit at column 0, nested sections MAY be indented
  two spaces per depth as an optional visual cue, and a blank line SHOULD
  separate every section and every entry. Because there are no closing tags,
  a reader navigates exactly like a Markdown heading outline: the bracket
  path is the heading, the blank line is the paragraph break, and the `<id>`
  marker is the list anchor. Tool UIs SHOULD render groups as a tree from the
  dotted path; serializers MUST never invent a closing marker.
- Section path segments are names (§5.5) and therefore contain no `.`.
- A section path MUST be unique in the file.
- A section line MAY end with one optional `,` or `;` terminator (§5.6).
- Empty groups are permitted.

### 6.3 Group metadata (inherited context)

Immediately after a section line and before the first entry line, a section
MAY contain **group metadata fields**. Only these keys are permitted:

`format`, `context`, `type`, `emotion`, `max-width` and `x-` extensions.

Group metadata is inherited by every entry in the section (see §9). Group
metadata lines are written flat like any field; their position before the
first entry line identifies them. Once the first entry line appears, any
later field belongs to that entry until the next section.

### 6.4 Entries

```abnf
entry-line = *WSP "<" name ">" *WSP [ terminator ] *WSP LF
```

- `<resolution>` starts a translation entry; the entry id is the name inside
  the angle brackets, written as a bare name. Angle brackets have exactly one
  structural use in CLIFF: this single-line entry marker. There is no closing
  `</...>` tag, and `<`/`>` inside strings remain ordinary payload characters.
- The entry id is a **name** (§5.5): uppercase letters, digits, `_` and `-` are
  permitted; `.` is not. The id is case-sensitive, so `<Save>` and `<save>` are
  two distinct entries. A parser MUST NOT normalize the id it read.
- Entry lines MAY be re-indented by models; the marker itself is
  authoritative. A terminator MAY follow the closing `>` (§5.6):
  `<resolution>,`
- Entry fields are written flat, with no required indentation; attachment is
  positional (they follow their entry line until the next entry or section
  line). A blank line before each entry is the recommended visual separator.
  Indented entry fields remain valid as tolerant input, but they are not the
  canonical form.
- `source`, `type` (direct or inherited), and `status` are required.
  `target` is optional.

- Entry markers are subject to §10.

## 7. Header fields

Header fields appear after the version line and before the first section.

| Key | Type | Required | Repeatable | Meaning |
| --- | --- | --- | --- | --- |
| `namespace` | name | **required** | no | Namespace segment of canonical IDs |
| `clan` | name | **required** | no | Family segment; one file = one clan |
| `source-language` | BCP 47 tag | **required** | no | Source language |
| `target-language` | BCP 47 tag | **required** | no | Target language |
| `version` | string | no | no | Project or source-content version the translations correspond to, e.g. `"1.4.2"`; not the CLIFF spec version |
| `variant` | `standard` / `glossary` | no (default `standard`) | no | File variant; see §13 |
| `format` | format tag | no | no | Default message format (§9) |
| `title` | string | no | no | Short human-readable family description |
| `info` | string | no | no | Family-level information; may continue across lines (§6.1) |
| `standard` | string | no | no | Translation standards/policies; may continue across lines (§6.1) |
| `dependency` | list of path strings | no | no | Relative paths of prerequisite files (glossaries, style guides, source docs) |

`namespace`, `clan`, `source-language`, and `target-language` are all
required. Authoring plugins and editors SHOULD fill them in automatically, so
hand authors never type them. The file is therefore self-describing no matter
where it travels; the file layout (§11) is a delivery convention that SHOULD
agree with the header, never a substitute for it.

`namespace` and `clan` are names (§5.5): mixing case, using `_`, or starting
with a digit is permitted and is NOT a validity error. A project that wants a
uniform habit follows [../style/README.md](../style/README.md).

`source-language` and `target-language` MUST be valid
[BCP 47](https://www.rfc-editor.org/rfc/bcp/bcp47.txt) language tags.

Compare tags case-insensitively. See §6.1 for registry checks.

`info` carries free-form family description prose: conversation setup,
audience, characters, or domain. Only `title`, `info`, and `standard` carry
family prose, because everything else that matters per entry is structured
data on the entry itself.

`version` records the project or source-content version the translations were
made against (the source revision is the one workflow fact that no
translation can be verified without). Creation/modification timestamps and
author names belong to version control, not to the file; tools that need them
out of band MAY use `x-created` / `x-modified` extensions.

Example:

```cliff
CLIFF 1.2
namespace: IronForge-RPG
clan: game
source-language: zh-CN
target-language: en-US
version: "1.4.2"
title: "IronForge RPG — Act 3"
info: "The mountain city of IronForge, one week after the siege." "Anvil is a warm, plain-spoken dwarf blacksmith. Captain Mei is formal in public, warm to friends."
standard: "Preserve proper nouns; localize idioms for humor." "Keep UI labels under the declared max-width."
dependency: ["../terms/ironforge.terms.en-US.cliff", "docs/act3-script.md"]
```
<!-- fragment: Header only. -->

## 8. Entry fields

The **entry ID** is not a field: it is the name in the `<id>` entry marker.
This saves two quote tokens per entry and keeps the ID the only thing an entry
is anchored by.

| Key | Type | Required | Repeatable | Inherited from group | Meaning |
| --- | --- | --- | --- | --- | --- |
| `format` | format tag | no | no | **yes** | Shared by source and target |
| `source` | string | **required** | no | no | Source-language text; may contain ICU |
| `target` | string | no | no | no | Target-language text; may contain ICU |
| `type` | type tag | **required (direct or inherited)** | no | **yes** | Content/grammatical type of the text; see §12.1 |
| `emotion` | emotion list | no | no | **yes** | Emotion/delivery tags; default depends on `type`; see §12.2 |
| `status` | status tag | **required** | no | no | Translation status; see §12.3 |
| `context` | string | no | no | **yes** | Situation of this entry; group value then entry value are joined; may continue across lines (§6.1) |
| `max-width` | integer > 0 | no | no | **yes** | Maximum rendered display width in cells |
| `reference` | list of path strings | no | no | no | Source references, e.g. code or document locations. Always a list, even for one item; may continue as bare lists (§6.1) |
| `reviewer` | string | no | no | no | Latest human reviewer identifier |

Additional `x-` extension keys are permitted under the rule of §6.1.

Notes:

- `target` is optional so extraction and translation phases share one format.
  A writer MUST set `target` before declaring `status: translated`,
  `reviewed`, or `final`.
- `emotion` is optional because its default is derived from `type`. Writing it
  explicitly is still encouraged for dialogue and idioms. When written, it is
  always a list — `emotion: [neutral]`, never `emotion: neutral` (§6.1).
- **`speaker`, `listener`, and `scene` are not CLIFF fields.** When `type` is
  `dialogue`/`monologue`, the translator already knows someone is speaking;
  *who* is speaking belongs in `context` (e.g. `context: "Anvil speaks to the
  player at the forge."`). CLIFF deliberately does not provide an optional
  structured speaker field: an optional field would be ignored exactly as
  often as `context` is, while adding schema surface without adding
  guarantees.

## 9. Group inheritance

Within a document, the ancestors of a section are the explicitly declared sections whose paths are proper, case-sensitive, whole-segment prefixes of its path. Missing intermediate sections contribute no metadata. A section without direct entries can carry inherited metadata. Duplicate paths MUST be rejected. Neither indentation nor physical order changes binding. An ancestor declared later MUST participate. No external file or dependency contributes a declaration.

Process the header, actual ancestors from shortest to longest, the current group, then the entry. At each step, absence preserves the incoming state. A clear removes all upstream state for that key, including any header value, and records the clearing operation. It MUST NOT resume lookup above the clearing scope. A replacement starts a new value at that scope. Descendants inherit this resulting state and MAY change it normally.

| Key | Ordinary assignment | Finalization when unspecified or cleared |
|---|---|---|
| `format` | Override | `plain` |
| `type` | Override | An entry without an effective type is invalid |
| `emotion` | Override with the full nonempty list | Derive from the final entry type using §12.2 |
| `context` | Append one decoded fragment | No context |
| `max-width` | Override with a positive integer | No width constraint |

A group need not have a type. Clearing the type on an entry leaves that entry invalid. Never pass an inferred emotion down the tree. An explicit list remains in force when only the type changes. Join nonempty context fragments in scope order with one U+0020 between fragments. Preserve existing whitespace. A replacement discards all preceding fragments. With declarations since the last clear but only empty fragments, the result is a present empty string. Without any such declaration the result is absent.

The model MUST distinguish absence, ordinary assignment, replacement and clearing, preserving each explicit declaration at its authored scope. Processors SHOULD expose origins, context fragments, clearing locations and default derivations. Changes to paths or declarations MUST invalidate dependent computations. A partial read without the relevant ancestral environment MUST NOT claim complete binding.

The same effective format applies to the source and any current or future target. A present empty value differs from a missing field. Source is required. Target MAY be absent only for status `initial`. A present target with that status SHOULD receive a workflow warning.

For §12.3 and Appendix C.5, initial permits an absent or present target, including an empty string. The other statuses require a present target. An absent target never counts as a delivered translation. Empty text MUST NOT activate missing-translation fallback.

## 10. Canonical identifiers, keys, and engine adaptation

### 10.1 Names and uniqueness

- `namespace`, `clan`, group path segments, and entry IDs are names (§5.5) and
  MUST NOT contain `.`. The character set is `A–Z a–z 0–9 _ -`; casing,
  underscores, leading digits, and leading or trailing hyphens are all
  permitted and are not errors.
- Casing is significant, not conventional: a validator MUST NOT treat
  `Save` and `save` as the same entry, and MUST NOT fold either.
- The canonical ID of an entry in section `G` is:

```
namespace.clan.G.entry-id
```

Example: `namespace: demo`, `clan: settings`, section `[video.advanced]`,
entry `resolution` → `demo.settings.video.advanced.resolution`. With
`namespace: IronForge-RPG`, section `[Video.Advanced]`, entry `Fullscreen` →
`IronForge-RPG.game.Video.Advanced.Fullscreen`.

- Writers SHOULD choose stable, human-readable IDs and MUST NOT change them
  merely because the source text changed. The ID is the translation match key.
- Writers SHOULD follow the project's style guide for the *shape* of an ID
  (see [../style/README.md](../style/README.md)). Style is a recommendation:
  a validator MUST NOT reject a document because its IDs are PascalCase,
  snake_case, or mixed.

### 10.2 Identity and diagnostics

A short entry ID MAY recur in different groups. The case-sensitive canonical ID is `namespace.clan.group-path.entry-id`. Each canonical ID and each group path MUST be unique in its own domain per document. A group and an entry occupy distinct domains. A parent and child sharing a short ID do not override each other. The same canonical ID in other locale documents is not a duplicate within this document.

A document reader MUST preserve every occurrence and its source location. It MAY collect candidates incrementally. It MUST NOT report duplicate IDs, stop due to a duplicate, overwrite, merge or automatically rename any occurrence during ingestion. Only after completing structural parsing of the entire document, including the final unterminated line and any permitted repairs, MUST it evaluate and publish the whole set of conflicts for that revision in one batch. This applies to strict and tolerant modes. Unrelated semantic errors MUST NOT suppress the batch.

Report one `id.duplicate` error per conflicting canonical ID, including that ID and every entry marker, its original line text, one-based line and scalar column of the opening angle bracket. Exclude the initial BOM from column counting. An HT counts as one scalar. Original line text excludes the line ending. Include the first occurrence. Likewise report one `group.duplicate` per duplicate path at the opening brackets, retaining entries from all declarations in the ID check. Order occurrences by source position, then diagnostics by their first occurrence. Each duplicate invalidates the document. No ambiguous entry may be returned as a unique match or canonically exported. Short-only lookup with multiple matches MUST return ambiguity or all candidates.

If parsing is cancelled, aborted or limited before completion, never publish provisional duplicate diagnostics or an all-clear. Mark the identity check incomplete. After a complete scan with unresolved identities, report only provable conflicts, mark coverage incomplete and do not fabricate identifiers. A known duplicate MUST still invalidate a document even if reporting is limited. An empty result alone MUST NOT be used to indicate both incomplete coverage and a complete check without conflicts. A newer editor revision invalidates queued diagnostics from earlier revisions. Duplicate detection does not depend on rendering, message backends or successful inheritance.

Writers, merges and translation imports MUST match by canonical ID within the correct document and locale. Explicit downgrade MUST check destination short-ID uniqueness and refuse a claimed lossless downgrade on collision. Versions 1.0 and 1.1 retain their own uniqueness semantics.

### 10.3 Key vs ID

| Concept | CLIFF term | Meaning |
| --- | --- | --- |
| Entry ID | `<id>` entry marker | The stable, human-readable identifier inside the file. It is part of the canonical ID and is the translation match key. |
| Translation key | canonical ID | The globally unique key a tool uses to look up a unit across files, glossaries, and translation memories: `namespace.clan.group.entry`. |
| Engine key | (mapping) | The string an engine or runtime resource uses at run time (a hash, a path, a numeric index). It is NOT stored in CLIFF. |

CLIFF deliberately has **no separate `key` field**: two identity systems in one
file would drift. If an engine cannot use the canonical ID directly, the
converter owns the mapping and may emit it out of band (a `.map.json` or the
engine's own resource format). A hash ID may be *globally unique*, but it is
meaningless to a reviewer and brittle to regenerate; CLIFF keeps meaningful
IDs in the file and lets engines keep their hashes in their own resources.

Because 1.2 permits mixed case, an importer that must fold foreign identifiers
(e.g. a JSON key `InvSwordIron` into an ID) SHOULD preserve the source spelling
when it is already a valid name, and MUST report any identifier it had to
rewrite.

### 10.4 Game-engine and app adaptation

| Engine / pipeline | What it wants | CLIFF adapter rule |
| --- | --- | --- |
| Minecraft / lang files | flat `key=value` | flatten canonical ID → `namespace.clan.group.entry` (or a configured prefix + `group.entry`); preserve the key on re-import so IDs stay stable |
| Unreal (Localization Dashboard) | `namespace, key` inside culture folders | map canonical ID → UE `namespace`/`key` (e.g. namespace = `clan`, key = `group.entry`); `target-language` selects the culture folder |
| Unity (I2 Localization / string tables) | `term` = key | use canonical ID as the term; entry `type` can drive gender/plural handling |
| Godot / CSV importer | `key, source, target` columns | key column = canonical ID |
| Web/i18n JSON (i18next etc.) | nested or dotted keys | flatten to dotted canonical ID, or nest `namespace.clan.group` then `entry` |

Converters MUST keep the mapping deterministic in both directions so
re-extraction and re-import do not regenerate keys. A converter that folds case
MUST do so only when the target format requires it, and MUST report every
renamed identifier.

## 11. File layout and naming

The layout and the file name are **recommendations**, not conformance
requirements of CLIFF 1.2. A document is valid no matter what its file is
called or which directory holds it; the header (§7) is what identifies it. The
guidance below is what projects SHOULD do, and it is restated in
[../style/README.md](../style/README.md).

### 11.1 Folder layout (recommended)

```
<target-language>/<clan>.cliff
```

Examples: `zh-CN/settings.cliff`, `en-US/act3.cliff`, `ja-JP/terms.cliff`.

This is the **recommended layout** for projects with more than one target
language. It follows the Unreal Engine convention of one directory per
language: a Japanese translation team checks out and delivers `ja-JP/`, the
Spanish team `es-ES/`, CI jobs scope their diffs to one directory, and a
language pack is simply that directory zipped. A large project with many
clans therefore reads as "one folder per language, one file per clan" instead
of hundreds of mixed files in one directory.

### 11.2 Flat layout (allowed for small projects)

```
<clan>.<target-language>.cliff
```

Examples: `settings.zh-CN.cliff`, `act3.en-US.cliff`, `terms.zh-Hant-TW.cliff`.

The flat layout is convenient for single-language repositories and small
tools; it remains fully valid. A single-language project is never forced to
create a language folder.

### 11.3 Consistency rules (checked as recommendations)

The header is authoritative: `namespace`, `clan`, `source-language`, and
`target-language` are required fields (§7). The layout is a delivery
convention that SHOULD agree with the header; it never supplies missing header
values, and a mismatch never makes a document invalid.

- `<clan>` in a file name SHOULD be spelled exactly as the `clan` header value,
  and `<target-language>` SHOULD be the BCP 47 tag of the target language in
  canonical casing (`en-US`, `zh-Hant-TW`); comparison is case-insensitive.
- A validator SHOULD check the layout against the header and report a
  **warning** when they disagree. A validator MAY offer an opt-in strict mode
  that reports the same finding as an error, for projects that keep the
  convention mandatory in their own CI. Which mode applies MUST be explicit,
  never accidental.

  1. **Folder candidate:** if the file's immediate parent directory name is a
     language tag whose primary subtag is 2–3 letters, optionally followed by
     `-` subtags of letters/digits (e.g. `en`, `ja-JP`, `zh-Hant-TW`), the
     directory SHOULD equal the header `target-language` (case-insensitive) and
     the file name (minus `.cliff`) SHOULD equal the header `clan`. Directory
     names that merely look word-like (`valid`, `quality`) are not language
     tags.
  2. **File-name candidate:** otherwise, a file name matching
     `<clan>.<target-language>.cliff` SHOULD equal the header values.
  3. If both candidates exist, both SHOULD agree with the header and with each
     other.
  4. A file whose name and parent directory do not match either shape is still
     valid when the four required header fields are present (e.g. a generated
     file such as `corpus.cliff`); the layout check simply does not apply.
  5. Any mismatch is reported as a **warning** in the default mode described
     above.
- Editors and plugins SHOULD create files in the folder layout when a project
  has more than one target language, and in the flat layout otherwise.

## 12. Fixed vocabularies

Fixed tag sets are **closed**. Values not listed below are validity errors.
Closed sets exist so an AI cannot silently invent a slightly different tag and
so tooling can type-check every field. Tag values are lowercase kebab-case
(`tag-name`, §5.5) — a differently-cased spelling of a listed value
(`Final`, `NOUN`) is a vocabulary error, not an alias.

### 12.1 Type tags (`type`)

`type` classifies the grammatical or functional kind of text. Definitions and
translation guidance: [references/content-types.md](../references/content-types.md).

Word-level:

```
noun, verb, adjective, adverb, pronoun, numeral, preposition, conjunction,
particle, interjection, proper-noun
```

Phrase-level:

```
noun-phrase, verb-phrase, adjective-phrase, adverb-phrase, fixed-phrase, idiom
```

Text/function-level:

```
sentence, description, narration, dialogue, monologue, prompt, label,
subtitle, accessibility-cue
```

- `fixed-phrase` covers compound names and fixed multi-word terms such as
  "The Block of Grass"; `proper-noun` covers named entities.
- `narration` is story/voice-over narration; `dialogue` is spoken exchange;
  `monologue` is a character's inner thought.
- `prompt` is UI guidance or tooltip text; `label` is a short UI label or
  menu item.
- `accessibility-cue` is a caption shown for accessibility, e.g. a
  sound-effect cue for deaf/hard-of-hearing viewers ("[door creaks]").
- `type` is required per entry, but may be inherited from the group to keep
  token cost low for homogeneous sections.

### 12.2 Emotion tags (`emotion`)

`emotion` accepts one or more of the 23 tags defined in
[references/emotion-tags.md](../references/emotion-tags.md):

```
neutral, objective, mechanical,
joyful, sad, angry, fearful, surprised, curious, disgusted,
anxious, calm, playful, serious, urgent, romantic, hopeful,
grateful, formal, informal, polite, rude, nostalgic
```

The value is always a list, one or more tags long: `emotion: [neutral]`,
`emotion: [surprised, playful]`. A bare tag (`emotion: neutral`) is a
validity error (§6.1).

Defaults (when `emotion` is omitted):

| Effective `type` | Default emotion |
| --- | --- |
| `dialogue`, `monologue`, `idiom` | `[neutral]` |
| every other type | `[objective]` |

- `objective` = matter-of-fact, informational (narration, labels, nouns).
- `mechanical` = deliberately emotionless machine/robot delivery; use it
  explicitly, it is never a default.
- Explicit `emotion` always overrides the default.

### 12.3 Status tags (`status`)

`status` is required on every entry and is identical to the XLIFF 2.x state
model:

```
initial, translated, reviewed, final
```

| Tag | Meaning |
| --- | --- |
| `initial` | Extraction state. A target may be present |
| `translated` | Target text exists; not yet human-reviewed |
| `reviewed` | Target text has passed review |
| `final` | Locked for release |

State machine and constraints: [references/status-tags.md](../references/status-tags.md).
`translated`, `reviewed`, and `final` require a `target` field; `target` may
be omitted only with `status: initial`.

## 13. Variants: standard and glossary

`variant` selects the file's specialized shape. The grammar is identical for
both variants; only semantics change.

### 13.1 `standard` (default)

A translation-unit file. It MUST have at least one entry.

### 13.2 `glossary`

A **terminology file**: canonical translations of dedicated terms, compound
nouns, fixed phrases, and idioms (e.g. "The Block of Grass").

A glossary is a normal CLIFF document. It differs from a `standard` file in one
way only: **every entry is a term, not a segment of running text**. The grammar,
the field vocabulary and the validation rules are identical.

#### 13.2.1 Shape

- Header: `variant: glossary`.
- Each entry holds one term: `source` = source term, `target` = canonical
  translation, `type` = its grammatical kind, `status` = workflow state.
- `type` SHOULD be one of the term-level tags: `noun`, `verb`, `adjective`,
  `adverb`, `pronoun`, `numeral`, `preposition`, `conjunction`, `particle`,
  `interjection`, `proper-noun`, `noun-phrase`, `verb-phrase`,
  `adjective-phrase`, `adverb-phrase`, `fixed-phrase`, `idiom`. A strict
  validator warns for other types.
- `target` SHOULD be present; a strict validator warns when it is missing.
- `context` SHOULD record **why** this rendering was chosen, because a term
  without its reason is re-litigated at every review.
- The `clan` of a glossary SHOULD be the clan it serves with the suffix
  `-terms` (`settings` → `settings-terms`), so the file name follows §11
  without a new convention: `settings-terms.zh-CN.cliff`, or
  `zh-CN/settings-terms.cliff` in the folder layout. A glossary shared by a
  whole project SHOULD use the clan `terms`.
- Term files are referenced from `standard` files via `dependency`, e.g.
  `dependency: ["../terms/terms.zh-CN.cliff"]`.

#### 13.2.2 Lifecycle: a glossary is produced, not only consumed

Most projects do not start with a glossary. Terminology decisions are made
**while translating** — the first time a product name, a character name, a
recurring interface word or a domain term has to be rendered — and they are
lost unless they are written down at that moment.

CLIFF therefore treats the glossary as a **deliverable of translation**, not
merely as an input to it:

1. A translator (human or machine) that makes a term decision while translating
   a `standard` file SHOULD record it in a `variant: glossary` file for that
   clan, creating the file when it does not exist.
2. A translation task MAY therefore be answered with **two documents**: the
   translated `standard` file and the glossary file. Producing a glossary is
   never a violation of a "return one file" instruction; producing an empty or
   invented glossary is a defect.
3. A term belongs in the glossary when it recurs, names something (product,
   feature, character, place, faction), is a fixed phrase or idiom, or was a
   judgement call another translator could reasonably decide differently. A
   sentence that occurs once does not belong in a glossary.
4. **A glossary is not always warranted, and MUST NOT be created reflexively.**
   The default is no glossary. It is warranted when the family's `standard` or
   `info` asks for terminology consistency or a naming policy, when the clan is
   large enough that a term recurs across entries, or when a naming judgement
   would otherwise be re-made differently by the next translator. A short file
   of a few dozen strings whose terms occur once needs none, and producing one
   there adds a file to maintain without adding a decision to remember.
5. The rendering recorded MUST be the rendering actually used in the translated
   file. A glossary that disagrees with its own translation is worse than none.
6. When merging into an existing glossary, an entry whose `status` is
   `reviewed` or `final` MUST NOT be overwritten. A conflicting proposal is
   reported to a human, not applied.
7. The `standard` file SHOULD gain a `dependency` entry pointing at the
   glossary, so every later translation of that clan receives the decisions
   automatically.

#### 13.2.3 Why this belongs in the format

Terminology consistency is the failure mode of every large localization
project, and the usual remedies live outside the file: a spreadsheet, a
translation-memory server, a reviewer's memory. Because a CLIFF glossary is an
ordinary CLIFF document, it is validated by the same validator, diffed by the
same tools, reviewed in the same pull request, and attached by one
`dependency` line. That is what makes "the glossary is part of the working
file set" true in practice rather than in principle.

```cliff
CLIFF 1.2
namespace: studio
clan: terms
source-language: zh-CN
target-language: en-US
variant: glossary
title: "Studio terminology"
standard: "Canonical translations; dialect-specific files may override."

[items]
type: noun-phrase

<BlockOfGrass>
source: "草方块"
target: "The Block of Grass"
type: fixed-phrase
status: final
context: "Minecraft-style building block; the article must be preserved."
```

## 14. Message formats

Only `source` and `target` carry a message format. Other values remain subject to their field-specific rules. Outer string literals MUST be decoded once per fragment, then concatenated in order without inserting characters. Once the complete inherited environment and entry declarations are known, each present, complete value MUST be validated independently under the shared effective format.

A processor MUST NOT infer a dialect from text, impose a general brace-balance requirement, switch dialect on failure, or reinterpret a failed message as plain text.

- `plain` admits every decoded value allowed by the outer string grammar. A processor MUST preserve its scalar sequence without interpolation, additional escape processing or message evaluation.
- `mf1` uses the structural rules of [ICU 78.1 MessagePattern](https://github.com/unicode-org/icu/blob/release-78.1/icu4j/main/core/src/main/java/com/ibm/icu/text/MessagePattern.java) with DOUBLE_OPTIONAL apostrophes. Untyped and complex arguments defined by that grammar are permitted. The permitted simple types are number, date, time, spellout, ordinal and duration under ICU's type comparison rules. Required branches and structural delimiters MUST be checked. Locale-specific style compilation MUST succeed before delivery.
- `mf2` uses [UTS #35 revision 79, Part 9](https://www.unicode.org/reports/tr35/tr35-79/tr35-messageFormat.html). Both well-formedness and data model validity are REQUIRED. A processor MUST report static violations even when a backend defers those checks. Standard comparison rules apply to comparison operands without changing stored values.

A validator MUST reject an invalid declared pattern. Sharing a format does not require identical syntax trees, plural categories, occurrences or variant sets. A delivery verifier MUST check required arguments, value domains, selection behavior, functions and output requirements against the applicable calling contract. It MUST report any unverified mapping or missing capability. Neither formatter fallback text nor a missing translation constitutes a verified target.

MF1 static checking MUST traverse all SIMPLE arguments, including nested ones. Style and skeleton subformatter compilation is a delivery check, using the applicable source or target locale. A successful structure parse alone does not validate the type vocabulary. For MF2, repeated attributes use the final occurrence and MAY generate a warning. Duplicate function option names are model errors. Comparisons use the normalization rules of the cited revision. Backend limitations MUST NOT change the language. An unsupported check with no independent determination yields incomplete. Missing required functions in a known deployment fail delivery. Missing deployment information yields incomplete.

## 15. Display width (`max-width`)

`max-width` is the maximum number of **display cells** of the rendered target
text, not a character count.

| Character class (UAX #11) | Cells |
| --- | --- |
| East Asian Wide (`W`) or Fullwidth (`F`) | 2 |
| East Asian Narrow (`Na`), Neutral (`N`), Halfwidth (`H`) | 1 |
| East Asian Ambiguous (`A`) | 1 |
| Combining marks (Mn, Mc, Me), variation selectors, zero-width characters | 0 |
| Emoji with default emoji presentation | 2 |
| An emoji ZWJ sequence, counted once as a whole | 2 |

Width is counted over **rendered glyphs**, not over code points. A character
that carries default emoji presentation, or a text-presentation symbol
followed by variation selector 16 (U+FE0F), occupies 2 cells. An emoji ZWJ
sequence renders as a single glyph and therefore counts **2 cells in total**,
not 2 cells per member: `"👩‍💻"` (U+1F469 U+200D U+1F4BB) is 2 cells, because
the ZWJ and the joined members contribute nothing beyond the one glyph they
form.

Examples: `"分辨率"` = 6 cells, `"OK"` = 2 cells, `"OK 分辨率"` = 9 cells,
`"👩‍💻"` = 2 cells, `"e\u0301"` = 1 cell.

A reader MUST NOT execute user-supplied functions while reading a document. Renderers MUST use an authorized function registry and keep the selected text, format and locale together during fallback. Cached compiled messages MUST distinguish formats and relevant runtime configuration.

Where `max-width` applies, use the rendered target and §15 cell rules. An absent target is not applicable. An empty rendered target has width zero. Measure the widest line, treating CRLF as one line break and other CR or LF characters as individual breaks. Tab stops require a documented policy. Directional control characters occupy no display cells. For dynamic targets, evaluate representative inputs for every reachable variant path. Report uncovered paths as incomplete. A passing sample MUST NOT be described as proof of an unrestricted upper bound.

Implementations MUST enforce documented, configurable limits for input, message nesting, model size, variant work and rendered output. Input limit violations MUST be rejected. A verification budget exhausted before completion MUST NOT yield success.

Delivery is independent of document validity. Report a failure before any incomplete result for the same scope. With no target or no applicable width declaration report width as not applicable. Document the Unicode and emoji data versions, line and tab policies, output medium, locale and inputs. Resolve sequences before individual cell widths. For the default cell profile, a recognized emoji flag, modifier sequence, keycap or emoji ZWJ sequence occupies two cells total. Text versus emoji variation sequences use text versus emoji width. Unmeasurable visible markup, missing tab policy when needed, or unknown reachability yields incomplete unless there is a known failure. Record actual branch paths and evidence of unreachability. Only exhaustive finite coverage or a sound bound supports a universal claim. Bound raw input bytes, merged decoded values, expanded contexts, occurrences and diagnostics. Diagnostic exhaustion MUST be explicit and MUST NOT be reported as a complete inventory.

## 16. Dependencies

`dependency` is a single-line list of quoted **relative paths**, resolved
against the directory containing the file:

- prerequisite CLIFF families — commonly `variant: glossary` term files;
- non-CLIFF reference material (markdown scripts, style guides, design docs).

```cliff
dependency: ["../terms/terms.zh-CN.cliff", "docs/act3-script.md"]
```
<!-- fragment: Header only. -->

Paths use `/` separators. `..` is permitted. Consumers MUST treat paths as
untrusted and resolve them inside the project sandbox (see §19). A translator
or LLM given a file SHOULD also be given the referenced files.

## 17. Serialization (canonical form)

Write `CLIFF 1.2` for newly created 1.2 documents. For the five inheritable keys, preserve explicit declarations in their original scopes, even when equal to an inherited or default value. An absent declaration MUST remain absent. A canonical serializer MUST NOT infer, hoist or materialize declarations.

Preserve authored section and entry order, including empty groups. Never materialize implicit path nodes. The canonical header order is namespace, clan, source-language, target-language, version, variant, format, title, info, standard, dependency. The group order is format, context, type, emotion, max-width. The entry order is format, source, target, type, emotion, status, context, max-width, reference, reviewer. Emit only present fields subject to existing conditional omission rules, then extensions.

Write ordinary assignments as `key: value`, replacements as `key:: value` and clears as `key::` without trailing whitespace. A writer MUST NOT simplify a replacement to an assignment or convert an empty string to a clear. Write present scalar strings in one double-quoted outer literal with minimum necessary escaping. Preserve the complete decoded sequence. Writers MUST NOT regenerate stored patterns from syntax trees, normalize existing messages or replace them with rendered output.

Write UTF-8 without BOM, LF only, exactly one terminal LF, no indentation or trailing whitespace, and exactly one blank line before every section and entry. Omit comments and the standard variant, even if explicit. Preserve other field presence and author order of groups, entries and list items. Append extensions in ascending ASCII key order. Separate list items by a comma and one SP with no other padding or trailing comma. Write an empty list as []. Use double quotes for string items and escape only double quote, backslash, LF, CR and HT. Write width in shortest decimal form. Preserve opaque bare tokens. Re-reading MUST recover the same document modulo the stated omissions and spelling normalization. Canonical bytes MUST be idempotent. Refuse output that would exceed the configured limits.

A move, split or merge advertised as preserving current interpretation MUST retain all five effective fields, accounting for identifier changes and reporting any change to future inheritance. Such operations are separate from canonical serialization. Translation tools SHOULD compare protected declarations, operations, paths and effective values with the input baseline.

A version change requires an explicit operation. A converter MUST NOT claim a lossless upgrade when distinct legacy interpretations cannot be represented by one shared format. It MUST report the affected entries and keep the original document intact. Converters MUST compare inherited metadata as well as messages under the destination rules. Legacy documents never acquire path inheritance or double-colon semantics on ordinary save. Support for every possible upgrade or downgrade is not required.

## 18. Interoperability

CLIFF is a working format; converters to/from other formats are expected but
need not be lossless in the other direction.

| CLIFF 1.2 | XLIFF 2.1/2.2 | gettext PO | Fluent |
| --- | --- | --- | --- |
| file | `<xliff>` with one `<file>` | one `.po` file | one `.ftl` resource |
| `namespace`/`clan` | project metadata + `<file original>` | header metadata | resource naming |
| section path | nested `<group id>` | `msgctxt` convention | grouping by file |
| entry | `<unit id>` | `msgid` block | message / term |
| `source` / `target` | `<source>` / `<target>` | `msgid` / `msgstr` | value |
| `type` | `<metaGroup category>` or ITS metadata | extracted-comment convention | attribute |
| `emotion` | annotations metadata | `#.` comment (lossy) | attribute |
| `status` | `state` attribute | fuzzy flag subset | not applicable |
| `context` | `<metadata>` + ITS | `#.` (lossy) | comment/attribute |
| glossary | XLIFF 2.2 glossary module (`variant: glossary`) | external glossary | term with attributes |
| ICU in strings | inline payload | inline | Fluent select/placeholders |

Converters from PO MUST materialize PO metadata comments into explicit CLIFF
fields (`reference`, `context`). Converters from XLIFF SHOULD preserve
`<group>` nesting as dotted section paths and SHOULD map XLIFF 2.2 glossary
modules to `variant: glossary` files. Converters SHOULD preserve an identifier
that is already a valid CLIFF name (§5.5) verbatim, and MUST report every
identifier they had to rewrite to fit the target format.

## 19. Security considerations

- CLIFF documents may contain arbitrary strings; consumers MUST treat them as
  untrusted data and MUST NOT evaluate them (except an explicitly requested
  ICU formatter).
- Strings may contain literal `<` and `>`; UI layers must escape HTML as
  usual.
- `dependency` and `reference` paths are attacker-controlled. Resolve them
  inside an explicit project root and reject escapes outside it.
- Implementations MUST enforce resource limits so a hostile or corrupt
  document cannot exhaust memory or time. The limits MUST apply in both strict
  and tolerant modes, MUST be documented by the implementation, and MUST be
  configurable. At minimum an implementation MUST bound:
  - the file size,
  - the length of a single line,
  - the length of a single decoded string,
  - the number of path segments in a group path,
  - the number of items in a list,
  - the number of entries in a document.
  A document that exceeds a limit MUST be rejected with a diagnostic that
  carries the line number and names the limit and the observed value, never
  truncated silently.

## 20. Extension fields

Unknown keys are permitted only as `x-` prefixed names, at header, group, and
entry level. Extensions:

- MUST be preserved even when their meaning is unknown;
- MUST never be inherited;
- MUST NOT change the meaning of standard fields;
- are warned about by strict validators.

A future minor revision may promote a widely used `x-` field into the core
only if it is generic and has a fixed vocabulary.

## 21. Versioning

The version line identifies the format. The optional `version` header identifies the project. See §4 for version dispatch and §17 for explicit conversion.

## Appendix A. Normative references

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) — Key words for use in RFCs
- [BCP 47 / RFC 5646](https://www.rfc-editor.org/rfc/bcp/bcp47.txt) — Tags for Identifying Languages
- [XLIFF 2.1](https://docs.oasis-open.org/xliff/v2.1/os/xliff-core-v2.1-os.html) — XML Localisation Interchange File Format
- [XLIFF 2.2 Part 2: Extended](https://docs.oasis-open.org/xliff/xliff-core/v2.2/cs01/xliff-extended-v2.2-cs01-part2.html) — glossary and annotations modules
- [Unicode TR35 Part 9 — MessageFormat](https://www.unicode.org/reports/tr35/tr35-messageFormat.html)
- [Unicode UAX #11 — East Asian Width](https://www.unicode.org/reports/tr11/)
- [Unicode CLDR](https://cldr.unicode.org/)
- [GNU gettext PO Files](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html)
- [Fluent 1.0](https://projectfluent.org/) — localization system for natural-sounding translations
- [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234) — ABNF
- [RFC 7405](https://www.rfc-editor.org/rfc/rfc7405) — Case-sensitive strings in ABNF

## Appendix B. Data model (informative)

A document contains a header and ordered group and entry occurrences. Store local declarations with their operators separately from derived values (§9).

## Appendix C. Tolerant parsing (normative)

Cliff 1.2 defines a **tolerant parsing mode** for one specific consumer: an
automated translation pipeline that must not lose a translation because a model
punctuated a line differently. This appendix is normative for any tool that
advertises tolerant parsing, so that two independent tolerant parsers agree.

### C.1 Relationship to strict parsing

- Tolerant parsing is a **superset of the strict grammar**: every document that
  parses strictly also parses tolerantly, and produces the same data model.
- Strict parsing is unchanged by this appendix. A tool MUST be able to run in
  strict mode, and strict mode MUST reject everything the strict grammar
  rejects.
- Tolerant parsing is **not** a new surface syntax: it does not change the
  ABNF, does not introduce a construct that a strict parser must learn, and
  introduces no multi-line structure. Its output is always a document that is
  valid under the strict grammar.
- Tolerant parsing is **opt-in**. A parser MUST NOT apply it by default, and
  the mode in effect MUST be observable by the caller.

### C.2 Permitted relaxations

A tolerant parser MAY apply the optional repairs from [1.1 Appendix C](cliff-1.1.0.md#c2-permitted-relaxations) subject to the following restrictions.

A tolerant parser MUST NOT change an operator, combine duplicate inherited keys, repair a double-colon field or accept an automatic path repair that changes ancestor binding. It MUST NOT repair a format declaration, including its key, tag, spelling, shape, or repetition. It MUST NOT concatenate repeated source or target fields. Legal adjacent literals remain ordinary syntax. Any otherwise permitted quoted-key repair of a unique source or target MUST leave the message unchanged.

All five inheritable keys are protected for every operator, including ordinary assignment. No automatic repair to their key, syntax, value, repetition or scope is allowed. No invalid list continuation may be repaired as a section. For any permitted path normalization compare ordered ancestor declaration identities for every group before and after repair using original segment boundaries and exact spelling first. Reject ambiguous boundaries, new collisions or changed ancestry. A valid strict input MUST have the same model in tolerant mode. The only additional version spellings permitted by the 1.2 repair rule are cliff 1.2 and CLIFF 1.2.0, with the same surrounding whitespace and terminator rules. Report any such repair. Unsupported versions remain errors.

Replace the generic brace rejection with rejection of invalid declarations and invalid declared messages. An unmatched brace in ordinary text does not trigger a repair. A tolerant parser MUST NOT insert, remove or rewrite message characters to achieve validity. Every repair MUST be reported. A result advertised as repaired and valid MUST pass strict validation.

### C.3 Identifier normalization

Implementations MAY decline normalization. Where permitted by §C.2, use this procedure.

1. Apply Unicode NFKC normalization.
2. Strip leading and trailing whitespace.
3. Replace every run of whitespace with a single `-`.
4. Replace every character that is neither whitespace nor `name-char` (§5.5)
   with `-`.
5. Collapse a run of `-` into a single `-`.
6. Strip leading and trailing `-`.
7. If the result is empty, use the scope's fallback name (`entry`, `group`,
   `ns`, `clan`).

The procedure MUST be applied to a **violating** identifier only. An identifier
that is already a valid name MUST be preserved byte-for-byte even when it does
not match the recommended style: `bad_id`, `BadID`, and `200` are left alone,
because style is a recommendation (§10.1), not a repair. Two runs of the same
tolerant parser on the same input MUST produce the same identifiers.

### C.4 Collision handling

Apply §10.2 after all permitted repairs. Never rename conflicting markers.

### C.5 Repairs that are forbidden

Tolerant parsing exists to preserve information, not to guess it. A tolerant
parser MUST reject, with a located and categorized error, at least:

- a missing `source`, `status`, or effective `type`;
- a `status` that contradicts the presence or absence of `target` (§12.3);
- an invalid declaration or message (§14);
- a tag outside its closed vocabulary (§12), including a near-miss spelling;
- an unknown non-`x-` key;
- a line that is neither a field, a section, an entry marker, a continuation,
  a comment, nor blank (a malformed field line MUST NOT be silently discarded
  as if it were a comment);
- a document that exceeds a resource limit (§19);
- a version line whose version the implementation does not implement.

### C.6 Output guarantee and observability

- A document produced by tolerant parsing, when serialized canonically (§17),
  MUST be accepted by the strict grammar with zero errors. Fixing the input is
  the point; if the repair cannot achieve that, it must not be applied.
- Every repair and every rejection MUST be reported with a line number, a
  category, a human-readable message, and — for repairs — the original and the
  resulting value. Reporting is not optional: an unreported repair is
  indistinguishable from data loss, which is the failure this mode exists to
  prevent.
- A tool MUST NOT use tolerant parsing where strict consistency is required
  (for example, a source-of-truth check in CI); it MUST be able to select
  strict mode.
