
# Frequently Asked Questions (FAQ) - SuggestArr

## 1. What is SuggestArr?
**SuggestArr** is a tool designed to provide content recommendations for your media server (currently for Jellyfin or Plex) based on your viewing history. It automates the process of finding new content, ensuring that you always have something to watch.

## 2. What are the system requirements?
- **Python**: 3.x or Docker
- APIs for Jellyfin, TMDb, and Jellyseer (or Overseerr), and optionally Plex.

## 3. How do I install SuggestArr?
You can install SuggestArr either locally or using Docker. The recommended method is Docker for simplified deployment. Check the installation guide for detailed steps.

## 4. Does SuggestArr support Plex?
Yes, SuggestArr now supports Plex in addition to Jellyfin. You can choose your preferred media server during the setup process, and SuggestArr will fetch recommendations based on your selected service.

## 5. How can I manage Jellyseer and Overseerr?
You can manage both Jellyseer and Overseerr using a unified set of environment variables (`SEER_API_URL`, `SEER_TOKEN`, `SEER_USER_NAME`). This allows seamless integration with either service.

## 6. How can I see what's happening in the background?
You can monitor the logs to see what's happening in the background. If you are using Docker, you can use:
```bash
docker logs <container-name>
```
to check the logs. You can also view the logs from the web interface.

## 7. What happens if I need to reset the configuration?
If you need to reset the configuration, there is a reset option in the web interface or you can delete the configuration files and restart the application.

## 8. How do I force the system to run automation tasks?
If you need to manually trigger the automation process, you can use the "Run Now" button in the web interface, or send a POST request to the API:
```bash
curl -X POST http://localhost:5000/api/automation/force_run
```

## 9. Where are the logs stored?
Logs for SuggestArr, including Gunicorn and cron jobs, are stored in `/var/log/`. You can access specific logs such as:
- `/var/log/gunicorn.log` for the application logs.
- `/var/log/cron.log` for cron job logs.

## 10. Can I configure SuggestArr through the web interface?
Yes, you can configure SuggestArr through the web interface. After starting the Docker container, visit [http://localhost:5000](http://localhost:5000) to configure the application.

## 11. How do I update SuggestArr to the latest version?
To update SuggestArr, pull the latest changes from the GitHub repository if you installed locally, or pull the latest Docker image using:
```bash
docker pull ciuse99/SuggestArr
```

## 12. How do I contact support or contribute to the project?
You can raise issues or contribute to the project via the [GitHub repository](https://github.com/giuseppe99barchetta/SuggestArr). For support, please check the existing issues or create a new one if your issue is not covered.
