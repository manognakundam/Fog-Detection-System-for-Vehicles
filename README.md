Real-Time Vehicle Fog Detection System

A real-time computer vision system that detects fog from a vehicle's camera feed and classifies visibility as Clear, Light, or Heavy. It provides both a detailed developer dashboard and a simplified driver interface with real-time alerts and recommendations.

✨ Features
🌫️ Real-time fog detection
🚦 Clear / Light / Heavy fog classification
📹 Live camera feed
📊 Real-time detection metrics
🧑‍💻 Developer dashboard for monitoring and threshold tuning
🚗 Driver-focused interface with visual alerts
🌐 Web-based application
🛠️ Tech Stack

Frontend

Next.js
React + TypeScript
Tailwind CSS
Recharts
Framer Motion
Axios

Backend

Python
FastAPI
OpenCV
NumPy
Uvicorn
🏗️ Architecture
Camera Feed
     │
     ▼
FastAPI + OpenCV
     │
     ├── Laplacian Variance
     ├── Histogram Analysis
     └── Fog Classification
     │
     ▼
Next.js Frontend
     │
     ├── Developer View
     └── Driver View

📁 Project Structure
RoadFogGuard/
├── backend/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   └── public/
├── render.yaml
└── README.md

🚀 Getting Started
Prerequisites
Node.js 18+
Python 3.11+
npm
pip
Clone
git clone https://github.com/<your-username>/RoadFogGuard.git
cd RoadFogGuard

Backend
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

Frontend

Open a new terminal:

cd frontend
npm install
npm run dev

🖥️ Views

Developer View

http://localhost:3000/


Detailed dashboard with camera feed, detection metrics, histogram, and configurable thresholds.

Driver View

http://localhost:3000/driver


Simple interface showing fog intensity, visual alerts, and driving recommendations.

🔬 Detection
 Currently uses image-based analysis:

Laplacian Variance — estimates image sharpness and visible detail.
Histogram Standard Deviation — measures the spread of pixel intensities.

These values are compared against configurable thresholds to estimate fog intensity.

🔮 Future Improvements
Machine-learning-based fog detection
Detection history and database logging
Weather API integration
Adaptive threshold calibration
Audio alerts
PWA/mobile support
👥 Authors

G Karthik · G Sai Dhriti · K Manogna
