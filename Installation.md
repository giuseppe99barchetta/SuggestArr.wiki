## System Requirements
- **Python**: 3.x or **Docker**
- **APIs**: Jellyfin or Plex, TMDb API, Jellyseer or Overseerr

## Docker Installation

   ```yaml
   services:
     suggestarr:
       image: ciuse99/SuggestArr
       container_name: SuggestArr
       restart: always
       ports:
         - "5000:5000"
       volumes:
         - ./config_files:/app/config/config_files
   ```

1. **Run the Docker Compose without environment variables** and configure the application via the web interface at [http://localhost:5000](http://localhost:5000).

2. **Start the container**:

   ```bash
   docker-compose up --build
   ```

3. You can now configure SuggestArr via the web interface. After configuring, the application will start fetching recommendations and downloading content based on your Jellyfin or Plex history.

## Additional Configuration Options
- You can now use **Plex** as an alternative to Jellyfin. The setup flow will change based on the media server you select.
- **Jellyseer** and **Overseerr** are supported with a unified variable set for easy management.
- You can monitor the application's behavior via logs: `docker logs <container-name>` or directly via the logs button in the web interface.


# Documentation to Run the Project Without Docker

## Prerequisites
- Python 3.8+ installed
- Node.js 16+ and npm installed
- pip and venv for virtual environment management
- Administrator privileges (to configure the service)

---

## 1. Project Setup

### 1.1. Clone the repository
```bash
git clone <REPOSITORY_URL>
cd <PROJECT_DIRECTORY>
```

### 1.2. Set up the Python environment
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 1.3. Install frontend dependencies
```bash
cd <FRONTEND_DIRECTORY>
npm install
cd ..
```

---

## 2. Running the Project

### 2.1. Start the backend
```bash
source venv/bin/activate
python -m flask run --host=0.0.0.0 --port=5000
```

### 2.2. Start the frontend
```bash
cd <FRONTEND_DIRECTORY>
npm run serve
```

---

## 3. Running the Project as a Service

### 3.1. Create a systemd service for Flask (Linux)
Create a new service file in `/etc/systemd/system/`:
```bash
sudo nano /etc/systemd/system/flask-api.service
```

Add the following content to the file:
```ini
[Unit]
Description=Flask API Service
After=network.target

[Service]
User=<YOUR_USER>
WorkingDirectory=<PROJECT_DIRECTORY>
ExecStart=<PROJECT_DIRECTORY>/venv/bin/python -m flask run --host=0.0.0.0 --port=5000
Environment="FLASK_APP=api_service/app.py"
Environment="FLASK_DEBUG=0"
Restart=always

[Install]
WantedBy=multi-user.target
```

### 3.2. Reload systemd and start the service
```bash
sudo systemctl daemon-reload
sudo systemctl start flask-api.service
sudo systemctl enable flask-api.service
```

### 3.3. Check the status of the service
```bash
sudo systemctl status flask-api.service
```

---

## 4. Build the Project from Source

### 4.1. Set up the project as described above.

### 4.2. For the backend, ensure all Python dependencies are installed by running:
```bash
pip install -r requirements.txt
```

### 4.3. For the frontend, install the necessary Node.js packages:
```bash
cd <FRONTEND_DIRECTORY>
npm install
cd ..
```

### 4.4. Run the project as described in Section 2.
