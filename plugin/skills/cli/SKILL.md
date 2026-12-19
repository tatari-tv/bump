---
name: cli
description: 'How to drive the `bump` CLI (tatari-tv/bump) correctly: read the gate verdict with `bump --gates`, cut a release with `bump release`, tag a merged PR with `bump finish`, read its refusals, and install the CLI when `bump` is not on PATH. Use when running any `bump` command, when a `bump` refusal needs reading, or when `bump` is missing. To ship a release end to end (commit, PR, merge wait, prove live), use `/plan:release`, which runs these commands for you.'
user-invocable: true
argument-hint: "[--gates|release|finish] [repo-path]"
allowed-tools: [Bash(bump:*)]
---

# bump:cli

`bump` bumps the version in `Cargo.toml`, `pyproject.toml` or `package.json`,
commits it, and tags it. Two verbs, `bump release` and `bump finish`, drive the
whole release: the version commit, the push, the CI wait, the tag, the tag push,
and the install. Every tag and push decision lives in the binary, so never
re-create a step by hand.

`bump --help`, `bump release --help` and `bump finish --help` are authoritative.
This skill ships from the same repo and tag as the CLI, so the two agree.

## Run every `bump` call bare

- One `bump` command per Bash call: no `&&`, no env prefix, no wrapper. The
  `allowed-tools` rule matches only a command that starts with `bump`.
- Pass the repo as an absolute path (`bump release <REPO>`). From a
  subdirectory, `bump` walks up to the repo root and says so on stderr.
- Run `bump release` and `bump finish` with `run_in_background: true`. The CI
  wait runs up to `--ci-timeout` (default 1800s), past the 600s foreground cap.

## Step 1: read the gate verdict

```bash
bump --gates <REPO>
```

It reads GitHub classic branch protection AND repo and org rulesets. Never infer
the gates yourself. Find the one line that starts with `Gates:`:

| `Gates:` line | Verdict |
|---|---|
| `Gates:  none (ungated)` | ungated: `bump release` on the default branch |
| `Gates:  <rules> (gated)` | gated: `bump release` on a feature branch, PR, then `bump finish` |
| `Gates:  UNKNOWN (could not verify: <reason>)` | stop; exit status is 1 |
| no `Gates:` line, more than one, or other text | stop |

Match the whole line. A missing verdict is never treated as ungated; `bump
release` fails closed on it too.

## Step 2: release

**Ungated** (on the default branch, work committed):

```bash
bump release [-m|-M] [--install "<cmd>"|--no-install] <REPO>
```

It commits the version, pushes the default branch, waits for green CI on that
exact sha, tags it, pushes the tag by name, and installs. Success prints
`Released vX.Y.Z on <default>`.

**Gated** (on the feature branch, work committed):

```bash
bump release [-m|-M] <REPO>
```

It commits the version onto the branch, pushes the branch, and stops. It never
opens a PR: a PR opened inside the binary escapes the `/pr:create` body checks.
It prints the line the PR body must carry, verbatim:

```text
Release: rides this PR (vX.Y.Z)
```

Open the PR with `/pr:create` and put that line in the body.

If the branch already has an open PR, `bump release` prints `open PR already
exists for <branch>` and no hand-off. Do not run `/pr:create`. Check that the
PR body carries `Release: rides this PR (vX.Y.Z)` (`gh pr view <branch> --json
body`); if it does not, add the line with `/pr:revise` before the PR merges.

After the PR merges, from any worktree of the repo:

```bash
bump finish [--install "<cmd>"|--no-install] <REPO>
```

It fast-forwards the default branch, waits for green CI on the merged sha, tags
it, pushes the tag, and installs.

**Preview** either verb with `-n`. It changes nothing (`bump finish -n` fetches
`origin/<default>` only).

## Read the refusals

Every refusal names its one exact next command. Run that command, then re-run
the verb.

- **Pending version** (the manifest version is not tagged yet): on an ungated
  repo, that version IS the release. A re-run reuses it and never bumps past it.
  On a gated feature branch that inherited the untagged version from the
  default branch, `bump release` bumps again and names the version it burns. To
  ship the inherited version, run `bump finish` before `bump release`.
- **Diff empty or version lines only:** never create a bump-only branch. The
  bump rides the feature PR. The one exception is the owner's order for a
  version-only release: `bump release --standalone "<the owner's exact words>"`.
  Use it only if the owner gave those words in this session; otherwise stop and
  report.
- **Branch name not its slug:** run the `git branch -m <slug>` it prints.
- **Behind or diverged:** run the `git pull --ff-only` or `git pull --rebase` it
  prints.
- **Stranded commits** (gated, local default ahead of origin): it prints the
  rescue commands. Never auto-rescue.
- **CI red, truncated, or never registered:** no tag exists. Fix the code and
  re-run. A repo with no CI on push declares `ci: none` in a committed
  `bump.yml`. Never use `--no-ci-gate`; it is for a human at a terminal.
- **`bump finish` says the bump never rode the PR:** stop and report. Fold the
  bump into the next feature PR.
- **Tracked changes, an untracked manifest/lockfile, or a symlinked version
  file:** it lists each offending `git status --porcelain` line and each
  `symlink <name> -> <target>`; replace a symlinked version file with a regular file. Commit them, remove them, or set them aside
  with `git stash push -u -- <path>` (plain `git stash` skips untracked files),
  then re-run. Other
  untracked files are fine; they are never staged.

## Install and verify

The install step runs, in order of precedence: `--install "<cmd>"`, the
`install:` key in the repo-root `bump.yml`, then `cargo install --path .` for a
root crate with a binary target and a `clap` dependency. Otherwise it prints
`install: skipped (<reason>)`.

After a `cargo install` of the repo, `bump` runs `<bin> --version` and fails
unless the output names the tag as a whole word (`bump v0.4.6`). A
`vX.Y.Z-N-g<sha>` or a bare `X.Y.Z` there is a build problem, not a version to
accept. The tag already stands: to reinstall only, re-run `bump finish <REPO>`.

Verify does not always run. It prints `verify: skipped (<reason>)` when the
install command uses shell syntax, is not `cargo install`, sets its own install
root (`--root`, `CARGO_INSTALL_ROOT=`, `CARGO_HOME=`), installs something other
than this repo, or the crate has no binary name or no `clap` dependency. After a
skip, run `<bin> --version` yourself before calling the version installed.

## Rules that never bend

- Never tag a branch, or create, move, or delete a tag by hand.
- Never `git push --tags` or `--follow-tags`.
- Never hand-edit a `version =` line: `bump` owns it.
- If a push is rejected after a tag exists locally, stop. Do not push the tag,
  retry variations, or change repo settings. Report the exact state.
- If the install fails, report it. Do not roll back the push.

## Primitives (manual use)

The verbs replace these. Use them only when a human asks for the manual flow.

```bash
bump [-m|-M] [-n] [DIR]     # bump, commit, tag; refuses on a gated repo
bump --no-tag [-m|-M]       # gated: bump and commit on the feature branch, no tag
bump --tag-only             # gated: tag HEAD only if HEAD == origin/<default>
```

## Install the CLI (only if `bump` is not already on PATH)

Check first: `command -v bump`. If it prints a path, skip this section.

Preferred: download the latest release binary with the GitHub CLI and check its
SHA-256. Pick the tarball suffix for the platform (`uname -s`/`uname -m`):

| OS / arch        | suffix          |
|------------------|-----------------|
| Linux x86_64     | `linux-amd64`   |
| Linux arm64      | `linux-arm64`   |
| macOS Intel      | `macos-x86_64`  |
| macOS Apple      | `macos-arm64`   |

```bash
set -euo pipefail
case "$(uname -s)/$(uname -m)" in
  Linux/x86_64)        suffix=linux-amd64 ;;
  Linux/aarch64|Linux/arm64) suffix=linux-arm64 ;;
  Darwin/x86_64)       suffix=macos-x86_64 ;;
  Darwin/arm64)        suffix=macos-arm64 ;;
  *) echo "unsupported platform; download manually: https://github.com/tatari-tv/bump/releases/latest"; exit 1 ;;
esac

# Probe the prerequisites and print the fix for whichever one fails.
if ! command -v gh >/dev/null 2>&1; then
  echo "GitHub CLI (gh) is not installed. Install it from https://cli.github.com/ ,"
  echo "or download the binary manually: https://github.com/tatari-tv/bump/releases/latest"
  exit 1
fi
if ! gh auth status >/dev/null 2>&1; then
  echo "gh is not authenticated. Run: gh auth login"
  exit 1
fi
if ! gh repo view tatari-tv/bump >/dev/null 2>&1; then
  echo "Can't reach tatari-tv/bump. Authorize SSO for the tatari-tv org on your"
  echo "gh token (re-run 'gh auth login' and enable SSO), or download manually:"
  echo "https://github.com/tatari-tv/bump/releases/latest"
  exit 1
fi

mkdir -p "$HOME/.local/bin"
tmp="$(mktemp -d)"
gh release download --repo tatari-tv/bump --pattern "bump-*-${suffix}.tar.gz*" --dir "$tmp"
tarball="$(ls "$tmp"/bump-*-"${suffix}".tar.gz)"
expected="$(awk '{print $1; exit}' "${tarball}.sha256")"
if command -v sha256sum >/dev/null 2>&1; then
  actual="$(sha256sum "$tarball" | awk '{print $1}')"
else
  actual="$(shasum -a 256 "$tarball" | awk '{print $1}')"
fi
if [ "$expected" != "$actual" ]; then
  echo "checksum mismatch for $(basename "$tarball") (expected $expected, got $actual)"
  rm -rf "$tmp"
  exit 1
fi
tar -xzf "$tarball" -C "$tmp"
rm -f "$HOME/.local/bin/bump"
install -m 0755 "$tmp/bump" "$HOME/.local/bin/bump"
rm -rf "$tmp"
echo "Installed $("$HOME/.local/bin/bump" --version) to ~/.local/bin (ensure it is on PATH)."
```

If `gh` cannot be installed or authenticated at all, the last-resort fallback is
to build from source (slow, needs the Rust toolchain and SSO-authorized git):

```bash
cargo install --git https://github.com/tatari-tv/bump
```
