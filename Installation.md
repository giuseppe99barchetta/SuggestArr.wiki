# Installation Guide

## System Requirements:
- Python 3.x or Docker
- Jellyfin, TMDb API, Jellyseer

### Local Installation:
1. Clone the repository: `git clone https://github.com/giuseppe99barchetta/jellyseer_request_automation.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Set up environment variables.

### Docker Installation:
1. Configure the docker compose
```yaml
version: "3.8"

services:
  automation:
    image: ciuse99/jellyseer_request_automation
    environment:
      TMDB_API_KEY: ${TMDB_API_KEY}
      JELLYFIN_API_URL: ${JELLYFIN_API_URL}
      JELLYFIN_TOKEN: ${JELLYFIN_TOKEN}
      JELLYSEER_API_URL: ${JELLYSEER_API_URL}
      JELLYSEER_USER: ${JELLYSEER_USER}
      JELLYSEER_PASSWORD: ${JELLYSEER_PASSWORD}
      MAX_SIMILAR_MOVIE: ${MAX_SIMILAR_MOVIE:-3}  # Default is 3
      MAX_SIMILAR_TV: ${MAX_SIMILAR_TV:-2}  # Default is 2
    volumes:
      - .:/app
    container_name: automation_job
    restart: always
```
2. Start the container with Docker Compose:

```bash
docker-compose up --build
```
3. The application will now automatically start fetching recommendations and downloading content based on your Jellyfin watch history.