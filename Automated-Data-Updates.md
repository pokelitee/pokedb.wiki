To ensure the dataset remains current, this project includes a GitHub Actions workflow that automates the entire process of fetching, parsing, and committing the latest data from the PokéAPI.

The workflow is defined in the following file: `.github/workflows/update-data.yaml`.

---

## Workflow Triggers

The workflow is configured to run automatically on a schedule, as well as on manual dispatch:

* **Scheduled Run**: The workflow runs automatically every Sunday at midnight UTC (`"0 0 * * 0"`). This ensures that the data is updated on a weekly basis.
* **Manual Dispatch**: You can also trigger the workflow manually at any time from the "Actions" tab in the GitHub repository. This is useful for forcing a data refresh outside of the scheduled time.

---

## Key Workflow Steps

The workflow performs the following steps to update the data:

1.  **Check out Repository**: It first checks out the repository's code.
2.  **Set up Python**: It sets up the correct Python environment (version 3.12) and installs all the required dependencies from `requirements.txt`.
3.  **Run Parsers**: The workflow executes the main script (`python main.py --all`) to run all available parsers. This fetches the latest data from the PokéAPI and generates the JSON files in a local `output` directory.
4.  **Commit and Push Data**: This is the most critical step, where the workflow takes the newly generated data and commits it to the `data` branch. It performs the following actions:
    * It checks out the `data` branch.
    * It removes the old generation directory to ensure that any files that are no longer present in the new data are deleted.
    * It moves the newly generated data from the `output` folder into the root of the `data` branch.
    * It stages the new data, creates a commit with a message including the current date, and pushes the changes to the `data` branch on GitHub.