## sightjack update

Self-update sightjack to the latest release

### Synopsis

Self-update sightjack to the latest GitHub release.

Downloads the latest release, verifies the checksum, and replaces
the current binary. Use --check to only check for updates without
installing.

```
sightjack update [flags]
```

### Examples

```
  # Check for updates
  sightjack update --check

  # Update to the latest version
  sightjack update
```

### Options

```
  -C, --check[=true|false]   Check for updates without installing
  -h, --help[=true|false]    help for update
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

* [sightjack](sightjack.md)	 - SIREN-inspired issue architecture MCP data plane

