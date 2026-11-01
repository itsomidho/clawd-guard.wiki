A safety net for [Claude Code](https://claude.com/claude-code). Before Claude runs a shell command or writes a file, clawd-guard checks it. A risky call is either **blocked** or **put to you for approval**, with a one-line reason.

![clawd-guard through one real turn: a write to .env is blocked, then git checkout -- . over uncommitted work is put to the person, who declines; the band above the prompt shows each catch and counts them](https://raw.githubusercontent.com/itsomidho/clawd-guard/main/docs/guard.gif)

<sub>One real turn, recorded: Claude's Write to `.env` is blocked outright; `git checkout -- .` over an uncommitted edit asks first, and the person declines.</sub>

- **Shell:** `rm -rf` on `/`, home, the project or anything outside it · force-push to `main`/`master` · deleting a protected branch · `git reset --hard`, `git clean -f` or `git checkout -- .` while you have uncommitted changes · `DROP`, `TRUNCATE` and `DELETE` without `WHERE` · `chmod 777` · `curl … | sh` · `wp db reset`, `wp search-replace` without `--dry-run` · `docker compose down -v` and other volume deletes
- **Hidden commands:** what runs inside `bash -c "…"`, `eval`, `$(…)`, backticks and `xargs` is checked too, and `find -delete` counts as `rm -r` on the paths it searches.
- **Files:** `.env*`, private keys, `.netrc` and `.git/` are never written, by Claude's file tools or by a shell command (`> .env`, `>>`, `tee`, `cp`, `mv`, `touch`, `sed -i` and the like). Lockfiles ask first.
- **Secrets:** what Claude writes and what it commits (the staged diff) is scanned for AWS, GitHub, GitLab, Anthropic, OpenAI, Slack, Stripe, Google and npm keys, private keys and hard-coded passwords. The secret itself is never echoed back.
- **Feedback:** a toast when something is stopped, plus a band above the prompt, framed like [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar)'s section, with the last catch: a `BLOCKED` or `ASKED YOU` chip, why, what set it off (the command, or the tool), the rule, and the session's counts. Paths are shown in full (`~` for your home folder); when the line is too long, the middle of the path is cut so its file name stays.

It also covers subagents' calls.

## In this wiki

- [Installation](https://github.com/itsomidho/clawd-guard/wiki/Installation): install, update, uninstall, and install problems
- [Usage](https://github.com/itsomidho/clawd-guard/wiki/Usage): what it shows and how to use it
- [Settings](https://github.com/itsomidho/clawd-guard/wiki/Settings): every option
- [Troubleshooting](https://github.com/itsomidho/clawd-guard/wiki/Troubleshooting): when something does not look right
- [Development](https://github.com/itsomidho/clawd-guard/wiki/Development): tests, working copies and releases
- [Changelog](https://github.com/itsomidho/clawd-guard/wiki/Changelog): every release

## The clawd family

| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
