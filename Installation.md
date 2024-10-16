
# SuggestArr Installation Guide

## System Requirements
- **Python**: 3.x or **Docker**
- **APIs**: Jellyfin, TMDb API, Jellyseer

## Local Installation
1. **Clone the repository**:

   ```bash
   git clone https://github.com/giuseppe99barchetta/SuggestArr.git
   ```
2. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```
3. **Run the application**:  

   Simply execute the following command:  
   ```bash
   python app.py
   ```

## Docker Installation
There are two ways to configure SuggestArr using Docker.

### Method 1: Using Environment Variables in Docker-Compose
1. **Configure the Docker Compose file**:

   ```yaml
   version: "3.8"

   services:
     automation:
       image: ciuse99/SuggestArr
       environment:
         TMDB_API_KEY: ${TMDB_API_KEY}
         JELLYFIN_API_URL: ${JELLYFIN_API_URL}
         JELLYFIN_TOKEN: ${JELLYFIN_TOKEN}
         JELLYSEER_API_URL: ${JELLYSEER_API_URL}
         JELLYSEER_USER: ${JELLYSEER_USER}
         JELLYSEER_PASSWORD: ${JELLYSEER_PASSWORD}
         MAX_SIMILAR_MOVIE: ${MAX_SIMILAR_MOVIE:-3}  # Default is 3
         MAX_SIMILAR_TV: ${MAX_SIMILAR_TV:-2}  # Default is 2
         JELLYSEER_USER: $(JELLYSEER_USER) # Default is the admin of Jellyseer
       volumes:
         - .:/app
       container_name: SuggestArr
       restart: always
   ```

### Method 2: Using the Web Interface
1. **Run the Docker Compose without environment variables** and configure via the web interface at [http://localhost:5000](http://localhost:5000).

2. **Start the container with Docker Compose**:

   ```bash
   docker-compose up --build
   ```

3. The application will now automatically start fetching recommendations and downloading content based on your Jellyfin watch history.
