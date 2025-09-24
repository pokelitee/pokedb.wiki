> [\!NOTE]
> The latest generation's data is automatically updated weekly. This ensures you always have access to the most current information for the newest games.

> [\!WARNING]
> The initial datasets for **Generations 1 through 8** were generated on **September 24, 2025**. While they include all known historical changes up to that date, they are not automatically updated with the same frequency as the latest generation's data.

The `data` branch of the PokéDB repository serves as a free, public, and static JSON API. You can directly fetch the generated data in your applications without needing to run the collector yourself.

---

## Base URL

All API calls start with the following base URL:

`https://raw.githubusercontent.com/zhenga8533/pokedb/data/`

---

## Endpoints and Examples

### 1\. Generation Index

Provides metadata and summary lists for all data points within a specific generation.

- **URL Structure**: `gen<num>/index.json`
- **Example**: Get the index for Generation 9.
  ```
  https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen9/index.json
  ```

### 2\. Pokémon Details

Provides detailed information for a specific Pokémon, variant, transformation, or cosmetic form.

- **URL Structure**:
  - `gen<num>/pokemon/default/<pokemon-name>.json`
  - `gen<num>/pokemon/variant/<variant-name>.json`
  - `gen<num>/pokemon/transformation/<transformation-name>.json`
  - `gen<num>/pokemon/cosmetic/<cosmetic-name>.json`
- **Example**: Get the data for the default Charizard in Generation 1.
  ```
  https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen1/pokemon/default/charizard.json
  ```
- **Example**: Get the data for Alolan Raichu in Generation 7.
  ```
  https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen7/pokemon/variant/raichu-alola.json
  ```
- **Example**: Get the data for Mega Charizard X in Generation 6.
  ```
  https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen6/pokemon/transformation/charizard-mega-x.json
  ```

### 3\. Other Data Points

You can also fetch detailed information for abilities, items, and moves.

- **URL Structure**:
  - `gen<num>/ability/<ability-name>.json`
  - `gen<num>/item/<item-name>.json`
  - `gen<num>/move/<move-name>.json`
- **Example**: Get the data for the ability "Levitate" in Generation 3.
  ```
  https://raw.githubusercontent.com/zhenga8533/pokedb/data/gen3/ability/levitate.json
  ```

---

## JSON Data Structures

### Pokémon Structure

The Pokémon JSON files contain the most comprehensive data. The structure for a default Pokémon species is as follows:

```json
{
  "id": 6,
  "name": "charizard",
  "species": "charizard",
  "is_default": true,
  "types": ["fire", "flying"],
  "abilities": [
    { "name": "blaze", "is_hidden": false, "slot": 1 },
    { "name": "solar-power", "is_hidden": true, "slot": 3 }
  ],
  "stats": {
    "hp": 78,
    "attack": 84,
    "defense": 78,
    "special-attack": 109,
    "special-defense": 85,
    "speed": 100
  },
  "ev_yield": [{ "stat": "special-attack", "effort": 3 }],
  "height": 17,
  "weight": 905,
  "cries": {
    "latest": "url/to/cry.ogg",
    "legacy": "url/to/cry.ogg"
  },
  "sprites": {
    "front_default": "url/to/sprite.png",
    "versions": {
      // Sprites for the specific generation
    }
  },
  "base_experience": 240,
  "base_happiness": 70,
  "capture_rate": 45,
  "hatch_counter": 20,
  "gender_rate": 1,
  "has_gender_differences": false,
  "is_baby": false,
  "is_legendary": false,
  "is_mythical": false,
  "pokedex_numbers": {
    "national": 6,
    "kanto": 6
  },
  "color": "red",
  "shape": "upright",
  "egg_groups": ["monster", "dragon"],
  "flavor_text": {
    "red-blue": "Spits fire that is hot enough to melt boulders...",
    "yellow": "When expelling a blast of super hot fire..."
  },
  "genus": "Flame Pokémon",
  "generation": "generation-i",
  "evolution_chain": {
    // Nested evolution chain object
  },
  "held_items": {
    // Held items for the specific generation
  },
  "moves": {
    "level-up": [
      {
        "name": "growl",
        "level_learned_at": 1,
        "version_groups": ["red-blue", "yellow"]
      }
    ],
    "machine": [
      {
        "name": "mega-punch",
        "level_learned_at": 0,
        "version_groups": ["red-blue", "yellow"]
      }
    ]
  },
  "forms": ["charizard", "charizard-mega-x", "..."]
}
```

_Note: Pokémon forms will have a similar structure but omit fields that are exclusive to the default species (like `evolution_chain`, `egg_groups`, etc.)._

### Ability Structure

```json
{
  "id": 26,
  "name": "levitate",
  "source_url": "url/to/api/ability/26/",
  "is_main_series": true,
  "effect": {
    "ruby-sapphire": "Gives full immunity to all Ground-type moves.",
    "emerald": "Gives full immunity to all Ground-type moves."
  },
  "short_effect": "User is immune to Ground-type moves.",
  "flavor_text": {
    "ruby-sapphire": "...",
    "emerald": "..."
  }
}
```

### Item Structure

```json
{
  "id": 302,
  "name": "choice-scarf",
  "source_url": "url/to/api/item/302/",
  "cost": 4800,
  "fling_power": 10,
  "fling_effect": "choice",
  "attributes": ["holdable", "underground"],
  "category": "choice",
  "effect": "...",
  "short_effect": "...",
  "flavor_text": {
    "diamond-pearl": "...",
    "platinum": "..."
  },
  "sprite": "url/to/sprite.png"
}
```

### Move Structure

```json
{
  "id": 85,
  "name": "thunderbolt",
  "source_url": "url/to/api/move/85/",
  "accuracy": {
    "red-blue": 100,
    "yellow": 100
  },
  "power": {
    "red-blue": 95,
    "yellow": 95
  },
  "pp": {
    "red-blue": 15,
    "yellow": 15
  },
  "priority": 0,
  "damage_class": "special",
  "type": {
    "red-blue": "electric",
    "yellow": "electric"
  },
  "target": "selected-pokemon",
  "generation": "generation-i",
  "effect_chance": {
    "red-blue": 10,
    "yellow": 10
  },
  "effect": {
    "red-blue": "...",
    "yellow": "..."
  },
  "short_effect": {
    "red-blue": "...",
    "yellow": "..."
  },
  "flavor_text": {
    "red-blue": "...",
    "yellow": "..."
  },
  "stat_changes": [],
  "machine": "tm24",
  "metadata": {
    "ailment": "paralysis",
    "category": "damage+ailment",
    "ailment_chance": 10
    // ... other metadata
  }
}
```
