## Releasing

A release is a version bump in `.claude-plugin/plugin.json` pushed to `main`: the repository's `release` workflow then tags it `vX.Y.Z` and publishes a GitHub release whose notes are the commit's message (less its first line). A version tagged by hand is left alone.

1. Bump `version` in `.claude-plugin/plugin.json`; update the README when behaviour changed.
2. `claude plugin validate .` and `claude plugin test .`
3. Commit to `main` as `clawd-guard X.Y.Z: <what changed>`, with the notes as bullets in the body, and push.

Installed copies pick it up with `claude plugin update clawd-guard@itsomidho`.

## Source

[github.com/itsomidho/clawd-guard](https://github.com/itsomidho/clawd-guard) · [issues](https://github.com/itsomidho/clawd-guard/issues) · MIT
