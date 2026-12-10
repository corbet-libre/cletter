# Releasing cletter

Keep Cargo.toml, Cargo.lock, package.json, jsr.json, pyproject.toml, and
typst.toml versions consistent. Published contents are immutable: use a new
version for corrections.

1. Update versions and CHANGELOG.md (a `## X.Y.Z - date` section becomes the
   release notes), then regenerate canonical tables with
   `bash js/@corbet-labs/cletter/scripts/sync-assets.sh`. When the sibling
   requirements in `Cargo.toml` change, update the matching
   `@preview/<name>:<version>` imports in `typst/letter.typ` (the metadata
   check requires them to be equal) and run
   `python scripts/typst-conformance.py /path/to/family` against the final
   sibling checkouts.
   Commit to `main` with a signature the forge verifies; the commit's own
   `ci / verify` run must be green.
2. Optionally rehearse: dispatch the `release` workflow on `main`. Without a tag it
   is a dry run of that commit: each registry's own tool rehearses the upload and
   nothing is published. Its `only` input narrows the rehearsal to some registries
   (`crates npm jsr pypi`).
3. Push the tag `vX.Y.Z` for the version in `Cargo.toml` on that commit. The tag
   push is the only release trigger. The `release` workflow only hands the commit to
   the release publication unit of the build host; it holds no registry credential
   and builds nothing.
4. The unit checks that the commit carries a signature the forge verifies for the
   maintainer, is on `main`, and that every CI status of the commit is green (it
   waits for pending ones). It then builds each package once from the lockfiles
   (`cargo package --locked`, `npm pack`, `uv build`) and uploads with each
   registry's own tool to crates.io, npm and PyPI. A version a registry already has
   is skipped, a package name a registry has never seen is never published by this
   route, and every upload is read back from the registry. JSR is rehearsed
   (`deno publish --dry-run`) but not uploaded by this route yet, so the JSR package
   can trail the other registries.
5. The outcome is the commit status `release-publish` on the tagged commit. After a
   successful release the unit runs `ci` on `main` again, so the published-consumer
   checks (`published-npm`, `published-jsr`, `published-python`) run against the
   published packages; they skip a version that is not on a registry yet and fail on
   any other answer. State the status per registry. A successful upload response or
   version collision is insufficient proof.

Publish sibling dependencies before cletter and resolve its committed locks
against those registry versions. Local path overrides are integration evidence.

## Re-running

A failed or partial release is repeated by re-running the failed `release` job of
the tag: the unit skips every version a registry already has, so only the missing
packages are uploaded. Never move or delete a pushed tag. When the failure needs a
change to the repository, fix `main` and release the next patch version.

The npm registry serves npm, pnpm, Yarn, Bun, Deno's npm imports, and browser
CDNs. A successful Linux check does not prove native Windows/macOS behavior.
Minimum-runtime checks are separate from current-runtime checks. Record any
unavailable runtime or registry explicitly instead of marking it verified.

The Typst archive installs into an `@local` package namespace. Its sources
import cnice, cdate and cink as `@preview` packages; `scripts/package-typst.py`
installs those from the sibling checkouts beside this repository (or the
directory given as its argument) and fails when their versions differ from the
imports. Release the siblings first. Typst Universe requires a separate
eligible submission; see [installation](installation.md).
