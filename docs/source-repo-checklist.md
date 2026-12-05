# Source Repo Checklist

This checklist tracks the follow-up work required in source repos to move from temporary HEAD formulas to stable, release-driven formulas in this tap.

## bopca

Retired: the formula was removed from this tap and `cboone/bopca` is archived.

## right-round

- [ ] Cut first SemVer tag and release (for example `v0.1.0`).
- [ ] Ensure release workflow publishes tarballs and checksums.
- [x] Add a GoReleaser `brews` block targeting `cboone/homebrew-tap`.
- [ ] Set `HOMEBREW_TAP_TOKEN` as an Actions secret so GoReleaser can push formula updates.
- [ ] Replace HEAD-only formula with stable release formula once first tag is published.

## fm

- [x] Add release workflow (tags `v*`) that publishes release assets and checksums.
- [x] Add GoReleaser config and `brews` block targeting `cboone/homebrew-tap`.
- [ ] Decide and document version strategy (`--version` output contract).
- [ ] Set `HOMEBREW_TAP_TOKEN` as an Actions secret so GoReleaser can push formula updates.
- [ ] Replace HEAD-only formula with stable release formula once the tap token is configured.

## gh-problemas

- [x] Add release workflow (tags `v*`) that publishes release assets and checksums.
- [x] Add GoReleaser config and `brews` block targeting `cboone/homebrew-tap`.
- [x] Migrate module path from `github.com/hpg/gh-problemas` to `github.com/cboone/gh-problemas`.
- [ ] Set `HOMEBREW_TAP_TOKEN` as an Actions secret so GoReleaser can push formula updates.
- [ ] Replace HEAD-only formula with stable release formula once the tap token is configured.

## pbcopy2

- [ ] Add GoReleaser config and `brews` block targeting `cboone/homebrew-tap`.
- [ ] Set `HOMEBREW_TAP_TOKEN` as an Actions secret so GoReleaser can push formula updates.
- [ ] After first GoReleaser-managed release, verify the auto-generated formula replaces the manual one correctly.
