# Data Model

Schema version 3 uses one generation index plus one JSON file per resource.
Structural fields use `snake_case`; identifiers originating in PokéAPI remain
kebab-case.

## Generation index

`genN/index.json` contains:

- `metadata`: schema, source, generation, version groups, creation time, and
  resource counts;
- `ability`, `item`, and `move`: resource summaries;
- `pokemon`, `variant`, `transformation`, and `cosmetic`: Pokémon summaries.

Every resource key is always present. Its count must exactly match both the
summary array and files in the corresponding directory.

## Common resource fields

Every resource file contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | integer | Positive PokéAPI identifier. |
| `name` | string | Canonical resource identifier and filename. |
| `source_url` | string | Structured PokéAPI endpoint used to build the record. |

## Abilities

Ability files include their introduction generation, main-series flag, flavor
text, and version-group maps for `effect` and `short_effect`. Those maps contain
every version group in the target generation, with string or `null` values.

Abilities are empty for Generations 1 and 2 because the mechanic did not exist.

## Moves

Generation-versioned move fields include `accuracy`, `power`, `pp`, `type`,
`effect_chance`, `effect`, and `short_effect`. Each is an object keyed by the
target generation's version groups.

The `machine` field references an item identifier when the move has a TM or HM
in the target generation. Pre-Generation 4 physical/special classification is
derived from the reconstructed move type.

## Items

Item files contain price, fling information, attributes, category, text, and
sprite fields where supported. Historical current-only fields are `null`.

PokéAPI's item game indices are not a complete introduction history. The item
catalog combines game-index evidence with items referenced by machines, held
items, and evolution conditions. This guarantees that generated references
resolve, but it does not enumerate every unreferenced historical item.

## Pokémon

All Pokémon categories share stable core fields for identity, types, abilities,
stats, EV yield, dimensions, media, held items, and moves. Default species also
carry species-level fields such as breeding data, Pokédex numbers, flavor text,
and evolution chains.

Pokémon are separated into:

- `default`: the primary variety for a species;
- `variant`: regional and other persistent varieties;
- `transformation`: temporary battle forms such as Mega Evolutions;
- `cosmetic`: forms without gameplay-stat differences.

### Evolution chains

Each node has `species_name` and `evolves_to`. Evolution edges add:

- `availability`: `available` or `unavailable`;
- `evolution_details`: applicable structured conditions;
- nested `evolves_to` entries.

An available edge always has at least one condition. An unavailable edge means
both species existed, but PokéAPI has no applicable method for the target
generation. Future baby species are removed from historical roots, and empty
special relationships such as Phione and Manaphy are not labeled as evolutions.

## Null and collection semantics

- `null`: unavailable, inapplicable, current-only in a historical output, or not
  versioned by PokéAPI;
- `[]` or `{}`: the field applies but has no entries.

Generated data does not use empty strings as missing values.
