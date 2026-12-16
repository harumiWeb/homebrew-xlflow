# Homebrew tap for xlflow

Binary distribution for [xlflow](https://github.com/harumiWeb/xlflow), generated
from the exact archives accepted and published by the official release workflow.

## Initial release status

This tap is bootstrapped **without a formula**. The first formula will be proposed
only after xlflow v0.40.0 (or a later stable release) is publicly released and its
published archives match the accepted candidate bytes and SHA256 manifests.
Older v0.39 releases are not a macOS fallback. Until that formula PR passes CI and
is merged, the Homebrew install command below is not available.

## Install after the first formula is published

```sh
brew tap harumiweb/xlflow
# Review Formula/xlflow.rb before trusting this executable Ruby formula.
brew trust --formula harumiweb/xlflow/xlflow
brew install harumiweb/xlflow/xlflow
xlflow version
```

Update with `brew update && brew upgrade harumiweb/xlflow/xlflow`; uninstall with
`brew uninstall xlflow` and optionally `brew untap harumiweb/xlflow`.

Supported binary targets: macOS 15+ Apple Silicon arm64 and Intel x86_64;
Linux x86_64 with glibc 2.39 or newer on Homebrew-supported systems. Linux arm64,
musl/Alpine and Windows Homebrew are not supported. Linux binaries are CGO builds,
not portable static executables. On Apple Silicon use a native terminal for arm64;
a Rosetta Homebrew installation selects the Intel archive.

The formula installs the prebuilt CLI, README and MIT license. It does not build
Go source, download another binary, or provide the Windows Excel bridge.
Homebrew SHA256 checks are separate from GitHub attestation. Mac archives have
ad-hoc integrity signatures, without Apple Developer ID signing or notarization.
Respect Gatekeeper and managed-device policy; do not disable security controls.

Linux/macOS default to local saved-file workflows with closed workbooks.
VBE compilation, live UserForm builds and macro execution require native Windows
Excel. See [installation and platform details](https://harumiweb.github.io/xlflow/installation).

## Maintainers

The generator and publishing/recovery contract live in
[`scripts/release/homebrew.py`](https://github.com/harumiWeb/xlflow/blob/main/scripts/release/homebrew.py)
and [the release specification](https://github.com/harumiWeb/xlflow/blob/main/docs/specs/homebrew-release.md).
The xlflow release workflow opens a versioned PR here only after official
publication. Review its SHA256/URLs and all three native tap CI jobs before merging.
Never edit a published version's URL/digest in place or merge a downgrade.

The bootstrap commit intentionally contains no placeholder hashes, fabricated
v0.40 assets, or automatic initialization using embedded credentials.
