# Configuration Guide

This project uses Docker Compose for easy setup and configuration. Below is a guide on how to set up the necessary environment variables.

## Environment Variables:

### Required:
- `TMDB_API_KEY`: Your TMDb API key for fetching movie/TV show recommendations.
- `JELLYFIN_API_URL`: The URL of your Jellyfin server (e.g., `http://localhost:8096`).
- `JELLYFIN_TOKEN`: Your Jellyfin API token.
- `JELLYSEER_API_URL`: The URL of your Jellyseer server.
- `JELLYSEER_USER`: The username for Jellyseer.
- `JELLYSEER_PASSWORD`: The password for Jellyseer.

### Optional:
- `MAX_SIMILAR_MOVIE`: (Default is 3) Maximum number of similar movies to download.
- `MAX_SIMILAR_TV`: (Default is 2) Maximum number of similar TV shows to download.

You can specify these variables in the `.env` file or directly in the `docker-compose.yml` file.
