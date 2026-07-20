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

`priority`, `target`, `metadata`, and `stat_changes` have no per-generation
history in PokéAPI. Historical output backfills them with the current PokéAPI
value and lists them in `unverified_historical_fields` rather than discarding
them.

## Items

Item files contain price, fling information, attributes, category, text, and
sprite fields where supported. PokéAPI keeps no per-generation history for
these fields, so historical output backfills them with the current PokéAPI
value and lists them in `unverified_historical_fields` instead of discarding
them.

PokéAPI's item game indices are not a complete introduction history. The item
catalog combines game-index evidence with items referenced by machines, held
items, and evolution conditions. This guarantees that generated references
resolve, but it does not enumerate every unreferenced historical item.

## Pokémon

All Pokémon categories share stable core fields for identity, types, abilities,
stats, EV yield, dimensions, media, held items, and moves. Default species also
carry species-level fields such as breeding data, Pokédex numbers, flavor text,
and evolution chains.

`cries` resolves to the `legacy` (Generations 1-5) or `latest` (Generation 6+)
recording for the target generation, because PokéAPI versions cries directly
rather than exposing only a current value.

`base_experience` and default-species-only fields such as `base_happiness`,
`capture_rate`, `hatch_counter`, `gender_rate`, `egg_groups`, `growth_rate`,
and `forms_switchable` have no per-generation history in PokéAPI. Historical
output backfills them with the current PokéAPI value and lists them in
`unverified_historical_fields` rather than discarding them. (Fields that
genuinely did not exist before Generation 2, such as friendship and breeding,
remain `null` for Generation 1 regardless.)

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

- `null`: unavailable, inapplicable, or not versioned by PokéAPI at all for
  that generation;
- `[]` or `{}`: the field applies but has no entries.

Generated data does not use empty strings as missing values.

## Unverified historical fields

Move, item, and Pokémon records include an `unverified_historical_fields`
array. It is empty for the latest generation. For historical generations, it
names fields whose value PokéAPI does not track per-generation history for;
PokéDB backfills those fields with the current PokéAPI value instead of
discarding them, and this array is how consumers tell a backfilled value
apart from one verified for that generation. See
[Generation Semantics](Generation-Semantics#historical-mechanics) for the
full list of affected fields per resource.
