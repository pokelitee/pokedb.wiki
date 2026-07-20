# Generation Semantics

Each `genN` directory is a cumulative catalog: it contains resources introduced
by or before Generation N. Inclusion does not mean that a resource is obtainable
in every game in that generation.

## Version groups

`metadata.version_groups` lists the PokéAPI version groups assigned to the
generation. Versioned fields are keyed by these identifiers. Evolution details
include the target `version_groups` for which a reconstructed condition was
selected and `introduced_in_version_group` for its source condition.

When PokéAPI supplies a historical change, PokéDB selects the latest applicable
structured value for each target version group. It does not parse secondary HTML
sources.

## Historical mechanics

- Generation 1 uses the original combined `special` stat.
- Abilities are empty before Generation 3.
- `ev_yield` is `null` before Generation 3 because those games used Stat
  Experience rather than modern EV yields.
- Pre-Generation 4 move damage class is derived from move type.
- Historical sprites contain only assets exposed for the target generation.
- `cries` resolves to the `legacy` or `latest` recording for the target
  generation; PokéAPI versions cries directly, so this is a real
  per-generation value rather than a backfill.
- PokéAPI keeps no per-generation history for some scalar fields: move
  `priority`, `target`, `metadata`, and `stat_changes`; item `cost`,
  `fling_power`, `fling_effect`, `attributes`, `category`, `effect`,
  `short_effect`, and `sprite`; and Pokémon `base_experience`,
  `base_happiness`, `capture_rate`, `hatch_counter`, `gender_rate`,
  `egg_groups`, `growth_rate`, and `forms_switchable`. Historical output
  backfills these with the current PokéAPI value and lists them in each
  record's `unverified_historical_fields` array instead of nulling them out,
  so a best-effort value is available but still distinguishable from a
  verified one.

## Evolution history

Evolution conditions are reconstructed per target version group. Obsolete
methods are not retained when a later applicable method replaces them. For
example, Generation 9 Glaceon uses an Ice Stone rather than a Sinnoh Ice Rock.

If a later baby species becomes the PokéAPI chain root, it is removed from older
generation output and the historical descendant is promoted. When this produces
multiple roots, each Pokémon receives the root containing its own species.

## Coverage limits

PokéAPI does not expose exact history for every scalar, item, or
same-generation game difference. Where PokéDB can flag the gap (see
`unverified_historical_fields` above), it backfills a best-effort current
value instead of discarding the field; where it cannot resolve a field at all
for a generation, it is recorded as `null` rather than making an unsupported
inference.

Item catalogs are reference-complete rather than historically exhaustive. See
[Data Model](Data-Model#items) for details.
