The parser generates data in a structured JSON format. The output is organized into a main `index.json` file that provides a summary of all parsed data, and individual JSON files for each item within specific categories (Pokémon, forms, moves, items, and abilities).

-----

## Top-Level `index.json`

This file is the main entry point to the entire dataset for a specific generation. It contains metadata about the dataset and a summary list for each parsed category.

```json
{
  "metadata": {
    "generation": 9,
    "createdAt": "2023-10-27T18:00:00.000Z",
    "counts": {
      "pokemon": 1025,
      "form": 1395,
      "ability": 307,
      "item": 1606,
      "move": 918
    }
  },
  "pokemon": [
    {
      "name": "bulbasaur",
      "id": 1,
      "types": ["grass", "poison"],
      "sprite": "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png"
    }
  ],
  "form": [
    {
      "name": "venusaur-mega",
      "id": 10033,
      "types": ["grass", "poison"],
      "sprite": "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/10033.png"
    }
  ],
  "ability": [ /* ...summary for abilities... */ ],
  "item": [ /* ...summary for items... */ ],
  "move": [ /* ...summary for moves... */ ]
}
```

  * `metadata`: Contains high-level information about when the data was generated and the total counts for each category.
  * `pokemon`, `form`, `ability`, `item`, `move`: Each key holds an array of summary objects for that category, providing quick access to essential information like name, ID, and sprite.

-----

## Individual Data Files

Each Pokémon, form, move, item, and ability gets its own detailed JSON file. Below are examples of the data structure for each.

### Pokémon (`/pokemon/{pokemon_name}.json`)

Contains comprehensive data for a single Pokémon species.

```json
{
  "id": 1,
  "name": "bulbasaur",
  "species": "bulbasaur",
  "is_default": true,
  "types": ["grass", "poison"],
  "abilities": [
    {"name": "overgrow", "is_hidden": false, "slot": 1},
    {"name": "chlorophyll", "is_hidden": true, "slot": 3}
  ],
  "stats": {
    "hp": 45, "attack": 49, "defense": 49,
    "special-attack": 65, "special-defense": 65, "speed": 45
  },
  "pokedex_numbers": {"national": 1, "kanto": 1},
  "evolution_chain": { /* ...evolution data... */ },
  "moves": {
    "level-up": [
      {"name": "tackle", "level_learned_at": 1}
    ],
    "machine": [ /* ...TM/HM moves... */ ]
  },
  "sprites": {
    "front_default": "...",
    "official-artwork_front_default": "..."
  }
}
```

### Form (`/form/{form_name}.json`)

Contains data for a specific Pokémon form or variety (e.g., Mega Evolutions, Alolan forms). The structure is very similar to the Pokémon structure but excludes species-specific data like evolution chains and Pokedex numbers.

### Move (`/move/{move_name}.json`)

```json
{
  "id": 52,
  "name": "ember",
  "accuracy": 100,
  "power": 40,
  "pp": 25,
  "damage_class": "special",
  "type": "fire",
  "effect": "Inflicts regular damage. Has a 10% chance to burn the target.",
  "short_effect": "Has a 10% chance to burn the target.",
  "learned_by_pokemon": ["charmander", "cyndaquil", /* ... */]
}
```

### Item (`/item/{item_name}.json`)

```json
{
  "id": 4,
  "name": "poke-ball",
  "cost": 200,
  "attributes": ["countable", "consumable", "usable-in-battle"],
  "category": "standard-balls",
  "effect": "Used to catch wild Pokémon.",
  "short_effect": "Tries to catch a wild Pokémon.",
  "sprite": "..."
}
```

### Ability (`/ability/{ability_name}.json`)

```json
{
  "id": 65,
  "name": "overgrow",
  "is_main_series": true,
  "generation": "generation-iii",
  "effect": "When this Pokémon has 1/3 or less of its maximum HP, its Grass-type moves inflict 1.5× as much damage.",
  "short_effect": "Strengthens Grass-type moves when the Pokémon's HP is low.",
  "pokemon": [
    {"name": "bulbasaur", "is_hidden": false, "slot": 1},
    {"name": "chikorita", "is_hidden": false, "slot": 1}
  ]
}
```