# computer-use-linux — audited fork

This is an **audited fork** of [agent-sh/computer-use-linux](https://github.com/agent-sh/computer-use-linux).
Upstream code is used only after review; the binaries are built and attested by
this repo's own CI (`.github/workflows/release.yml`). Upstream releases, npm
packages and crates are never used.

## Trust model

- `AUDITED_UPSTREAM` holds the full SHA of the last upstream commit that was reviewed.
- `release.yml` refuses to build unless `src/`, `Cargo.toml`, `Cargo.lock`, `.cargo/` and
  `gnome-shell-extension/` are byte-identical to that SHA.
- Release tags are `v<upstream-version>-andy.<n>`; they must match `release=` in the launcher.
- The plugin launcher (`plugins/computer-use-linux/bin/computer-use-linux`) downloads only
  from this repo's releases and runs a binary only after `gh attestation verify` passes
  (signer workflow + tag pinned). It fails closed.
- Repo protections: `main` no deletion / no force-push; `v*` tags no delete / no move;
  immutable releases; Actions limited to GitHub-owned, SHA-pinned.

## Upgrade procedure

1. `git fetch upstream` (the `upstream` remote has its push URL disabled).
2. Review `git diff $(cat AUDITED_UPSTREAM) upstream/main`, with the focus on `src/`,
   `Cargo.lock` (new crates and sources) and `gnome-shell-extension/`. Do a security review
   (network access, process spawning, file writes, privilege changes, persistence), and get
   a second independent review for non-trivial diffs.
3. Merge only after review: `git merge upstream/main` (no squash, no rebase of history).
4. Write the new upstream SHA into `AUDITED_UPSTREAM`.
5. Bump the version in three places: `release=` in the launcher,
   `plugins/computer-use-linux/.claude-plugin/plugin.json` `version`, and
   `.claude-plugin/marketplace.json` `plugins[0].version`.
6. Re-pin anything in `release.yml` deliberately (Rust toolchain, action SHAs); never move
   to a release younger than two weeks.
7. Push `main`, then push the tag `v<upstream-version>-andy.<n>`. Check that the workflow passed
   and that `gh attestation verify` succeeds on the release assets.

## Never

- Never click GitHub's "Sync fork". Upstream changes enter only through the reviewed merge
  above.
- Never set `COMPUTER_USE_LINUX_ENABLE_SHELL`.
- Never install or download upstream release binaries, the npm package or the crate.
- Never weaken the audit gate in `release.yml` or the attestation check in the launcher.
- Never force-push `main` or move a release tag; a fix goes out as a new `-andy.<n+1>`.

## Maintenance records

Install state and change history live in Andy's maintenance repo under
`~/claude/claude-code/` (`state.md`, `log.md`).
