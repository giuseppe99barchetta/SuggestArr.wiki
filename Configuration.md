# Configuration Guide

This project uses Docker Compose for easy setup and configuration. Below is a guide on how to set up the necessary environment variables.

## Environment Variables

### Required:
- `TMDB_API_KEY`: Your TMDb API key for fetching movie/TV show recommendations.
- `JELLYFIN_API_URL`: The URL of your Jellyfin server (e.g., `http://localhost:8096`).
- `JELLYFIN_TOKEN`: Your Jellyfin API token.
- `JELLYSEER_API_URL`: The URL of your Jellyseer server (e.g., `http://localhost:5055`).
- `JELLYSEER_TOKEN`: Your Jellyseer API token.

### Optional:
- `MAX_SIMILAR_MOVIE`: (Default is 3) Maximum number of similar movies to download.
- `MAX_SIMILAR_TV`: (Default is 2) Maximum number of similar TV shows to download.
- `CRON_TIMES`: (Optional) Your preferred cron schedule. Default is set to run at midnight.
- `JELLYSEER_USER`: (Optional) The ID of the Jellyseer user for request content.

## Setting Up Environment Variables

You can specify these variables in a `.env` file located in the project directory or directly within the `docker-compose.yml` file. 

### Using the `.env` file

To create a `.env` file, place it in the root of your project directory and add the following lines:

```dotenv
TMDB_API_KEY=your_tmdb_api_key
JELLYFIN_API_URL=http://your_jellyfin_url
JELLYFIN_TOKEN=your_jellyfin_token
JELLYSEER_API_URL=http://your_jellyseer_url
JELLYSEER_USER=your_jellyseer_username
JELLYSEER_PASSWORD=your_jellyseer_password
MAX_SIMILAR_MOVIE=3 # Optional
MAX_SIMILAR_TV=2 # Optional
CRON_TIMES="0 0 * * *"  # Optional
JELLYSEER_USER=1 # Optional
```

## Alternative Setup via Web Interface

In addition to using Docker Compose, you can configure your environment variables directly through the web interface. This method can be more user-friendly and allows for real-time changes without needing to modify files manually.

### Steps to Configure via Web Interface

1. **Access the Web Interface**:
   - Open your browser and go to `http://localhost:5000`.

   ![Web Interface Home](https://github.com/user-attachments/assets/77875c19-e7a5-4b22-807e-c412e950f57c)

2. **Add Environment Variables**:
   - Fill in the required fields for your API keys and any optional settings. 

   ![Environment Variables Setup](https://github.com/user-attachments/assets/910566d2-43be-4107-aabb-296774d3d25f)

3. **Save Changes**:
   - After entering your variables, click the save button to apply the changes.

## Obtaining API Keys

### TMDb API Key
1. Go to the [TMDb website](https://www.themoviedb.org/).
2. Sign up for an account or log in if you already have one.
3. Navigate to your account settings and select the "API" section.
4. Click on "Create" to generate a new API key.
5. Follow the instructions and accept the terms to obtain your TMDb API key.

### Jellyfin API Token
1. Log in to your Jellyfin server.
2. Go to your user settings.
3. Select "API Keys" and create a new key if you don’t have one.
4. Copy the generated token, as this will be used in your configuration.

### Jellyseer API Token
1. Log in to your Jellyseer instance.
2. Navigate to settings.
3. Copy the API token.

## Conclusion

By following this guide, you can easily configure the necessary environment variables either through a `.env` file or the web interface. This flexibility allows you to manage your setup according to your preferences and requirements.

Feel free to reach out for any questions or further assistance!
