The project is designed to be extensible, allowing new parsers to be added for any PokéAPI endpoint. If you want to collect data for a new category (e.g., "Berries" or "Natures"), you can create a new parser by following these steps.

All parsers inherit from the `BaseParser` class, which provides the core functionality for concurrent data processing.

-----

## Steps to Create a New Parser

### 1\. Create the Parser File

Create a new Python file in the `src/pokeapi_parser/parsers/` directory. The file should be named after the data you are parsing (e.g., `nature.py`).

### 2\. Define the Parser Class

Inside the new file, create a class that inherits from `BaseParser`.

```python
from .base import BaseParser

class NatureParser(BaseParser):
    """A parser for Pokémon natures."""
    # ... implementation ...
```

### 3\. Initialize the Class

In the `__init__` method, you must call the parent constructor and set three essential class attributes:

  * `self.item_name`: A string for display purposes (e.g., "Nature").
  * `self.api_endpoint`: The name of the API endpoint from the PokéAPI (e.g., "nature").
  * `self.output_dir_key`: The key from `config.json` that specifies the output directory for this parser's data.

**Example:**

```python
# src/pokeapi_parser/parsers/nature.py

class NatureParser(BaseParser):
    def __init__(self, config, api_client, generation_version_groups, target_gen, generation_dex_map=None):
        super().__init__(config, api_client, generation_version_groups, target_gen, generation_dex_map)
        self.item_name = "Nature"
        self.api_endpoint = "nature"
        self.output_dir_key = "output_dir_nature" # You'll need to add this to config.json
```

### 4\. Implement the `process` Method

This is the core method where you define the logic for processing a single item from the API. The `BaseParser`'s `run` method will call this for each item concurrently.

This method should:

1.  Fetch the detailed data for an item using `self.api_client.get()`.
2.  Clean and structure the data into a dictionary (`cleaned_data`).
3.  Save the `cleaned_data` to a JSON file.
4.  Return a summary dictionary that will be included in the top-level `index.json`.

**Example:**

```python
# Continuing in src/pokeapi_parser/parsers/nature.py
import json
import os

# ... (imports and class definition)

    def process(self, item_ref):
        try:
            # 1. Fetch detailed data
            data = self.api_client.get(item_ref["url"])

            # 2. Clean and structure the data
            cleaned_data = {
                "id": data["id"],
                "name": data["name"],
                "decreased_stat": data.get("decreased_stat", {}).get("name"),
                "increased_stat": data.get("increased_stat", {}).get("name"),
                "likes_flavor": data.get("likes_flavor", {}).get("name"),
                "hates_flavor": data.get("hates_flavor", {}).get("name"),
            }

            # 3. Save to a JSON file
            output_path = self.config[self.output_dir_key]
            os.makedirs(output_path, exist_ok=True)
            file_path = os.path.join(output_path, f"{cleaned_data['name']}.json")
            with open(file_path, "w", encoding="utf-8") as f:
                json.dump(cleaned_data, f, indent=4, ensure_ascii=False)

            # 4. Return the summary
            return {
                "name": cleaned_data["name"],
                "id": cleaned_data["id"]
            }
        except Exception as e:
            return f"Parsing failed for {item_ref['name']}: {e}"

```

### 5\. Update `config.json`

Add a new `output_dir_*` key to your `config.json` file for the new parser.

```json
{
  // ... other settings
  "output_dir_form": "./output/gen{gen_num}/form",
  "output_dir_nature": "./output/gen{gen_num}/nature" // Add this line
}
```

### 6\. Integrate into `main.py`

Finally, import your new parser in `main.py` and add it to the `parser_classes` dictionary.

```python
# main.py
from src.pokeapi_parser.parsers.ability import AbilityParser
from src.pokeapi_parser.parsers.item import ItemParser
from src.pokeapi_parser.parsers.move import MoveParser
from src.pokeapi_parser.parsers.nature import NatureParser # 1. Import it

# ...

def run_parsers(...):
    all_summaries = {}
    parser_classes = {
        "ability": AbilityParser,
        "move": MoveParser,
        "item": ItemParser,
        "nature": NatureParser, # 2. Add it here
    }
    # ... rest of the function
```

Your new parser is now fully integrated and can be run from the command line (e.g., `python main.py nature`).