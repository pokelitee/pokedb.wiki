# API Documentation

PokéDB's `data` branch is a static JSON API. No authentication is required.

## Base URL

```text
https://raw.githubusercontent.com/zhenga8533/pokedb/data
```

Replace `N` with a generation number from 1 through the latest generated
generation.

| Resource | Path |
| --- | --- |
| Generation index | `/genN/index.json` |
| Ability | `/genN/ability/{name}.json` |
| Item | `/genN/item/{name}.json` |
| Move | `/genN/move/{name}.json` |
| Default Pokémon | `/genN/pokemon/default/{name}.json` |
| Regional or other variant | `/genN/pokemon/variant/{name}.json` |
| Battle transformation | `/genN/pokemon/transformation/{name}.json` |
| Cosmetic form | `/genN/pokemon/cosmetic/{name}.json` |

Names are canonical PokéAPI identifiers such as `mr-mime`, `scarlet-violet`,
and `special-attack`.

## Discovering resources

Always begin with the generation index rather than guessing filenames:

```text
https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen9/index.json
```

The index contains:

```json
{
  "metadata": {
    "schema_version": 4,
    "source": "pokeapi",
    "api_base_url": "https://pokeapi.co/api/v2/",
    "is_historical": false,
    "generation": 9,
    "version_groups": ["scarlet-violet"],
    "created_at": "2026-01-01T00:00:00+00:00",
    "counts": {}
  },
  "ability": [],
  "move": [],
  "pokemon": [],
  "variant": [],
  "transformation": [],
  "cosmetic": [],
  "item": []
}
```

The abbreviated example shows types and stable keys; actual arrays and counts
contain the complete generated summaries.

## Examples

Pikachu in Generation 9 is available at:

```text
https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen9/pokemon/default/pikachu.json
```

```python
import requests

base_url = "https://raw.githubusercontent.com/zhenga8533/pokedb/data"
index = requests.get(f"{base_url}/gen9/index.json", timeout=30).json()

for summary in index["pokemon"]:
    name = summary["name"]
    pokemon = requests.get(
        f"{base_url}/gen9/pokemon/default/{name}.json",
        timeout=30,
    ).json()
```

```javascript
const baseUrl = "https://raw.githubusercontent.com/zhenga8533/pokedb/data";
const index = await fetch(`${baseUrl}/gen9/index.json`).then((response) =>
  response.json(),
);
const glaceon = await fetch(
  `${baseUrl}/gen9/pokemon/default/glaceon.json`,
).then((response) => response.json());
```

## Compatibility

Check `metadata.schema_version` before consuming a generation. Schema versions
1 through 3 are not compatible with schema version 4.

See [Data Model](Data-Model) and [Generation Semantics](Generation-Semantics)
for field behavior and historical limitations.
