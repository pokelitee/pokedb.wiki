This guide provides all the necessary steps to run the `PokéDB` data collector on your local machine.

## Prerequisites

- Python 3.12 or higher

## Installation

1.  **Clone the Repository**
    First, clone the project from GitHub to your local machine:

    ```bash
    git clone [https://github.com/zhenga8533/pokedb.git](https://github.com/zhenga8533/pokedb.git)
    cd pokedb
    ```

2.  **Install Dependencies**
    The project uses several Python libraries, including `requests` and `BeautifulSoup`. Install them using the `requirements.txt` file:
    ```bash
    pip install -r requirements.txt
    ```

## Configuration (`config.json`)

The project's behavior can be customized via the `config.json` file in the root directory.

```json
{
  "api_base_url": "[https://pokeapi.co/api/v2/](https://pokeapi.co/api/v2/)",
  "timeout": 15,
  "max_retries": 3,
  "max_workers": 10,
  "output_dir_ability": "./output/gen{gen_num}/ability",
  "output_dir_item": "./output/gen{gen_num}/item",
  "output_dir_move": "./output/gen{gen_num}/move",
  "output_dir_pokemon": "./output/gen{gen_num}/pokemon/default",
  "output_dir_variant": "./output/gen{gen_num}/pokemon/variant",
  "output_dir_transformation": "./output/gen{gen_num}/pokemon/transformation",
  "output_dir_cosmetic": "./output/gen{gen_num}/pokemon/cosmetic"
}
```

- `api_base_url`: The base URL for the PokéAPI.
- `timeout`: The timeout in seconds for API and web scraping requests.
- `max_retries`: The number of times to retry a failed network request.
- `max_workers`: The number of concurrent threads to use for processing.
- `output_dir_*`: The template paths for the output directories. The `{gen_num}` placeholder is automatically replaced with the target generation number.

## Running the Collector

The script is executed via `main.py`.

- **Run all collectors for the latest generation:**

  ```bash
  python main.py --all
  ```

- **Run only specific collectors (e.g., Pokémon and Items):**

  ```bash
  python main.py pokemon item
  ```

- **Run for a specific, historical generation:**
  Use the `--gen` flag. If the specified generation is not the most recent one, the script will automatically scrape Pokémon DB for historical changes to ensure the data is accurate for that generation.

  ```bash
  # Get data accurate for Generation 3
  python main.py --all --gen 3
  ```
