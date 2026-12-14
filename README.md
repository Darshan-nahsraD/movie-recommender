# Movie Recommender

**[Open the live Movie Recommender](https://darshan-movie-recommender.streamlit.app/)**

Browse movies, search by title, and get recommendations for what to watch next. The Streamlit interface uses a FastAPI backend that combines live data from The Movie Database (TMDB) with a local content-based recommendation model.

- Explore trending, popular, top-rated, upcoming, and now-playing movies.
- Search by keyword and open a movie to see its poster, release date, genres, and overview.
- Find similar titles by TF-IDF and cosine similarity, or discover popular movies in the selected movie’s first listed genre.

## Using the app

Open the Streamlit app to browse, search, and get recommendations. Movie viewers can start searching right away. The FastAPI server makes TMDB requests using the app owner's key.

## How recommendations work

[FastAPI documentation on Render](https://movie-recommender-vpft.onrender.com/docs)

The FastAPI backend compares the selected movie’s TF-IDF vector with vectors from the local catalog and ranks nearby titles by cosine similarity. It looks up matching posters and movie data in TMDB. The genre feed queries TMDB separately and can return results even when the selected title is absent from the local catalog.

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit interface for browsing, search, and movie details |
| `main.py` | FastAPI routes, TMDB requests, and local similarity ranking |
| `movies.ipynb` | Data preparation and TF-IDF model generation |
| `movies_metadata.csv` | Input dataset for the notebook |
| `df.pkl`, `indices.pkl`, `tfidf.pkl`, `tfidf_matrix.pkl` | Model artifacts loaded when the API starts |

The repository includes the saved model artifacts, so you can run the app without rerunning the notebook.
