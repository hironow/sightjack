## sightjack clean

Remove state directory (.siren/)

### Synopsis

Delete the .siren/ directory to reset to a clean state. Use 'sightjack init' to reinitialize.

```
sightjack clean [path] [flags]
```

### Examples

```
  # Clean current directory
  sightjack clean

  # Clean a specific project
  sightjack clean /path/to/project

  # Skip confirmation prompt
  sightjack clean --yes
```

### Options

```
  -h, --help[=true|false]   help for clean
      --yes[=true|false]    Skip confirmation prompt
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

