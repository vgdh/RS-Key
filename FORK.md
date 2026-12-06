# Fork notes (`vgdh/RS-Key`)

This fork publishes firmware builds of upstream
[`TheMaxMur/RS-Key`](https://github.com/TheMaxMur/RS-Key) as GitHub Releases,
without running upstream's Nix/SLSA release pipeline.

## How a release happens

`.github/workflows/release-on-sync.yml` runs when the `ci` workflow finishes on
`main`. It reads the newest `## [x.y.z]` section of `CHANGELOG.md` at the built
commit — tags are not synced with the branch, so the changelog is the only
version source that arrives with a sync — then creates the tag `v<x.y.z>` and
publishes the images `ci` just built.

- One release per version. A sync that carries no new version publishes nothing.
- A sync that touches no firmware input still runs `ci` to a successful finish
  with zero images; the publisher then skips with a warning rather than
  failing, and the version stays unreleased until a build exists.
- `force` (manual dispatch) rebuilds an existing release in place: same tag,
  assets replaced.
- Assets: `rs-key-<tag>-<variant>.uf2` for every flavor in `ci.yml` except the
  `no-touch` variants (they auto-confirm user presence and are test-only), plus
  `SHA256SUMS` with bare filenames, so `sha256sum -c SHA256SUMS` works in any
  directory the assets were downloaded to.
- `yubikey` (`VIDPID=Yubikey5`) is a fork-local flavor row in `ci.yml`; it is not
  in upstream's matrix.

## What these builds are not

- No SLSA provenance, no cosign signature, no bit-identical rebuild gate. These
  are the CI images as built by GitHub's runners.
- The tag reuses upstream's version number, so it does **not** distinguish these
  files from upstream's signed release. That release is at
  [upstream's releases page](https://github.com/TheMaxMur/RS-Key/releases); for
  anything flashed on a device that matters, use it or build locally.
- Upstream's `release.yml` is disabled on this fork. It ends in
  `gh release create` for a tag whose release already exists, so on a fork it can
  only fail — after roughly 145 minutes of building.

## Manual release

Actions -> `release-on-sync` -> Run workflow:

| input | meaning |
| --- | --- |
| `tag` | publish this existing `v*` tag (bypasses the sync gate) |
| `sha` | commit to publish (default: the ci run's commit) |
| `run_id` | ci run to take the artifacts from (default: the triggering run) |
| `force` | publish even if this version already has a release |
