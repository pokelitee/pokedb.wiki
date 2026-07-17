# PokéDB

PokéDB generates validated, generation-aware Pokémon JSON using structured
[PokéAPI](https://pokeapi.co/) data as its sole runtime source.

The generated corpus is published on the repository's
[`data` branch](https://github.com/zhenga8533/pokedb/tree/data) and can be used
directly as a static HTTP API.

## Documentation

- [API Documentation](API-Documentation)
- [Data Model](Data-Model)
- [Generation Semantics](Generation-Semantics)
- [Configuration](Configuration)

## Current contract

The current output contract is schema version 3. It provides stable index keys,
generation metadata, explicit historical unknowns, generation-aware evolution
conditions, and cross-resource integrity validation.

Source code and issue tracking are available in the
[main repository](https://github.com/zhenga8533/pokedb).
