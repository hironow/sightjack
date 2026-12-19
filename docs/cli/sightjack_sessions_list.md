## sightjack sessions list

List recorded coding sessions

```
sightjack sessions list [flags]
```

### Options

```
  -h, --help[=true|false]   help for list
      --limit int           Max results (default 20)
      --path string         Repository root path
      --status string       Filter by status (running, completed, failed, abandoned)
```

### Options inherited from parent commands

```
  -c, --config string           Config file path (default ".siren/config.yaml")
  -n, --dry-run[=true|false]    Generate prompts without executing Claude
  -l, --lang string             Language override (ja/en)
      --no-color[=true|false]   Disable colored output (respects NO_COLOR env)
  -o, --output string           Output format: text, json (default "text")
  -q, --quiet[=true|false]      Suppress all stderr output
  -v, --verbose[=true|false]    Verbose logging
```

### SEE ALSO

* [sightjack sessions](sightjack_sessions.md)	 - Manage AI coding sessions

