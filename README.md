# Movie Recommender

Browse movies, search by title, and get recommendations for what to watch next. The Streamlit interface uses a FastAPI backend that combines live data from The Movie Database (TMDB) with a local content-based recommendation model.

- Explore trending, popular, top-rated, upcoming, and now-playing movies.
- Search by keyword and open a movie to see its poster, release date, genres, and overview.
- Find similar titles by TF-IDF and cosine similarity, or discover popular movies in the selected movie’s first listed genre.

## Using the app

Open the Streamlit app to browse, search, and get recommendations. Movie viewers can start searching right away. The FastAPI server makes TMDB requests using the app owner's key.

## Run or host the app

These steps are for project maintainers. Use Python 3.11. The project pins Python 3.11.9 for deployment.

From the project directory, create a virtual environment and install the dependencies.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For a local backend, keep the owner's `TMDB_API_KEY` in the private `.env` file in the project root. For a hosted backend, set it as a secret on the FastAPI service. Start the local API with:

```bash
python -m uvicorn main:app --reload --port 8000
```

In a second terminal, start the Streamlit frontend:

```bash
source .venv/bin/activate
python -m streamlit run app.py
```

Open `http://localhost:8501` to use the app. Streamlit connects to `http://127.0.0.1:8000` by default. If the backend is already hosted, set `API_BASE` to its URL and run only Streamlit. The same setting can be supplied through Streamlit Secrets when hosting the frontend.

The local API exposes interactive documentation at `http://127.0.0.1:8000/docs` and a health check at `http://127.0.0.1:8000/health`.

## How recommendations work

The FastAPI backend compares the selected movie’s TF-IDF vector with vectors from the local catalog and ranks nearby titles by cosine similarity. It looks up matching posters and movie data in TMDB. The genre feed queries TMDB separately and can return results even when the selected title is absent from the local catalog.

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit interface for browsing, search, and movie details |
| `main.py` | FastAPI routes, TMDB requests, and local similarity ranking |
| `movies.ipynb` | Data preparation and TF-IDF model generation |
| `movies_metadata.csv` | Input dataset for the notebook |
| `df.pkl`, `indices.pkl`, `tfidf.pkl`, `tfidf_matrix.pkl` | Model artifacts loaded when the API starts |

The repository includes the saved model artifacts, so you can run the app without rerunning the notebook.
