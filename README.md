# SmartDrain
### IoT-Based Underground Drainage Monitoring & Blockage Prediction System

**Detect drainage blockages early. Monitor water accumulation. Help prevent urban flooding.**

---

## 1. Project Overview

SmartDrain is an IoT-based drainage monitoring system designed to detect potential blockages and monitor water accumulation in underground drainage networks.

It combines ultrasonic sensing, ESP32-based data collection, backend processing, and an interactive GIS dashboard to help identify high-risk drainage locations and support timely maintenance.

## 2. Problem Statement

Underground drainage blockages often go unnoticed until they result in severe waterlogging or urban flooding. Traditional manual inspection methods make continuous monitoring and early identification difficult.

Moreover, obstruction distance alone cannot accurately represent blockage severity, as nearby debris may be lightweight and cause minimal restriction.

SmartDrain addresses this by considering both obstruction estimation and water-level percentage to assess drainage risk.

## 3. Key Features

- **Obstruction Monitoring:** Estimates the distance of debris inside drainage pipes.
- **Water-Level Monitoring:** Measures water accumulation as a percentage.
- **Risk Assessment:** Combines obstruction and water-level measurements to calculate a risk score.
- **Live Dashboard:** Displays real-time information for individual drainage nodes.
- **GIS-Based Monitoring:** Visualizes manhole locations and their current status on an interactive map.
- **Alert Management:** Categorizes drainage conditions into Clear, Warning, and Critical.
- **Recovery Tracking:** Records recovered manholes and separates them from active alerts.
- **Sensor Simulation:** Demonstrates sensor readings and changing drainage conditions.

## 4. Tech Stack

| Category | Technologies |
|---|---|
| Microcontroller | ESP32 |
| Sensor | HC-SR04 Ultrasonic Sensor |
| Hardware Simulation | Wokwi |
| Programming Languages | C/C++, Python, JavaScript |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Database | Firebase Realtime Database |
| Mapping | Leaflet.js, OpenStreetMap |
| Development Tools | VS Code, Arduino IDE |

## 5. System Architecture

```text
     HC-SR04 Ultrasonic Sensor
                 |
                 v
             ESP32 Node
                 |
          Sensor Measurements
                 |
                 v
          FastAPI Backend
                 |
          Risk Score Engine
                 |
                 v
        Firebase Realtime Database
                 |
          +------+------+
          |             |
          v             v
     Web Dashboard   Alert System
          |
          v
   Leaflet + OpenStreetMap
          |
          v
   Drainage Network Monitoring
```

## 6. Working / Methodology

1. **Data Collection:** The ultrasonic sensor measures the distance to an obstruction and the water surface.
2. **Obstruction Estimation:** Measured distance is converted into an obstruction score using the expected pipe length.
3. **Water-Level Calculation:** Water-level percentage is calculated using the sensor-to-water distance and calibrated reference height.
4. **Risk Assessment:** Both measurements are combined to calculate the final risk score.

   **Risk Score = (Obstruction Score × 0.4) + (Water Level Percentage × 0.6)**

5. **Severity Classification:** The backend uses the risk score to determine the drainage condition.
6. **Data Visualization:** Processed information is stored and displayed through the dashboard, alerts, and interactive map.
7. **Recovery Management:** Recovered manholes are marked as Clear and moved from active alerts to the Recovered section.

*The weighting and measurement formulas represent the current prototype approach and require physical validation and calibration before real-world deployment.*

## 7. Installation & Setup

### Prerequisites

- Python 3.10+
- VS Code
- Git
- Modern web browser

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd SmartDrain
```

### Step 2: Set Up the Backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Run the Backend

```bash
uvicorn main:app --reload
```

Backend API:

`http://localhost:8000`

API documentation:

`http://localhost:8000/docs`

### Step 4: Run the Frontend

Open `frontend/index.html` using VS Code Live Server or another local development server.

### Step 5: Configure Firebase

Configure the required Firebase database credentials and settings in the backend environment.

**Note:** Never commit private credentials or service-account keys to GitHub.

## 8. Project Structure

```text
SmartDrain/
│
├── frontend/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── alerts.js
│   │   ├── app.js
│   │   ├── backendAdapter.js
│   │   ├── dashboard.js
│   │   ├── data.js
│   │   ├── manholeDetailsModal.js
│   │   ├── manholes.js
│   │   ├── mapView.js
│   │   ├── simulation.js
│   │   ├── simulationPanel.js
│   │   └── utils.js
│   │
│   └── index.html
│
├── backend/
│   ├── main.py
│   ├── firebase_service.py
│   └── requirements.txt
│
└── README.md
```

| Folder / File | Description |
|---|---|
| `frontend/` | Contains the dashboard and user interface. |
| `frontend/css/` | Application styling. |
| `frontend/js/` | Dashboard, map, alerts, manhole, and simulation logic. |
| `backend/` | FastAPI application and backend services. |
| `main.py` | Backend API endpoints and application entry point. |
| `firebase_service.py` | Firebase database integration. |

## 9. Future Enhancements

- Physical deployment across multiple drainage nodes.
- Waterproof sensors for underground environments.
- LoRa-based long-range communication.
- Improved sensor calibration and measurement accuracy.
- Rainfall and flow-rate integration.
- Machine-learning-based blockage prediction.
- Automated maintenance recommendations.
- Solar-powered monitoring nodes.

---

**SmartDrain — Towards smarter drainage networks and safer cities.**
