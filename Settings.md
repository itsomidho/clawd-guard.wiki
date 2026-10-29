Settings are read on every check, so an edit applies at once. Files are read in this order, and later ones win:

1. the built-in defaults
2. `~/.claude/clawd-guard.json` (yours, for every project)
3. `<project>/.claude/clawd-guard.json` (the project's; commit it to share it with your team)

```json
{
  "rules": { "sql-destructive": "deny", "chmod-world-writable": "off" },
  "protectedBranches": ["main", "develop"],
  "protect": [
    { "pattern": "config/secrets/**", "action": "deny" },
    { "pattern": "composer.lock", "action": "off" }
  ],
  "allowPaths": [".env.testing"],
  "rmAllowPaths": ["/var/www/cache/**"]
}
```

- `rules`: merged per rule.
- `protect`: an entry with the same `pattern` replaces the default, so `"off"` lifts it. A pattern with no `/` matches the file name in any folder, and one with a `/` matches from the project root. `*`, `**` and `?` work.
- `allowPaths`, `rmAllowPaths`: added to the defaults.
- `protectedBranches`: replaces the default list (`main`, `master`, `production`, `release`).

**A false alarm on a secret?** Put `guard:allow` in a comment on that line.
