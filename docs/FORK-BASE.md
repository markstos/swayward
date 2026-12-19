# Fork base

swayward is a fork of niri, based on upstream main at commit 5e10102d8fb6c0273ac4993cf025c094972d601e (2026-12-19).

Upstream source: the Git remote named `upstream`.

Full niri history is preserved, so `git blame` and `git log --follow` reach niri's original commits. That archaeology is the point: inherited backend code carries its original rationale.

This base is 385 commits *after* the `v26.04` tag, so it is a commit rather
than a release. That is deliberate: rebasing back onto `v26.04` would discard
upstream fixes we depend on. See [Upstream strategy](UPSTREAM.md).

To follow a later niri release (the next target must be a tag after
5e10102d), use the merging-rebase described in [Upstream strategy](UPSTREAM.md):

    contrib/merging-rebase --apply vXX.YY

`swayward --version` prints this base from `NIRI_BASE` in `src/utils/mod.rs`.
Update it with this file; a test fails while the two disagree.

See [Divergence from upstream niri](DIVERGENCE.md) for every edit to an
inherited file.
