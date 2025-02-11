## Introduction
This guide will help you configure SuggestArr to work with your media server (Jellyfin or Plex) and integrate with other APIs (TMDb, Jellyseer, Overseerr). You can configure SuggestArr either via environment variables or through the web interface after starting the application.

## Configuration via Web Interface
After starting the Docker container or running the application locally, you can configure SuggestArr via the web interface.

1. **Access the web interface**:
   Navigate to [http://localhost:5000](http://localhost:5000) in your browser.

2. **Follow the setup wizard**:
   The setup wizard will guide you through the configuration process where you can input your TMDb API key, select your media server (Jellyfin or Plex), and provide the necessary API URLs and tokens.

3. **Save the configuration**:
   Once the setup is complete, your configuration will be saved, and SuggestArr will start fetching recommendations based on your media server's history.

## Logs and Monitoring
You can monitor the application's behavior and debug any issues by checking the logs.

- **Docker Logs**: If running in Docker, use the following command to check logs:
  ```bash
  docker logs SuggestArr
  ```

- **Local logs**: You can find the logs for local installation inside the SugestArr cloned folder, in _app.log_

## Resetting the Configuration
If you need to reset the configuration, you can use the "Reset Configuration" button in the web interface, or delete the configuration files and restart the application.

For more information or troubleshooting, please visit the [GitHub repository](https://github.com/giuseppe99barchetta/SuggestArr).
