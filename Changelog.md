Every release of clawd-guard, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-guard/releases).

## v0.2.7 · 2026-10-29

- Shell writes to protected files are judged as Claude's Write tool is: redirections (> .env, >>, 2>, &>, with or without a space) and commands that write files (tee, cp, mv, install, ln, touch, truncate, dd of=, sed -i, perl -i). Reading a protected file, /dev/null, and > inside quoted text still pass.
- The toast says BLOCKED or ASKED YOU, as the band does, without the shield emoji; /guard's messages drop it too.
- plugin.json names the homepage, repository and keywords.

## v0.2.6 · 2026-10-28

- The band shows the verdict as a chip in place of the shield emoji, in the family frame.
- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.2.5 · 2026-10-26

- **Less repetition in the band:** for a blocked or asked file, the second row names only the tool (`Write`, `Edit`); the path is already in the first row. Commands are shown as before.

**Full Changelog**: https://github.com/itsomidho/clawd-guard/compare/v0.2.4...v0.2.5

## v0.2.4 · 2026-10-26

- **Variables set in the same line are read:** `T=/tmp/x; rm -rf $T` is judged by `/tmp/x` and passes; `T=/etc/x; rm -rf $T` asks and names `/etc/x (from $T)`. When guard can't read the value (`$(…)`, or set elsewhere), the message says so: "guard can't tell what $T holds, so it may delete anything".
- **The band says more:** two rows. First, **Blocked:** or **Asked you:** with the reason. Second, what set it off (the command, or the tool and file), the rule, and this session's counts.
- Dismiss is counted at its drawn width, so the band no longer runs one column over.

**Full Changelog**: https://github.com/itsomidho/clawd-guard/compare/v0.2.3...v0.2.4

## v0.2.3 · 2026-10-26

- **Framed band:** the band above the prompt has a round, dim border, like clawd-statusbar's section and clawd-logs' band.
- **The path keeps its room:** the space for the last block is worked out from the counters' real width, so the frame does not cost the path its folder.

**Full Changelog**: https://github.com/itsomidho/clawd-guard/compare/v0.2.2...v0.2.3

## v0.2.2 · 2026-10-26

- **More room for the path:** the band leaves out a protected file's pattern, like `(.env.*)`; `/guard` still shows it.
- **Folder and file name first:** a shortened path keeps its folder and file name before its start: `~/…/config/.env.production` on a 90-column screen.

## v0.2.1 · 2026-10-26

- **Full paths:** blocked files, secrets and `rm -r` outside the project now name the full path, with `~` for your home folder, instead of a project-relative path, a bare file name or the argument as typed (`rm -rf ../other` → `/work/other`).
- **The file name stays visible:** when the band's line is too long, the path is cut from the middle, not at the end.

**Full Changelog**: https://github.com/itsomidho/clawd-guard/compare/v0.2.0...v0.2.1

## v0.2.0 · 2026-10-22

- **Hidden commands are checked:** what runs inside `bash -c "…"`, `sh -c`, `eval`, `$(…)`, backticks and `xargs` gets the same checks as a plain command.
- **`find -delete`** and **`find -exec rm -r`** count as `rm -r` on the paths find searches; `xargs rm -r` is checked against find's paths, or asks when its input comes from anywhere else.
- **New rule `wp-destructive`** (ask): `wp db reset/drop/clean/import`, `wp site empty/delete`, and `wp search-replace` without `--dry-run` or `--export`, also when run through docker, ddev, lando or `vendor/bin/wp`.
- **New rule `docker-data-loss`** (ask): `docker compose down -v`, `docker volume rm/prune`, `docker system prune --volumes`, `ddev delete`, `lando destroy`.
- Messages now say `rm -rf` when the command had `-f`.

## v0.1.0 · 2026-10-18

- First release: a safety net that checks each shell command and file write before Claude runs it; a risky call is **blocked** or **put to you for approval**, with a one-line reason.
- **Shell:** `rm -rf` on `/`, home, the project or outside it, force-push to `main`/`master`, deleting a protected branch, `git reset --hard` / `git clean -f` / `git checkout -- .` over uncommitted work, `DROP`, `TRUNCATE`, `DELETE` without `WHERE`, `chmod 777`, `curl … | sh`.
- **Files:** `.env*`, private keys, `.netrc` and `.git/` are never written; lockfiles ask first.
- **Secrets:** what Claude writes and commits is scanned for common API keys, private keys and hard-coded passwords, without echoing the secret back.
- A toast when something is stopped, and a band above the prompt with the session's counters. Subagents' calls are covered too.
- Rules can be tuned per user or per project; `/guard` shows what's in effect.
