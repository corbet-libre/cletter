# Focused validation and release

`.ci/ccid.toml` describes this repository's CI. Every push to `main` and every
pull request runs the `verify` job on the primary forge (`ci / verify`): the
cached `verify` selection, then the live-registry consumer checks fresh. The same
repository commands work on a suitably provisioned build host. Mirror forges
(GitHub, GitLab, Bitbucket) run no CI. Rust selects current `stable`; no older
minimum version is checked or promised.

Checks requiring operator-supplied artifact manifests (`rust-dependencies` and,
where defined, `typst-preview`) are run by hand. Private inputs and publishing
credentials never enter the verify job. Public registry consumer checks skip a
version that is not on the registry yet (a release in waiting) and fail on any
other answer.

## Releasing

A release is deliberate, never per commit: push the tag `vX.Y.Z` on a green commit
of `main`. `.forgejo/workflows/release.yml` (maintained by hand, not rendered from
`.ci/ccid.toml`) hands that commit to the release publication unit of the build
host; a manual run of it on `main` is a dry run. The unit holds the registry
credentials, checks the commit, builds each package once from the lockfiles and
uploads to crates.io, npm and PyPI. See [releasing](../docs/releasing.md). JSR is
rehearsed but not uploaded by this route yet.

The files in `.github/workflows` and `.ci/publish.py` belong to a retired hosted
release route. No mirror forge runs them; `release-config` only keeps them
consistent until they are removed.

Select checks from changed inputs and missing evidence. A changed README does not
require another Rust build. Table/API changes need affected language vectors;
package metadata, exports and dependency changes need installed-package checks.
Use a broader selection when the impact is unknown. Existing results are reusable
only for matching source, dependency closure, tools, configuration and environment.

| Selector | Coverage |
| --- | --- |
| `metadata` | Version alignment and byte-for-byte generated assets |
| `release-config` | Release helper scripts and the retired hosted release files kept in `.github/`: consistent identities, Python/shell syntax; required provisioned Actionlint |
| `fmt` | Rust formatting only |
| `rust` | Locked Rust tests including doctests, formatting, Clippy with denied warnings |
| `javascript` | Strict TypeScript and shared source vectors |
| `rust-package` | Build and verify the registry-resolved Cargo package |
| `js-package` | Pack once; installed npm/Node/Bun imports and declarations, browser module, JSR dry-run |
| `js-pnpm`, `js-yarn`, `js-bun` | Selected additional manager consuming the same verified npm tarball |
| `python-package` | Wheel/sdist, installed-wheel vectors, metadata and JSON CLI consumers |
| `typst-package` | Deterministic archive and actual installed Typst import |
| `typst-conformance` | All shared vectors against the Typst source, using an existing compiler or cached Python Typst module offline |
| `rust-dependencies` | Pre-publication source tests using checksum-verified sibling crates in private scratch |
| `resolve-dependencies` | Resolve published sibling Cargo/npm versions in scratch and export both lockfiles for review |
| `published-npm`, `published-jsr`, `published-python` | Consumers of the exact version on the selected live registry |

For example, run selected checks with ccid on a provisioned host:

```sh
ccid check --repo . --check metadata,rust
```

To exercise every source and distribution check before a release, select them
all and supply an `ARTIFACT_ROOT`:

```sh
ARTIFACT_ROOT=/absolute/persistent/release-artifacts \
  ccid check --repo . \
  --check metadata,rust,javascript,rust-package,js-package,python-package,typst-package
```

`ARTIFACT_ROOT` is a worker path supplied by the operator. Each package selector
exports immutable files under `<root>/<package>/<commit>/`, plus its own JSON
receipt, `SOURCE_COMMIT`, and an aggregate `SHA256SUMS`. Additional manager checks
require `js-package` evidence for that exact commit. They never rebuild the tarball.
Use them when manager/export/packaging behavior changed; do not repeat all managers
for every source edit. Publication uploads the verified files separately using
registry credentials outside these verification jobs.

For unpublished sibling dependencies, supply `DEPENDENCY_MANIFEST` and
`DEPENDENCY_MANIFEST_SHA256`. The manifest is an exact JSON document:

```json
{
  "schema": 1,
  "artifacts": [
    {
      "kind": "wheel",
      "name": "cgreet",
      "path": "/absolute/path/to/verified/cgreet.whl",
      "sha256": "the actual 64-character lowercase SHA-256"
    }
  ]
}
```

Kinds are `wheel`, `crate`, or `npm`; each consuming check selects its own kind.
Python installs the specified sibling wheels alongside its own wheel. The
`rust-dependencies` selector copies source and verified sibling crates to owned
scratch, uses temporary Cargo patches and a scratch-only lock, and runs the tests.
This is integration evidence, not registry package verification. `rust-package`
always uses normal registry resolution and requires published dependencies.
Neither the source tree nor the released manifest acquires local path patches.

After the three sibling versions declared in `Cargo.toml` and the JavaScript
`package.json` are published on crates.io and npm, prepare cletter's registry locks:

```sh
ARTIFACT_ROOT=/absolute/persistent/release-artifacts \
  ccid check --repo . --check resolve-dependencies
```

This selector runs targeted `cargo update -p cnice -p cdate -p cink`
and `bun install --lockfile-only --ignore-scripts` in a copied source tree. It
requires the exact declared sibling crate versions and registry checksums; it
does not use local dependency patches or build packages. The exported `Cargo.lock`
and `bun.lock` have hashes in `resolve-dependencies.json` and `SHA256SUMS`. Verify
the receipt against the dispatched commit, review and copy those two files into
their repository locations, then commit before running final installed-package
validation. Resolving a lockfile is preparation, not passing build/test evidence.

The shared runner bounds concurrency to two build/test threads by default and
selected checks to 900 seconds; `CI_JOBS`, `CI_TEST_THREADS`, and `CI_TIMEOUT` can
supply a concrete different budget. It inherits dedicated package caches and
namespaces Cargo targets by canonical repository identity. It verifies source and
tool digests, preserves unchanged source freshness, supervises timeout/cancellation,
and never clears caches or installs system tools. Commands that generate source or
install dependencies run in owned scratch copies, preserving the verified input
tree and its reusable Rust timestamps. The dispatcher checks host
headroom, attaches to identical active work, and refuses a repeated completed
request unless an operator explicitly requests a diagnosed rerun.

Inspect existing runs before dispatch. After a failed Python check, select Python
again after correcting its inputs; a passed unrelated Rust check remains evidence.
Keep exact check receipts and durations when assessing whether wider validation is
needed. Linux results do not establish native Windows/macOS behavior or another
Rust/Node/Python version. Unavailable checks remain explicitly unverified.

Select `typst-conformance` for Typst implementation, shared-vector or serializer
changes; the installed-package smoke test alone does not run the full corpus.
Its Python fallback reuses the existing `typst==0.15.0` cache with networking and
Python downloads disabled, and fails if that compiler is unavailable. The vector
script itself never installs a compiler. Its receipt records the exact checked
source commit; reuse against an earlier package release requires verifying that
the Typst implementation and shared vectors are unchanged.

`typst-family-preview` checks SHA-bound prepared Universe archives for all four
Apache family packages and compiles every README preview-import example. Supply
the four `typst-preview` entries through the existing dependency manifest.
