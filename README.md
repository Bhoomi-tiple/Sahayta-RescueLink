# 🚑 Sahayta-RescueLink

**AI-Powered Emergency Medical Service Platform**

Sahayta (RescueLink) is an intelligent Emergency Medical Service (EMS) coordination platform designed to reduce emergency response times and improve patient outcomes. The platform integrates crash detection, AI-powered traffic management, hospital resource tracking, and community first-responder assistance into a unified emergency response ecosystem.

---

## 🌟 Project Overview

In emergency situations, every second matters. Sahayta aims to bridge the gap between accident occurrence and medical assistance by providing:

* Automated accident detection
* Real-time ambulance routing
* AI-driven Green Corridor creation
* Hospital resource availability tracking
* Community first responder support
* Live patient vital monitoring

---

## 🎯 Key Features

### 🛡️ Silent Guardian (Mobile SOS System)

* Automatic crash detection using smartphone sensors
* 10-second cancellation window to prevent false alarms
* Emergency ambulance dispatch initiation
* AI-powered triage support
* Remote Photoplethysmography (rPPG) based:

  * Heart Rate Monitoring
  * SpO₂ Monitoring
* Real-time transmission of patient vitals to hospitals

---

### 🚑 Smart Green Corridor

* Google Maps-powered ambulance navigation
* AI-assisted route optimization
* Dynamic traffic signal prioritization
* Real-time corridor generation ahead of ambulance movement
* Reduced emergency response delays

---

### 🏥 VitalStream & Hospital Command Center

* Live patient telemetry streaming
* Hospital preparedness before ambulance arrival
* ICU and bed availability tracking
* Blood type inventory monitoring
* Nearest suitable hospital recommendation

---

### 🙋 Community First Responder Network

* Instant notification to nearby trained responders
* CPR and first-aid volunteer assistance
* Real-time navigation support
* Improved Golden Hour survival chances

---

## 🛠️ Technology Stack

### Frontend

* React 19
* JavaScript (ES6+)
* HTML5
* CSS3
* Vite

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* mongodb-memory-server

### Real-Time Communication

* Socket.io

### Maps & Location Services

* Google Maps API
* @react-google-maps/api

### Deployment

* Vercel

---

## 📂 Project Architecture

### Frontend Components

| Component              | Description                                |
| ---------------------- | ------------------------------------------ |
| App.jsx                | Main application controller and routing    |
| LandingPage.jsx        | User landing interface                     |
| BystanderSOS.jsx       | Emergency SOS and crash response interface |
| AmbulanceNavigator.jsx | Ambulance driver navigation dashboard      |
| LiveTrackingMap.jsx    | Real-time dispatch monitoring dashboard    |

### Backend Components

| Component          | Description                     |
| ------------------ | ------------------------------- |
| server.js          | Express server and API handlers |
| Socket.io Services | Real-time communication         |
| Route Controllers  | Emergency dispatch management   |

---

## 🚀 Live Demo

🔗 **Project Link:**
https://sahayta-nirmaan-hackathon.vercel.app/

---

## 💻 Local Installation

### Prerequisites

* Node.js v18+
* Google Maps API Key

### Clone Repository

```bash
git clone https://github.com/your-username/Sahayta-RescueLink.git
cd Sahayta-RescueLink
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
VITE_GOOGLE_MAPS_KEY=YOUR_GOOGLE_MAPS_API_KEY
```

### Start Backend

```bash
cd backend
npm install
node server.js
```

Backend runs on:

```text
http://localhost:3000
```

### Start Frontend

Open a new terminal:

```bash
npm install
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

## 🔄 Deployment Architecture

The application uses Vercel Serverless Functions and reverse proxy routing.

* Frontend served through Vite
* `/api/*` requests redirected via `vercel.json`
* Express backend executed through serverless functions
* Single deployment architecture

---

## 📈 Future Enhancements

* Integration with real emergency services
* AI-powered accident severity prediction
* Wearable device integration
* Multi-city deployment support
* Advanced hospital analytics
* Voice-based emergency assistance

---

## 👥 Team Project

This project was developed as part of a Hackathon initiative focused on improving emergency healthcare response systems through technology.

---

## 📄 License

This project is intended for educational, research, and hackathon purposes.
