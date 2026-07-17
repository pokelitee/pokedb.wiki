# Configuration

PokéDB includes validated defaults and does not require a configuration file.
Configuration is selected in this order:

1. `--config path/to/config.json`;
2. the `POKEDB_CONFIG` environment variable;
3. packaged defaults.

Custom files are partial overrides:

```json
{
  "max_workers": 4,
  "output_root": "./generated"
}
```

| Setting | Default | Description |
| --- | --- | --- |
| `api_base_url` | `https://pokeapi.co/api/v2/` | PokéAPI base URL. |
| `timeout` | `15` | Request timeout in seconds. |
| `max_retries` | `3` | HTTP retry count. |
| `max_workers` | `10` | Parser worker threads. |
| `parser_cache_dir` | `./.cache/parser` | Cache directory, or `null`. |
| `cache_expires` | `3600` | Cache lifetime, or `null`. |
| `output_root` | `./.output` | Root for generation directories. |

Relative paths in a custom configuration file are resolved relative to that
file. Packaged defaults resolve relative paths against the current working
directory.

`--no-cache` disables persistent API caching for one run.

## Commands

```bash
# Latest generation
python -m pokedb --all

# One historical generation
python -m pokedb --all --gen 3

# Every generation
python -m pokedb --all --gen all
```
