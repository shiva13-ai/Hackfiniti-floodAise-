# FloodGuard (Hackfiniti floodAIse)

A flood monitoring dashboard built for a hackathon. It combines a React front end, an Express API that takes readings from ESP32 sensors, and a small FastAPI service for the geospatial and ML parts. Most of the data on the dashboard is demo data.

## What is in it

- React dashboard with pages for the dashboard, flood map (Leaflet), geospatial AI, hardware monitoring, predictions, analysis, alerts and settings.
- Express API (`server/routes.ts`) with in-memory storage for:
  - analyses (create, list, delete)
  - device registration, with an API key issued per external device
  - sensor readings (rain intensity and water level), validated with zod, with a reliability score per sensor
  - a risk adjustment endpoint that raises a region's satellite risk score when the nearest sensor reports a high water level (above 120 cm or 200 cm)
- Devices are matched to the nearest of seven Bangladesh region centroids using haversine distance.
- ESP32 firmware (`esp32_sensor/esp32_sensor.ino`) that reads a rain sensor and an HC-SR04 ultrasonic sensor and posts to the API every 10 seconds.
- FastAPI backend (`python-backend/main.py`) with `/api/geo/*` endpoints. The NDWI, DEM, segmentation and metrics endpoints return fixed demo responses. The predict endpoint uses a simple weighted formula plus noise.
- Python code for a Random Forest trainer (`ml/train.py`), a U-Net with spatial dropout (`cv/unet_model.py`), and notes on the CRS alignment steps (`geoprocessing/alignment.py`).

The Express route `/api/geo/*` is a placeholder and does not proxy to the FastAPI service.

## Tech stack

- Front end: React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Recharts, React Leaflet, React Router
- Server: Node.js, Express, zod
- Python: FastAPI, uvicorn, NumPy, scikit-learn, PyTorch, rasterio, geopandas
- Hardware: ESP32, rain sensor, HC-SR04

## Project structure

```
client/           React app (pages, components, mock data)
server/           Express API
shared/           zod schemas used by the API
python-backend/   FastAPI service, ML, CV and geoprocessing code
esp32_sensor/     ESP32 firmware
Dockerfile, docker-compose.yml, start.sh
```

## Getting started

Needs Node.js 20 and, for the Python service, Python 3.9 or newer.

```
npm install
npm run dev
```

The API listens on port 5000 (or `PORT`). To run the Vite dev server for the client, run `npx vite`. It proxies `/api` to `localhost:5000`.

Production build:

```
npm run build
npm run start
```

Python service:

```
pip install -r python-backend/requirements.txt
cd python-backend
uvicorn main:app --port 8000
```

Docker (starts both services, ports 5000 and 8000):

```
docker compose up --build
```

## Sending sensor data

Register a device from the dashboard or with `POST /api/devices` (`name`, `sensorId`, `lat`, `lng`). The response includes an API key. Then post readings:

```
POST /api/sensors/data
x-api-key: <your key>
{"sensorId": "ESP-001", "rainIntensity": 12.5, "waterLevel": 80}
```

Before flashing the ESP32, set `WIFI_SSID`, `WIFI_PASSWORD`, `SERVER_IP`, `SENSOR_ID` and `API_KEY` at the top of the sketch. It needs the ArduinoJson library.

## Environment variables

- `PORT`: API port, default 5000
- `NODE_ENV`: set to `production` to serve the built client
- `DATA_MODE`: defaults to `demo`
