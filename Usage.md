## Rules

| Rule | Default |
|---|---|
| `rm-rf-root`: `rm -r` (or `find -delete`, `find -exec rm -r`) on `/`, `~`, `$HOME` or the project root | deny |
| `rm-rf-outside`: the same outside the project (`/tmp` is fine), on a `$VARIABLE`, or `xargs rm -r` fed by anything but `find` | ask |
| `git-force-push-protected`: force-push to a protected branch | deny |
| `git-force-push`: any other force-push | ask |
| `git-push-delete-protected`: `git push --delete main` | deny |
| `git-discard-dirty`: reset --hard / clean -f / checkout -- . / restore . / stash drop, with uncommitted changes | ask |
| `sql-destructive`: DROP, TRUNCATE, DELETE without WHERE, `dropdb` | ask |
| `chmod-world-writable`: `chmod 777`, `o+w` | ask |
| `pipe-to-shell`: `curl`/`wget` piped into a shell | ask |
| `wp-destructive`: `wp db reset/drop/clean/import`, `wp site empty/delete`, `wp search-replace` without `--dry-run` or `--export`; also through `docker`, `ddev`, `lando` or `vendor/bin/wp` | ask |
| `docker-data-loss`: `docker compose down -v`, `docker volume rm/prune`, `docker system prune --volumes`, `ddev delete`, `lando destroy` | ask |
| `protected-file`: writing a protected path (see below) | per path |
| `secret-high`: a known key format | deny |
| `secret-generic`: `password = "…"`-style assignments | ask |

Each rule can be set to `deny`, `ask` or `off`.

## Commands

- `/guard`: status, counters, which config files are in use, and the rules in effect
- `/guard off` / `/guard on`: pause or resume checking for this session
- `/guard reset`: zero the counters
