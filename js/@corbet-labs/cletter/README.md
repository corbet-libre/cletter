# cletter

**Locale-correct correspondence, from salutation to closing.**

[![crates.io](https://img.shields.io/crates/v/cletter.svg)](https://crates.io/crates/cletter) [![npm](https://img.shields.io/npm/v/@corbet-labs/cletter.svg)](https://www.npmjs.com/package/@corbet-labs/cletter) [![PyPI](https://img.shields.io/pypi/v/cletter.svg)](https://pypi.org/project/cletter/) [![Rust API](https://docs.rs/cletter/badge.svg)](https://docs.rs/cletter)

Compose a formal letter from deterministic rules: resolve a document locale, address a recipient, write an application subject, format the date, choose a closing, and prepare a handwritten signature image. Rust, JavaScript, and Python share the same conformance vectors.

```js
import { salutation } from '@corbet-labs/cletter';

salutation('de-ch', 'Frau Dr. Müller');
// Sehr geehrte Frau Dr. Müller
```

## Install

| Environment | Command |
| --- | --- |
| Rust / Cargo | `cargo add cletter` |
| Python / pip | `python -m pip install cletter==0.6.0` |
| Python / uv | `uv add cletter==0.6.0` |
| Node.js / npm | `npm install @corbet-labs/cletter` |
| pnpm | `pnpm add @corbet-labs/cletter` |
| Yarn | `yarn add @corbet-labs/cletter` |
| Bun | `bun add @corbet-labs/cletter` |
| Deno | `deno add npm:@corbet-labs/cletter` |

The 0.6.0 JavaScript distribution includes compiled ESM, CommonJS,
TypeScript declarations, and a standalone browser module. Node.js 20+ is
supported; no TypeScript loader is required.

```js
// CommonJS
const { salutation } = require('@corbet-labs/cletter');
```

```html
<script type="module">
  import { salutation } from 'https://cdn.jsdelivr.net/npm/@corbet-labs/cletter@0.6.0/dist/browser.js';
  console.log(salutation('de-ch', 'Frau Dr. Müller'));
</script>
```

```typst
#import "@preview/cletter:0.6.0": salutation, closing

#salutation("de-ch", "Frau Dr. Müller")
// Sehr geehrte Frau Dr. Müller
#closing("de-ch")
// Freundliche Grüsse
```

Python 3.10+ users can install [cletter 0.6.0 from PyPI](https://pypi.org/project/cletter/0.6.0/),
including its component dependencies. This release line is
[LGPL-3.0-only WITH LGPL-3.0-linking-exception](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/LICENSES/LGPL-3.0-linking-exception.txt);
the retained 0.2.1 line stays Apache-2.0.
See the [installation guide](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/docs/installation.md)
for CLI commands and other distribution options.
JSR publication and Typst availability are listed there explicitly.

## Rust

```rust
use cletter::{closing, long_date, resolve_locale, salutation};

let locale = resolve_locale(Some("de"), Some("Zürich, Zug"));
assert_eq!(salutation(&locale, "Frau Dr. Müller"), "Sehr geehrte Frau Dr. Müller");
assert_eq!(closing(&locale, None), "Freundliche Grüsse");
assert_eq!(long_date(&locale, 2026, 9, 7).as_deref(), Some("7. September 2026"));
```

### Typst in Rust hosts

The crate also ships the Typst package. Applications that embed the Typst
compiler register it from `cletter::typst` instead of downloading or vendoring
a copy. `packages()` returns cletter together with the cnice, cdate and cink
packages its sources import, taken from those crates, so one call registers
the whole family and Rust and Typst always come from the same releases.

```rust
use cletter::typst::{packages, spec};

let packages = packages();
assert_eq!(packages[0].spec, spec());
assert_eq!(packages.len(), 4);
for package in &packages {
    for (path, bytes) in &package.files {
        // Serve `bytes` for `path` inside `package.spec` in your Typst world.
        let _ = (path, bytes.len());
    }
}
```

Cargo may resolve a newer compatible cnice, cdate or cink than the minimum
this crate requires. `packages()` therefore pins the family import versions
in cletter's sources to the crates actually linked; `FILES` keeps the sources
exactly as published. Documents import the package as usual, for example
`#import "@preview/cletter:0.6.0": salutation, closing`.

## Python

```python
from cletter import salutation

assert salutation("de-ch", "Frau Dr. Müller") == 'Sehr geehrte Frau Dr. Müller'
```

## API

The API below follows current main.

| JavaScript / Python or Rust | Purpose |
| --- | --- |
| `normalizeLocaleId` / `normalize_locale_id` | Normalize explicit ID spelling; preserve all subtags without inference or fallback |
| `resolveLocale` / `resolve_locale` | Language and location → document locale |
| `resolveDocumentLocale` / `resolve_document_locale` | Language, location, explicit region and default locale → wording locale + formatting region (English wording with Swiss formatting: `locale` `en`, `date_locale` `en-ch`) |
| `salutation`, `opening` | Recipient address or formal opening |
| `subject` | Application subject with optional prefix override |
| `closing` | Locale-specific valediction |
| `longDate` / `long_date` and other date helpers | Gregorian datelines |
| `applyOrtho` / `apply_ortho` | Explicit `ß` → `ss`, `ẞ` → `SS` for caller-selected `de-ch`/`de-li` prose |
| `orthographyIssues` / `orthography_issues` | Non-mutating matched source/replacement pairs |
| `orthographyReplacements` / `orthography_replacements` | Applicable spelling pairs from the shared table |
| `normalize`, `signatureSize` / `signature_size` | Signature-image preparation |
| `warnings` | Advisories for incomplete recipient details |

Openings have 42 locale entries and closings 41. Date formatting comes from cdate and covers `de`, `de-at`, `de-ch`, `de-li`, `en`, `en-gb`, `en-us`, `fr`, `fr-ch`, `it`, `it-ch` and `rm`; other locales fall back through the base language to English. Locale IDs are lowercase in tables and outputs; lookups accept mixed case and explicit overrides win. Subject defaults are for job applications; supply a prefix override for other correspondence. The library produces letter components; your application owns the body, layout, and PDF rendering. Spelling transformations require caller-selected prose: preserve exact names, quotations, URLs and source material; use diagnostics when those boundaries are unavailable.

The [Typst facade](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/typst/README.md) consumes the same greeting, closing and date helpers as the other ports.

Use `normalize_locale_id` (`normalizeLocaleId` in JavaScript) when the caller
has selected an explicit locale: `" EN_CH "` becomes `"en-ch"` even though that
region has no correspondence-table entry. It trims only ASCII space, tab, LF,
CR, VT and FF, converts underscores to hyphens and lowercases ASCII letters.
Other characters, including U+FEFF and U+0085, remain for caller validation.
It does not validate syntax, discard subtags, choose a region or default an empty
value. Applications validate
their storage shape and declared locales. `normalize_language` and
`resolve_locale` retain their supported-language and location fallback behavior.

## Correspondence family

| Library | Responsibility |
| --- | --- |
| [cletter](https://git.corbet.ch/corbet-libre/cletter) | Compose the correspondence helpers |
| [cnice](https://git.corbet.ch/corbet-libre/cnice) | Formulaic salutations and valedictions for every covered locale (`cnice.greet` + `cnice.farewell`) |
| [cgreet](https://git.corbet.ch/corbet-libre/cgreet) | German salutations and titles. Superseded by cnice; new development continues as `cnice.greet` |
| [cfarewell](https://git.corbet.ch/corbet-libre/cfarewell) | Locale-specific closings. Superseded by cnice; new development continues as `cnice.farewell` |
| [cdate](https://git.corbet.ch/corbet-libre/cdate) | Calendar-date formatting |
| [cink](https://git.corbet.ch/corbet-libre/cink) | Handwritten signature images |
| [cgrade](https://git.corbet.ch/corbet-libre/cgrade) | School grades and the Bavarian formula |
| [cnumber](https://git.corbet.ch/corbet-libre/cnumber) | Number and money formatting |
| [cbcp](https://git.corbet.ch/corbet-libre/cbcp) | BCP 47 locale IDs and vendor code mapping |


## Development

Behavior is defined by [the locale tables](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/tables)
and [shared conformance vectors](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/tests/vectors).
Rust, JavaScript, and Python run the same vectors. Selected CI checks exercise
installed JavaScript tarballs, Python wheels and command-line entrypoints, and
Typst packages. Release validation records the actual runtime and platform;
Linux results do not establish native Windows or macOS coverage.
All family Rust crates forbid unsafe code in their own source.

See [the release guide](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/docs/releasing.md)
for generation, verification, and publication commands.

## License

Copyright 2026 Julian Y. Richard Corbet. The release line from 0.5.1 on is licensed
under [LGPL-3.0-only](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/LICENSES/LGPL-3.0-only.txt)
[WITH LGPL-3.0-linking-exception](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/LICENSES/LGPL-3.0-linking-exception.txt),
with the incorporated [GPL version 3](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/LICENSES/GPL-3.0-only.txt).
Combined works may link statically or dynamically without relinking duties;
library modifications stay LGPL. Applications can use a different license
subject to the LGPL's conditions.
Previously released and already prepared distributions retain their original
grants. The installation examples above refer to those available releases;
0.6.0 is published to registries.

The Typst package no longer bundles copies of cnice, cdate or cink; it
imports their own packages, which carry their own notices. Earlier releases
that bundled Apache-2.0 or MIT OR Apache-2.0 snapshots keep those grants.

See the [licensing notes](https://git.corbet.ch/corbet-libre/cletter/src/branch/main/LICENSE.md) for distribution conditions and retained notices.
Contributions are subject to the [Contributor License Agreement](CLA.md).
