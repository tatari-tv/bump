# Implementation notes: `bump release` ignores untracked files

Planning doc: `docs/plan/2026-12-18-release-ignores-untracked-files.md`

## Phase 1: Release tree check and version-files-only staging

### Design decisions
- `version_bearing_names()`: `src/lang.rs:version_bearing_names`, a `LazyLock` union of `manifest_files` and `synced_lockfiles` over an `ALL_PROJECT_TYPES` array. Built from the two tables, so the refusal list cannot drift from the lockfile guard. Test pins the six names and that `poetry.lock` is absent.
- `release_blockers` honors `dir`'s repo prefix: `src/release.rs:release_blockers`. Porcelain prints root-relative paths, detection runs at `dir`, so the match is `?? <prefix>/<name>` (plain `?? <name>` at the root, the doc's case).
- One commit-site guard, `refuse_release_blockers`: `src/release.rs:refuse_release_blockers`, called by `process_directory` (when `release_commit`) and `version_commit_to`. One refusal text at both sites.
- One staged-subset assert, `assert_staged_within`: `src/release.rs:assert_staged_within`, called right after `stage_tracked` at both sites. Canonicalizes each `touched` path and strips the repo root: `touched` is `dir.join(..)` (can go through a symlinked TMPDIR), `get_staged_files` is root-relative.
- `stage_tracked` DEBUG-logs each skipped input by comparing its `path`-relative spelling against `ls-files` output: `src/git.rs:stage_tracked`. The `ls-files` output (relative to the same `current_dir`) goes straight to `git add --`.
- `process_directory` step 7: `release_commit` bails on blockers, then `(has_changes, predirty_files) = (false, [])`. Plain bump keeps `has_uncommitted_changes` + `dirty_files` untouched: `src/main.rs:process_directory`.
- `refuses_an_untracked_lockfile` runs with a standalone order. Without one, the `Nothing` row refuses right after the dirty check and would mask a regression; with one, a release that ignored the lockfile would go on to write and `cargo update`.
- `plain_bump_commits_untracked_work_with_the_version` holds `ENV_LOCK` with the probe forced `ungated`, so it is plain `bump -a` (tagging) offline, no `--no-verify`.

### Deviations
- Feature branch is `untracked-files-in-release`, not the doc slug: a PreToolUse guard denies any `release-*` branch name.
- `refuses_dirty_tree` modifies tracked `src/main.rs`, not `Cargo.toml`, so it stays distinct from `dirty_tree_refusal_lists_the_files_and_working_advice` (which covers ` M Cargo.toml`). Same intent: a modified tracked file.
- `release_blockers` adds the subdir prefix (above). Doc says "root paths only": identical at the root, fails closed in a subdir run.

### Tradeoffs
- Shared helpers (`refuse_release_blockers`, `assert_staged_within`) vs inline at each site: shared, so the two commit sites cannot drift. `stage_tracked` + assert stay two visible calls per site, so the bite checks swap them per site.
- Canonicalize `touched` in the assert vs raw string compare: canonicalize. A symlinked tempdir or checkout path would otherwise make every staged path look foreign and refuse a correct commit. A version file missing after the write is a loud error.

### Bite checks
Run under `TMPDIR=/media/saidler/4tb/claude-tmp VISUAL=false EDITOR=false`, one test per process (`--exact`): a panic while holding `ENV_LOCK` poisons it for the rest of a shared run.

1. `process_directory` release branch: `stage_tracked` -> `stage_all`, assert removed.
   - `ungated_release_leaves_untracked_file_out`: FAILED ("Editor exited with error")
   - `gated_release_leaves_untracked_file_out`: FAILED ("Editor exited with error")
   - `inherited_pending_leaves_untracked_file_out`: passed, expected (that row is `version_commit_to`)
   - Why the editor: `notes.md` makes the staged set non-version-only, so `determine_commit_message` opens `$VISUAL`/`$EDITOR`. First attempt ran with the session's editor and hung on `nvim` until I killed it; hence `EDITOR=false`.
2. `version_commit_to`: `stage_tracked` -> `stage_all`, assert removed.
   - `inherited_pending_leaves_untracked_file_out`: FAILED (`left: "Cargo.toml\nnotes.md"`, `right: "Cargo.toml"`, "only the version file rides")
3. Both sites: `stage_all` restored, `assert_staged_within` kept.
   - All three FAILED on the assert: "refusing the release commit: staged path(s) outside the version files bump wrote: notes.md"
4. Extra: dropped the `files.is_empty()` return from `stage_tracked`.
   - `stage_tracked_empty_input_stages_nothing`: FAILED ("the index is unchanged")

Code restored after each check; `otto ci` green on the restored tree.

### Open questions
- A regression in release staging hangs these tests under an interactive `$EDITOR` (the editor opens) rather than failing. Pin `VISUAL`/`EDITOR` to `false` in the release-test fixtures (under `ENV_LOCK`) so it fails fast? Not done: outside Phase 1's bullets.

## Phase 2: The three surfaces agree
### Design decisions
- Release help, README state-table row, and the SKILL.md bullet all state the Phase 1 contract: tracked changes or an untracked manifest/lockfile refuse; other untracked files are fine and never staged; advice is commit or stash. Files: `src/cli.rs`, `README.md`, `plugin/skills/cli/SKILL.md`. The old `git stash -u` / remove / gitignore advice was dropped because it contradicted the release refusal text ("Commit or stash them, then bump release").
- `CLAUDE.md`: "weekly" -> "weekday" `pointer-refs`, per the doc's cron citation.
- Phase 1's open question (release test fixtures hang under an interactive $EDITOR if staging regresses): not adopted in this build. Release commits stage only version files, so determine_commit_message never prompts on a passing build; a regression hangs visibly rather than passing. Parked as a test-hardening follow-up.

### Deviations
- None.

### Tradeoffs
- Reworded the SKILL.md bullet title (not just body) vs keeping "Dirty tree": the old title named a condition that is no longer the contract.

### Open questions
- None.

## Implementation audit (panel round 2): folded findings

Source: `~/.cache/review-panel/runs/b6c9f867/synthesis.md` (Round 2). 0 must-fix, 4 cheap-win (all folded), 2 defer, 1 dropped.

### Design decisions
- Cheap-win 1 (`git::porcelain_lines`): reads `git status --porcelain --untracked-files=normal`. A repo with `status.showUntrackedFiles=no` hid an untracked `Cargo.lock` from `release_blockers` (probe P-b). Test: `refuses_an_untracked_lockfile_under_show_untracked_files_no`.
- Cheap-win 2 (`lang::SYNC_SIDE_EFFECT_NAMES`, `release::release_blockers`): an untracked `npm-shrinkwrap.json` or `yarn.lock` refuses, since a `package-lock.json` sync can write either. Kept out of `synced_lockfiles` so the lockfile guard is unchanged. Refused unconditionally, whatever the project type. Test: `refuses_an_untracked_npm_side_effect_file`.
- Cheap-win 3 (refusal advice in `release.rs`, README, plugin SKILL.md): "Commit them, remove them, or set them aside with `git stash push -u -- <path>`". Plain `git stash` skips the untracked lockfile this refusal now mostly names (the advice 1cf9248 had fixed).
- Cheap-win 4 (`release::version_commit`): `automatic: true`, a fixed "Bump version to <tag>" subject, as `version_commit_to` writes. With two manifest types `determine_commit_message` opened the editor. Test: `release_commit_with_two_manifest_types_uses_a_fixed_subject`.
- Supersedes the Phase 2 orchestrator note's claim that `determine_commit_message` never prompts on a passing build: it did prompt for repos with more than one manifest type. Cheap-win 4 makes the claim true for the release commit.

### Deviations
- Cheap-win 4 changes the release commit subject for a repo with no prior tag from "Release <tag>" to "Bump version to <tag>". `version_commit_to` already wrote that subject.

### Tradeoffs
- Defer 5 (a pre-commit hook that runs `git add -A` after `assert_staged_within`): not folded. It needs a hook that rewrites the index. The PR's CI and review see the commit's file list before anything tags.
- Defer 6 (tracked `Cargo.toml` symlinked to an untracked file): not folded. Contrived; no repo in the fleet does this.
- Dropped 7 (dry-run `--no-tag` wording): the panel confirmed the shipped text already draws the distinction.

### Bite checks (run 2026-12-19, `VISUAL=false EDITOR=false`)
- `--untracked-files=normal` removed: `refuses_an_untracked_lockfile_under_show_untracked_files_no` FAILED.
- `.chain(lang::SYNC_SIDE_EFFECT_NAMES.iter())` removed: `refuses_an_untracked_npm_side_effect_file` FAILED.
- `automatic: false` restored: `release_commit_with_two_manifest_types_uses_a_fixed_subject` FAILED ("Editor exited with error").
- All restored: `cargo test --bin bump` 448 passed, 0 failed.

### Open questions
None.

## PR review (CodeRabbit on PR #6): symlinked version file

### Design decisions
- `release::assert_staged_within` renamed `assert_staged_exactly`: it now also fails closed when `git::unstaged_files` (new, `git diff --name-only`) is non-empty after `stage_tracked`. A version file that is a symlink stages its unchanged link while the write lands in the target; the tree was tracked-clean before the write, so any leftover is a write that missed the index. Supersedes the audit's defer 6 ("contrived"): CodeRabbit showed the path, and the guard also covers the risk row "a future manifest writes a file not in `version_files()`". Test: `refuses_when_a_symlinked_version_file_leaves_its_write_unstaged`.

### Deviations
- The refusal fires after the manifest write, so the target file stays modified; the message names it and the `git checkout -- <path>` to restore it. Refusing before the write would need symlink detection per adapter.

### Tradeoffs
- Refuse vs stage the resolved target: refuse. Staging a symlink's target commits a file bump did not name, which is what `assert_staged_exactly` exists to stop.

### Bite check
- Unstaged check removed: the new test FAILED (the run continued past the commit site and died later with "Failed to parse Cargo.toml"). Restored: `otto ci` exit 0 (canonical TMPDIR).

### Open questions
None.

## PR review (CodeRabbit follow-up on PR #6): symlink with an untracked target

### Design decisions
- `release::release_blockers` now refuses any version-bearing root file that is a symlink (`symlink <name> -> <target>`), before anything is written. CodeRabbit showed the post-write `git diff` guard misses a symlink whose target is untracked. Supersedes the previous section's "refusal fires after the manifest write" deviation for the symlink case. `assert_staged_exactly`'s unstaged check stays as the second guard for any other write that misses the index. Refusal wording in `release.rs`, `main.rs`, `cli.rs`, README and plugin SKILL.md names the symlink case.
- Tests: `refuses_a_symlinked_version_file` (tracked and untracked target; nothing written, no commit), `assert_staged_exactly_refuses_an_unstaged_tracked_change` (the second guard on its own). Replaces `refuses_when_a_symlinked_version_file_leaves_its_write_unstaged`.

### Deviations
None.

### Tradeoffs
- Refuse vs follow the link: refuse. A symlinked manifest is rare and the release must not commit a file bump did not name.

### Bite check
- Symlink loop disabled: `refuses_a_symlinked_version_file` FAILED (tracked-target case fell through to the unstaged guard). Restored: `otto ci` exit 0 (canonical TMPDIR).

### Open questions
None.
