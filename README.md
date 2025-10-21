# Podcast API Example Notebook

This Jupyter notebook (`podcast-api-example.ipynb`) demonstrates how to use a podcast generation API.

[Documentation](https://cloud.google.com/agentspace/notebooklm-enterprise/docs/podcast-api)

## Functionality

1.  **Authentication:** Authenticates with Google Cloud using Application Default Credentials.
2.  **Podcast Creation:** Sends a `POST` request with text contexts, a title, and a description to create a podcast.
3.  **Download:** Downloads the generated `.mp3` audio file.

## How to Use

1.  **Authentication:** Ensure your environment is authenticated to Google Cloud (e.g., by running `gcloud auth application-default login`).
2.  **Project ID:** Set your `PROJECT_ID` in the second code cell of the notebook.
3.  **Run Notebook:** Execute the cells sequentially.
