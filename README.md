# Spotify Top 50 Artists' Origin Analysis

## Project Overview

This Jupyter Notebook (`Spoty_Top_50.ipynb`) retrieves the current artists from a specified **Spotify Top 50 Global or Local playlist**, finds the geographical origin (country) of each artist using the **MusicBrainz API**, and visualizes the distribution of those countries on a customized, Spotify-themed world map (Choropleth map) using **Plotly**.

The goal is to analyze the global/regional spread of the most popular music based on data directly from Spotify.

## Features

* **Spotify API Integration:** Uses the Spotify Web API (Client Credentials Flow) to securely retrieve track and artist data.
* **MusicBrainz Lookups:** Leverages the MusicBrainz API to find the country of origin (ISO-2 code) for each unique artist.
* **Data Visualization:** Generates an interactive, highly customizable choropleth map styled with a dark theme and the iconic Spotify green color.
* **Export:** Exports the map as high-quality `.svg` and `.png` files.

## Getting Started

### Prerequisites

To run this notebook, you need:

1.  **Python 3.x**
2.  A Spotify Developer Account to get your **Client ID** and **Client Secret**.
3.  The following Python libraries:

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPO_URL]
    cd [YOUR_REPO_NAME]
    ```

2.  **Install dependencies:**
    ```bash
    pip install pandas plotly requests python-dotenv pycountry musicbrainzngs
    ```

3.  **Set up credentials (.env file):**
    Create a file named `.env` in the root directory of the project and add your Spotify API credentials:

    ```
    CLIENT_ID=YOUR_SPOTIFY_CLIENT_ID
    CLIENT_SECRET=YOUR_SPOTIFY_CLIENT_SECRET
    ```

### Usage

1.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook Spoty_Top_50.ipynb
    ```
2.  Run the cells sequentially.
3.  The final result will be an interactive map displayed in the notebook output, and (`spotify_top50_map.png`) saved in the project directory.

## 📌 Dependencies

* `pandas`
* `plotly`
* `requests`
* `python-dotenv`
* `pycountry`
* `musicbrainzngs`