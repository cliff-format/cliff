<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logos/cliff-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="logos/cliff-wordmark-light.svg">
    <img alt="CLIFF: The Contextual Localization Integrated File Format"
         src="logos/cliff-wordmark-light.svg"
         width="50%">
  </picture>

  <p align="center">The Contextual Localization Integrated File Format.</p>

  <p align="center">
    <a href="spec/cliff-1.2.0.md">Specification</a> •
    <a href="style/">Style guide</a> •
    <a href="docs/">Documentation</a> •
    <a href="CONTRIBUTING.md">Contributing</a>
  </p>
</div>


## Overview

CLIFF is a line-oriented localization format. A working file keeps source text,
translations, review status and inherited context together. In CLIFF 1.2,
ordinary text can contain literal braces. Declare `format: mf1` or `format: mf2`
when a message uses MessageFormat. The same declaration applies to the source
and the translation.

## Example

Here is a minimal CLIFF file:

```cliff
CLIFF 1.2
namespace: demo
clan: settings
source-language: en-US
target-language: zh-CN

[Video]
type: label

<Resolution>
source: "Resolution"
target: "分辨率"
type: noun
status: final
```

The four header fields `namespace`, `clan`, `source-language`, and `target-language` are required. Each entry has a stable ID, `source`, `type`, and `status`; group metadata is inherited by entries. Identifiers may use uppercase, digits, `_`, and `-`, are case-sensitive, and are never rewritten by a parser. See the [specification](spec/cliff-1.2.0.md) for the complete syntax.

## Why CLIFF?

- **Keep translation decisions with the text.** Record instructions at the file
  level. Groups and entries can inherit, replace or clear context, type,
  emotion, maximum width and message format.
- **Track identity across edits.** The namespace, clan, group path and local
  name identify each entry. Two groups can reuse a local name.
- **Check changes before delivery.** Validate field values and message syntax,
  then compare the resulting IDs and effective fields with the original.
  A valid file can still contain a wrong translation.

See the [format comparison](docs/comparison.md) and [editing guidance](docs/ai-safety.md).

## Measured evidence

### UI translation quality and value

**CLIFF entry context ranked first for quality and value** among three
layouts tested on six ambiguous English UI labels. The same model translated
each label into Simplified Chinese, Japanese and German. Every layout
supplied the same scene, including PO through its extracted comments.

| Context placement | Pass rate | Estimated credits per 1,000 translations |
| --- | ---: | ---: |
| CLIFF entry | **90.74%** | **15.92** |
| CLIFF group | 87.04% | 16.74 |
| PO with comments | 85.19–87.04% | 17.21 |

Each layout had 108 matched trials. Two unresolved PO trials account for
the range. The value ranking depends on how reviewers treat retained
English terms. The cost difference nearly disappears without input caching.
See the [study design, results and limitations](docs/comparison.md#ui-translation-quality-and-value).

### File size, preservation and editing

The [CLIFF 1.2 offline benchmark](https://github.com/cliff-format/cliff-test/blob/main/benchmark/offline-v1.2/report.md)
compares ten exporters on the same English and Chinese content.

- **With native context**, CLIFF used **47,375 tokens** across 16 files and
  392 entries, the lowest total in this comparison. PO used 61,484.
  CLIFF retained all 2,464 shared facts and all 20 MF1 declarations.
  The SDK's JSON and YAML representations also retained both.
- **With context removed**, plain JSON was smaller. It used 20,423 tokens
  against 24,198 for CLIFF. Counts use `o200k_base` and exclude instructions.
- **On [ten external datasets](https://github.com/cliff-format/cliff-test/blob/main/benchmark/external-v1.2/report.md)**,
  all ten formats passed every applicable check across 4,560 packets.
  CLIFF 1.2 preserved the literal braces in the two packets rejected by 1.1.
- **Across SDKs**, Python, JavaScript and .NET agreed on resolved fields and
  canonical output before and after the tested edit on 7,313 inputs per SDK,
  counting source and reference versions separately.

The offline checks use deterministic edits. Neither study measures how often
a model returns a complete, valid localization file.

## Contributing

CLIFF follows a specification-first workflow. Contributions are welcome in the normative specification, ABNF grammar, reference validator, conformance fixtures, and documentation.

- Open an issue or pull request with the proposed change.
- Add conformance fixtures before changing the validator or grammar.
- Keep the ABNF grammar and specification in sync.
- Use the `x-` prefix for provisional extension fields until they become standard.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

CLIFF is released under the MIT License, in the same spirit as TOML, YAML, and XLIFF. The format may be freely implemented. See [LICENSE](LICENSE) for the full license text.

The CLIFF logo is Copyright © 2026 CLIFF contributors and is also licensed under the MIT License. See [logos/README.md](logos/README.md).

## Wiki / Documentation

This README is only a starting point. The normative details and extended design material live in the repository:

- [Specification](spec/cliff-1.2.0.md) — the complete normative definition of CLIFF 1.2.
- [CLIFF 1.1](https://github.com/cliff-format/cliff/tree/v1.1) and [CLIFF 1.0](https://github.com/cliff-format/cliff/tree/v1.0) have dedicated release branches. Their grammars remain available for backward compatibility.
- [ABNF grammar](spec/abnf/cliff-1.2.abnf) — the machine-readable normative grammar.
- [Style guide](style/README.md) — recommended identifier and file naming (informative, not enforced).
- [Design rationale](docs/design-rationale.md) — why the syntax is designed this way.
- [AI safety](docs/ai-safety.md) — how to check model edits before merging.
- [Prompt assembly](docs/prompt-assembly.md) — recommended prompting pattern for translation models.
- [Comparison](docs/comparison.md) — detailed comparison with other localization formats.
- [Implementations](docs/implementations.md) — implementation registry and conformance levels.
- [Standards library](references/standards-library.md) — external standards that CLIFF reuses.
