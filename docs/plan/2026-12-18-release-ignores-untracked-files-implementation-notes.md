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
