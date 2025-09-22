The PokéAPI Parser is designed with a modular and extensible architecture. This allows for clear separation of concerns, making the project easier to maintain and expand. The core components of the architecture are the **Main Application (`main.py`)**, the **API Client**, the **Base Parser**, and the individual **Parsers**.

## Architectural Flow

The application follows a straightforward data processing pipeline:

1.  **Initialization**: The `main.py` script starts by parsing command-line arguments and loading the settings from `config.json`.
2.  **Data Gathering**: It then initializes the `ApiClient` and gathers essential preliminary data, such as generation and version group information.
3.  **Parser Execution**: Based on the command-line arguments, it instantiates the requested parsers (e.g., `PokemonParser`, `MoveParser`).
4.  **Concurrent Processing**: Each parser, using the `ApiClient`, fetches a master list of its data type (e.g., all moves) and then processes each item concurrently using a thread pool.
5.  **Data Cleaning & Structuring**: The `process` method within each parser fetches detailed data, cleans it, and structures it into a predefined dictionary format.
6.  **File Output**: The structured data for each item is saved as a separate JSON file in the appropriate output directory.
7.  **Summary Generation**: Upon completion, a top-level `index.json` file is created, containing a summary of all the data that was processed.

## Core Components

### 1. Main Application (`main.py`)

This is the central entry point of the project. Its primary responsibilities are:
* **Parsing Command-Line Arguments**: Determines which parsers to run and for which Pokémon generation.
* **Configuration Management**: Loads the `config.json` file and prepares the final configuration for the parsers.
* **Orchestration**: Initializes the `ApiClient` and orchestrates the execution of the selected parsers.
* **Directory Management**: Cleans up old output directories before running a new parsing session.
* **Index File Generation**: Creates the final `index.json` file that summarizes the parsed data.

### 2. API Client (`src/pokeapi_parser/api_client.py`)

The `ApiClient` is a dedicated class responsible for all communication with the PokéAPI.
* **Request Handling**: It uses the `requests` library to perform GET requests.
* **Retry Logic**: It is configured to automatically retry failed requests (e.g., due to server errors), which adds robustness to the data fetching process.
* **Memoization (Caching)**: It maintains an in-memory cache of API responses. This prevents redundant requests for the same URL within a single run, improving efficiency.

### 3. Base Parser (`src/pokeapi_parser/parsers/base.py`)

The `BaseParser` is an abstract base class that defines a common structure and shared functionality for all individual parsers.
* **Abstract Method**: It defines an abstract `process` method, which must be implemented by each subclass. This method contains the logic for processing a single data item.
* **Concurrent Execution**: The `run` method in the `BaseParser` handles the logic for fetching the master list of items and processing them concurrently using a `ThreadPoolExecutor`. This is where the multithreading logic is managed.

### 4. Individual Parsers (`src/pokeapi_parser/parsers/`)

Each parser (e.g., `PokemonParser`, `ItemParser`) inherits from the `BaseParser` and is responsible for a specific type of data.
* **Endpoint-specific Logic**: They contain the unique logic required to fetch, parse, and clean the data from their specific API endpoints.
* **Data Transformation**: They transform the raw API response into a more structured and useful format, such as cherry-picking English-language entries for text fields and structuring nested data.