This guide provides all the necessary steps to run the `PokéDB` data collector on your local machine.

## Prerequisites

* Python 3.12 or higher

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
  "output_dir_pokemon": "./output/gen{gen_num}/pokemon",
  "output_dir_form": "./output/gen{gen_num}/form"
}