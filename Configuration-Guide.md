The `config.json` file is the central place for configuring the behavior of the PokéAPI Parser. It allows you to adjust API settings, performance, and output locations without modifying the source code.

```json
{
  "api_base_url": "https://pokeapi.co/api/v2/",
  "timeout": 15,
  "max_retries": 3,
  "max_workers": 10,
  "output_dir_ability": "./output/gen{gen_num}/ability",
  "output_dir_item": "./output/gen{gen_num}/item",
  "output_dir_move": "./output/gen{gen_num}/move",
  "output_dir_pokemon": "./output/gen{gen_num}/pokemon",
  "output_dir_form": "./output/gen{gen_num}/form"
}
```

-----

## API Settings

These settings control how the application interacts with the PokéAPI.

  * **`api_base_url`**: The base URL for all PokéAPI v2 requests.
  * **`timeout`**: The maximum number of seconds the `ApiClient` will wait for a response from the API before timing out.
  * **`max_retries`**: The number of times the `ApiClient` will retry a failed API request, which is useful for handling temporary network or server issues.

-----

## Performance Settings

This setting adjusts the concurrency of the parser.

  * **`max_workers`**: The number of concurrent threads to use for fetching data from the API. Increasing this number can speed up the parsing process, but be mindful of rate limits and your machine's capabilities.

-----

## Output Directories

These settings define where the generated JSON files will be saved.

  * **`output_dir_*`**: Each key (e.g., `output_dir_ability`, `output_dir_pokemon`) specifies the destination folder for that data type.
  * **`{gen_num}` Placeholder**: The `{gen_num}` string in the path is a placeholder. The main script dynamically replaces it with the target generation number (e.g., `gen9`) before saving the files. This keeps the data for each generation organized.