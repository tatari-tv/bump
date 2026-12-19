# bump

## Surfaces that must agree before a tag

A behavior change to a flag or a verb touches three places:

- the CLI help (`src/cli.rs` and the `--help` text of `release` and `finish`)
- `plugin/skills/cli/SKILL.md`, the Claude Code plugin consumed by `tatari-skills`
- `README.md`

Grep all three for the old wording before `bump release`:

```bash
rg -n '<the old string>' src/ README.md plugin/
```

A tag is immutable. A stale `plugin/` inside a tag costs a new release.

## Publishing the plugin

`tatari-skills/.claude-plugin/marketplace.json` pins `plugin/` by `ref` to a release
tag. Tagging here does not update the plugin; the weekday `pointer-refs` workflow in
`tatari-skills` proposes the pin bump. Read the tag's copy before pinning:
`git show <tag>:plugin/skills/cli/SKILL.md`.

## Release

This repo is gated. Ship with `bump release` on the feature branch, open the PR with
`/pr:create`, and run `bump finish` after it merges.
