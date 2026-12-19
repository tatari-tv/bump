# Design Document: `bump release` ignores untracked files

**Author:** Scott Idler
**Date:** 2026-12-18
**Status:** Implemented
**Review Passes Completed:** 5/5 (panel round 1 folded in; see Resolved Decisions)

## Summary

`bump release` refuses any tree with an untracked file, and its version commit runs
`git add -A`, which is why it has to. This doc makes the release verbs stage only the
tracked version files bump wrote, and makes their clean-tree check ignore untracked
files, except an untracked root manifest or lockfile, which still refuses. An untracked
handoff, scratch file or build artifact then neither blocks a release nor rides into its
version commit. Plain `bump` keeps committing the operator's work.

## Problem Statement

### Background

- The handoff skill writes `docs/handoff/<slug>.md` and leaves it untracked on purpose:
  Scott does not want handoffs committed by default.
- `bump release` refuses an untracked file as a dirty tree. Every repo with an open
  handoff cannot release until the file is moved or `git stash push -u`'d. This shows up
  repeatedly in harvested session notes, and this repo hits it right now
  (`git status --short` -> `?? docs/handoff/`).
- Precedent in this repo: `tag_ladder` (`--tag-only`, `src/main.rs`) and `bump finish`
  (`src/release/finish.rs`) already check tracked changes only, via
  `git::has_tracked_changes`. Commit `ee96602` made that call for `--tag-only`: "an
  unrelated scratch file is not a reason to refuse". They can, because neither stages.

### Problem

The untracked-file refusal is load-bearing today. Three release code paths assume a
fully clean tree:

| Site | Today | Why it matters |
|---|---|---|
| `release::classify` | `git::porcelain_lines` (bare `--porcelain`) -> `ReleaseState::DirtyTree` | the refusal itself |
| `release::version_commit_to` (inherited-pending row, gated `--standalone`) | `lang::write_all` then `git::stage_all` (`git add -A`) | doc comment: "the tree is clean at classification, so only version files stage" |
| `process_directory` (`src/main.rs`), called by `release::version_commit` | `has_changes = git::has_uncommitted_changes` (bare `--porcelain`); both workflows run `git::stage_all`; `predirty_files = git::dirty_files` (bare `--porcelain`) | an untracked file flips the run into the "uncommitted changes" workflow and `git add -A` sweeps it into the version commit |

Relaxing only `classify` would let `git add -A` commit the handoff into the release.

A second, quieter dependency (panel round 1): `lang::detect` and each manifest's
`sync_lockfiles` key on file existence, not on git tracking. An untracked root
`package.json` is detected as a manifest; an untracked `uv.lock` or `package-lock.json`
gets a sync (and a missing tool aborts after the tracked manifest was written); an
untracked `Cargo.lock` gets rewritten by `cargo update`. So "ignore every untracked file"
cannot be honored for version-bearing files without teaching detection about git.

### Goals

- `bump release` (ungated, gated, `--standalone`, inherited-pending) proceeds with
  untracked files present, other than root version-bearing files.
- The version commit holds only tracked version files bump wrote; untracked files stay
  untracked and byte-identical.
- A modified or staged tracked file still refuses with `DirtyTree`. A newly `git add`ed
  file counts as tracked (`A ` shows under `--untracked-files=no`), so it refuses too.
- An untracked root `Cargo.toml`, `Cargo.lock`, `pyproject.toml`, `uv.lock`,
  `package.json` or `package-lock.json` still refuses with `DirtyTree`.
- Plain `bump` (no subcommand) behaves exactly as today.

### Non-Goals

- Plain `bump` with uncommitted work, including hand-run `bump --no-tag`: unchanged.
  That mode commits the operator's work with the version, and `git add -A` is correct
  there (an untracked new source file is part of that work).
- Teaching `lang::detect` / `sync_lockfiles` to skip untracked files. Refusing is the
  narrow fail-closed answer; see Resolved Decisions.
- The 4 tests that fail under a symlinked `TMPDIR` (see Acceptance Criteria). Parked:
  their own fix (canonicalize the tempdir in the fixtures), not this doc's.
- `/plan:release` (tatari-skills `plan` plugin) pre-flight reads bare
  `git status --porcelain` and treats an untracked handoff as work to commit (it stages
  by explicit path, so nothing rides, but the agent is asked to judge it). Parked:
  tatari-skills follow-up once this ships.
- The handoff skill and the harvested "stash the handoff" advice in `scottidler/claude`.
  Parked: once this ships, that advice is stale; whoever next edits those notes drops it.

## Proposed Solution

### Overview

1. One release tree check, `release::release_blockers`: tracked changes plus untracked
   root version-bearing files. `classify` turns a non-empty result into `DirtyTree`; the
   two commit sites bail on it (fail closed, covers gated `--standalone`'s post-classify
   checkout).
2. Release commits stage exactly the tracked subset of `lang::write_all`'s `touched`
   through a new `git::stage_tracked`, then assert the staged set is a subset of
   `touched` before committing. Never `git add -A`.
3. `Cli::never_amend` is renamed `release_commit`, the one signal that a
   `process_directory` call is a release verb's version commit.

### Architecture

```
release::classify ── release_blockers(dir) non-empty -> DirtyTree
        │
        ├─ VersionCommit::Level -> version_commit -> process_directory(cli.release_commit = true)
        │       release_blockers(dir) non-empty -> bail (before any write)
        │       has_changes = false ; predirty_files = []          # tree is tracked-clean
        │       clean branch: touched = write_all(..) ; stage_tracked(dir, &touched)
        │                     staged ⊆ touched else bail ; commit
        │
        └─ VersionCommit::To -> version_commit_to
                release_blockers(dir) non-empty -> bail (before any write)
                touched = write_all(..) ; stage_tracked(dir, &touched)
                staged ⊆ touched else bail ; commit

plain bump -> process_directory(cli.release_commit = false)   # unchanged: stage_all, bare porcelain
```

### Data Model

- `src/lang.rs`: `pub fn version_bearing_names() -> &'static [&'static str]`, the union
  of `manifest_files` and `synced_lockfiles` across project types (`Cargo.toml`,
  `Cargo.lock`, `pyproject.toml`, `uv.lock`, `package.json`, `package-lock.json`).
  Built from those two tables so the lists never diverge.
- `src/cli.rs`: `never_amend: bool` -> `release_commit: bool` (still `#[arg(skip)]`).
  Doc comment names its four effects: new commit never amend, release tree check,
  version-files-only staging, no "Next:" `--no-tag` hint (`src/main.rs`, end of
  `process_directory`).

### API Design

- `release::release_blockers(dir) -> Result<Vec<String>>`: `git::porcelain_lines(dir)`
  (unchanged, untracked included), keeping every non-`??` line plus each `?? <name>`
  line whose path is in `lang::version_bearing_names()`. Root paths only: porcelain
  prints repo-relative paths and detection is root-level. `pub(crate)` so
  `process_directory` can call it.
- `git::stage_tracked(path, files: &[PathBuf]) -> Result<()>`: new.
  - `files.is_empty()` -> return before running git. `git ls-files -z --` with no
    pathspec lists EVERY tracked file (panel round 1, both seats; Generic projects hit
    this with `needs_file_update: false`).
  - `git ls-files -z -- <files>` -> the tracked subset (`touched` holds absolute paths
    from `root.join`; `ls-files` accepts them and prints repo-relative paths, which
    `git add --` then takes from the same `current_dir`)
  - DEBUG-log each skipped untracked path; subset empty -> no-op; else
    `git add -- <subset>`
  - Why the filter: `git add -u -- <untracked path>` exits 128 with "pathspec did not
    match any file(s) known to git" (measured on git 2.53.0, 2026-12-18).
- Staged-subset assert, both commit sites: `git::get_staged_files` (repo-relative) must
  be a subset of `touched` made repo-relative; else `bail!` naming the extra paths.
- `git::stage_all`, `porcelain_lines`, `dirty_files`, `has_uncommitted_changes`,
  `has_tracked_changes`: unchanged.

Decisions from the handoff, closed:

1. **Release discriminator.** Rename `never_amend` -> `release_commit`. Both panel seats
   agreed. Reusing `never_amend` for staging would make the name lie; adding a second
   bool that is always set with it is two signals for one meaning.
2. **Gated and `--standalone`.** Every row that commits goes through `version_commit`
   (`process_directory`) or `version_commit_to`; both run `release_blockers` and
   `stage_tracked`. Gated `--standalone` checks out a branch after `classify`
   (`src/release/standalone.rs`), so the commit-site guard is what covers it, not
   `classify`. `AlreadyRiding` commits nothing.
3. **`dirty_files` for the lockfile guard.** Not called for a release commit:
   `release_blockers` already proved the tree tracked-clean, so `predirty_files` is the
   empty set and a bump-synced lockfile reads as version-only, which is correct. Plain
   `bump` keeps today's call.

### Implementation Plan

#### Phase 1: Release tree check and version-files-only staging
**Model:** opus
- `src/lang.rs`: `version_bearing_names()` built from `manifest_files` and
  `synced_lockfiles`; unit test that it holds the six names.
- `src/git.rs`: `stage_tracked` with DEBUG entry/exit logging. Unit tests:
  - `stage_tracked_stages_a_modified_tracked_file`
  - `stage_tracked_skips_untracked_paths` (untracked path given, exit 0, not staged)
  - `stage_tracked_empty_input_stages_nothing`: a modified tracked sentinel plus empty
    input; the index is unchanged (bites: drop the `is_empty` return and it fails)
- `src/cli.rs`, `src/main.rs`, `src/release.rs`, `src/release/tests/pr.rs`: rename
  `never_amend` -> `release_commit`; rewrite the field's doc comment (four effects).
- `src/release.rs`:
  - `release_blockers`; `classify` uses it for `DirtyTree`.
  - `version_commit_to`: `release_blockers` bail, `touched = lang::write_all(..)?`,
    `stage_tracked`, staged-subset assert; fix its doc comment.
  - `ReleaseState::DirtyTree` doc comment and refusal text: tracked changes or an
    untracked manifest/lockfile; advice "Commit or stash them, then bump release"
    (other untracked files no longer refuse).
  - Ungated dry-run line `[dry-run] bump --no-tag{force} (...)` and the step-1 comment
    ("the existing `--no-tag` code path, reused verbatim") reworded: the release commit
    stages only the version files, which hand-run `bump --no-tag` does not.
- `src/main.rs` `process_directory`, when `cli.release_commit`:
  - `release::release_blockers` non-empty -> `bail!` before any write.
  - `has_changes = false`, `predirty_files = Vec::new()`; otherwise today's calls.
  - Clean-tree branch: hoist `touched` out of the `needs_file_update` block (empty when
    false); `stage_tracked(dir, &touched)` + staged-subset assert when
    `cli.release_commit`, else `stage_all`.
- Tests (all temp-repo, no network):
  - `release::tests::ungated::ungated_release_leaves_untracked_file_out`: untracked
    `notes.md`; release succeeds; `git show --name-only HEAD` lists no `notes.md`;
    `git status --porcelain` still shows `?? notes.md`.
  - `release::tests::gated::gated_release_leaves_untracked_file_out`: same assertions on
    the feature branch's version commit.
  - `release::tests::pr::inherited_pending_leaves_untracked_file_out`: same, through
    `version_commit_to`.
  - `release::tests::ungated::refuses_an_untracked_lockfile`: after `setup_released`,
    write an untracked `Cargo.lock`; release refuses with `DirtyTree` listing
    `?? Cargo.lock`; the file's bytes are unchanged (refused before any `cargo update`,
    so the test needs no registry).
  - `release::tests::ungated::refuses_dirty_tree`: change the fixture to a modified
    tracked file (today it writes an untracked `dirty.txt`, which would now pass).
  - `release::tests::ungated::dirty_tree_refusal_lists_the_files_and_working_advice`:
    assert ` M Cargo.toml` is listed, `scratch.txt` is not, the new advice text is
    present, and REVERSE today's `!err.contains("Commit or stash")` assertion (it
    forbids exactly the new advice).
  - `tests::plain_bump_commits_untracked_work_with_the_version` (`src/main.rs`): plain
    `bump -a` (the `-a` keeps `determine_commit_message` off the editor, as
    `no_tag_bumps_file_without_tagging` does) with an untracked `new.rs` and a modified
    tracked file; both land in the version commit.
  - Bite checks (release commits never open the editor: their staged set is
    version-only): swap `stage_tracked` back to `stage_all` in `process_directory`'s
    release branch AND remove the staged-subset assert; the ungated and gated
    untracked-file tests fail. Same in `version_commit_to`; the inherited-pending test
    fails. Then restore `stage_all` alone with the assert kept; the same tests fail on
    the assert. Record all three in the implementation notes.
- **Success criteria:**
  - `cargo test untracked` passes and its run includes the tests above with
    `untracked` in the name
  - `rg -n 'stage_all' src/release.rs` returns no matches
  - `rg -n 'never_amend' src` returns no matches

#### Phase 2: The three surfaces agree
**Model:** sonnet
- Per `CLAUDE.md`: CLI help, `plugin/skills/cli/SKILL.md`, `README.md`.
  - `src/cli.rs` release help state table: "gate unknown, dirty tree, detached HEAD"
    -> "gate unknown, tracked changes or an untracked manifest/lockfile, detached HEAD",
    plus "(other untracked files are fine, never staged)", matching the `finish` help.
  - `README.md` state-table row for the dirty tree: same contract.
  - `plugin/skills/cli/SKILL.md` "Dirty tree" bullet: same.
  - `CLAUDE.md` ("the weekly `pointer-refs` workflow"): the tatari-skills `pointer-refs` workflow runs on
    weekdays, not weekly (cron `0 6 * * 1-5` in tatari-skills
    `.github/workflows/pointer-refs.yaml`).
- **Success criteria:**
  - `rg -n 'gitignore them|git stash -u' src README.md plugin/` returns no matches
  - `otto ci` exits 0

## Acceptance Criteria

- [ ] `rg -n 'stage_all' src/release.rs` returns no matches.
  Observed on main: `rg -n 'stage_all' src/release.rs` -> `1493:    git::stage_all(dir)?;`
  (1 line). Flips in Phase 1.
- [ ] `rg -c 'never_amend' src` returns no matches.
  Observed on main: `rg -c 'never_amend' src` -> `src/release.rs:2`, `src/main.rs:4`, `src/release/tests/pr.rs:1`,
  `src/cli.rs:1` (8 lines). Flips in Phase 1.
- [ ] `cargo test -q -- --list | rg -i untracked` lists
  `ungated_release_leaves_untracked_file_out`, `gated_release_leaves_untracked_file_out`,
  `inherited_pending_leaves_untracked_file_out`, `refuses_an_untracked_lockfile`,
  `stage_tracked_skips_untracked_paths`, and
  `plain_bump_commits_untracked_work_with_the_version`, and `cargo test untracked` passes.
  Observed on main: `cargo test -q -- --list | rg -i untracked` lists only `load_at_reads_committed_config_never_untracked`,
  `finish_allows_untracked_file`, `tag_only_allows_untracked_file`,
  `finish_n_behind_falls_back_to_an_untracked_bump_yml`. Cannot pass until Phase 1
  builds the tests.
- [ ] `rg -n 'gitignore them|git stash -u' src README.md plugin/` returns no matches.
  Observed on main: `rg -n 'gitignore them|git stash -u' src README.md plugin/` -> 4 lines (`README.md:79`, `plugin/skills/cli/SKILL.md:119`,
  `src/release.rs:1048`, `src/release/tests/ungated.rs:357`). Flips in Phases 1-2.
- [ ] `otto ci` exits 0 on the feature branch.
  Observed on main (2026-12-18): `otto ci` exit 1 with this session's
  `TMPDIR=/tmp/claude-1000`, a symlink to `/media/saidler/4tb/claude-tmp`. 4 tests fail
  (`worktree_for_branch_finds_sibling_worktree_and_none_otherwise`,
  `finish_ahead_default_refuses_before_pull`, `finish_diverged_default_refuses_before_pull`,
  `finish_refuses_tracked_change_in_the_resolved_worktree`): each compares an
  uncanonicalized tempdir path with git's canonical one. Pre-existing, unrelated.
  `TMPDIR=/media/saidler/4tb/claude-tmp otto ci` exit 0 (`--bin bump`: 436 passed, 0
  failed). The build runs CI with a canonical `TMPDIR`.

## Resolved Decisions

- 2026-12-18: `never_amend` -> `release_commit` (handoff decision 1; both panel seats
  agreed in round 1). It carries four effects, all listed in its doc comment.
- 2026-12-18: stage the tracked subset of `touched`, never `git add -u -- <touched>`
  alone (exit 128 on an untracked path, measured), and short-circuit empty input
  (`git ls-files --` with no paths lists the whole tree; panel round 1 must-fix).
- 2026-12-18: an untracked root manifest or synced lockfile REFUSES (panel round 1
  must-fix 2, Staff Engineer). Detection and sync read the disk, so letting those
  through means an untracked `package.json` gets detected and rewritten, an untracked
  `uv.lock` aborts half-written when `uv` is missing, and an untracked `Cargo.lock` is
  rewritten in place. Refusing keeps the release fail closed with one list. Teaching
  `detect`/`sync_lockfiles` about git was rejected: it changes plain `bump` too and
  spreads git awareness into every manifest adapter.
- 2026-12-18: both commit sites run `release_blockers` and bail before writing, rather
  than trusting `classify` (gated `--standalone` checks out a branch after classify).
- 2026-12-18: staged-subset assert before each release commit (panel round 1 defer 8,
  adopted: one `get_staged_files` call, fails closed if anything outside `touched` got
  staged during the run).
- 2026-12-18: an untracked `bump.yml` no longer refuses and `config::load` reads the
  working-tree copy, so it can supply `install:` (panel round 1 defer 9). Accepted: same
  as `bump finish` today (`finish_n_behind_falls_back_to_an_untracked_bump_yml`); the
  tree is the operator's own.

## Alternatives Considered

### Alternative 1: Relax `classify` only
- **Description:** switch `classify` to `has_tracked_changes`, leave staging alone.
- **Why not chosen:** `git add -A` then commits the untracked file into the release.

### Alternative 2: Auto-stash untracked files around the release
- **Description:** `git stash push -u` before, `git stash pop` after.
- **Why not chosen:** a crash mid-release strands the operator's files in a stash, and
  `bump release` spans a CI wait. Staging only what bump wrote needs no undo.

### Alternative 3: Stage `touched` with `git add -- <touched>` (no tracked filter)
- **Description:** stage exactly what `write_all` returned.
- **Why not chosen:** with untracked version files refused, `touched` is all tracked in
  practice; the filter costs one `ls-files` and keeps "a release adds no path" true by
  construction rather than by the refusal list.

### Alternative 4: Skip untracked files in `lang::detect` / `sync_lockfiles`
- **Description:** let untracked manifests and lockfiles through, ignore them at detection.
- **Why not chosen:** see Resolved Decisions (changes plain `bump`, spreads git into
  every adapter).

### Alternative 5: A tracked-only status read instead of filtering `porcelain_lines`
- **Description:** Staff Engineer's simplification: one tracked-status read.
- **Why not chosen:** the refusal must still see `?? Cargo.lock`, so the untracked lines
  are needed; filtering one read is simpler than two reads.

## Technical Considerations

### Dependencies

None new. `git ls-files` and `git add --` are in every supported git (>= 2.20, per
`check_tool_version`).

### Blast Radius

- This repo only. Consumers: `/plan:release` callers get the fix on install.
- `tatari-skills` pins `plugin/` by tag; its weekday `pointer-refs` workflow proposes
  the pin bump. No manual step for the pin. `/plan:release` pre-flight follow-up is
  parked (Non-Goals).
- Ship order: this repo is gated. `bump release` on the feature branch, `/pr:create`,
  `bump finish` after merge (via `/plan:release`).

### Performance

One extra `git ls-files` and one `git diff --cached --name-only` per release commit.

### Security

Fewer files reach a pushed commit. Fail-closed refusal on tracked changes and
version-bearing untracked files is kept; the staged-subset assert adds a second check
at commit time.

### Testing Strategy

Temp-repo integration tests in `src/release/tests/` (existing fixtures
`setup_released`, `setup_gated_feature_branch`) and `src/main.rs` tests, plus the bite
checks in Phase 1. Run CI with a canonical `TMPDIR` in this environment.

### Rollout Plan

Gated release through `/plan:release` after the build. The installed `bump` is the old
binary and refuses an untracked handoff, so this release itself ships with
`docs/handoff/` stashed or committed. Shakedown runs the NEW binary after `bump finish`
installs it: with an untracked file present, `bump release -n` proceeds past `classify`
on a repo with work to release.

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| A future manifest writes a file not in `version_files()`/`sync_lockfiles()` | Low | High: file left unstaged, version commit incomplete | `write_all` is the one source of `touched`; the next release refuses on the leftover tracked change, so it cannot silently ship twice |
| A new manifest type adds a lockfile but not to `synced_lockfiles` | Low | Med: its untracked lockfile passes the refusal | `version_bearing_names()` is built from the same tables the lockfile guard uses |
| Untracked file referenced by the build (`include_str!`) makes local install differ from CI | Low | Low | tracked code referencing it already fails CI before the tag |
| Gated `--standalone` checkout fails on an untracked file the target branch tracks | Low | Low | git refuses loudly ("would be overwritten"); nothing written |

## Open Questions

None.

## References

- `docs/handoff/release-ignores-untracked-files.md` (source brief)
- Panel round 1 synthesis: `~/.cache/review-panel/runs/b6c9f867/synthesis.md`
- Commit `ee96602` (`--tag-only` ignores untracked files: precedent)
- `src/release.rs` `classify`, `version_commit_to`; `src/release/standalone.rs`;
  `src/main.rs` `process_directory`, `tag_ladder`; `src/git.rs`; `src/lang.rs`
  `detect`, `write_all`
