# CareLine AI - Hospital Queue Optimization System

**CareLine AI** is a real-time, AI-simulated queue management system designed for modern hospitals. It reduces patient waiting anxiety by providing dynamic, accurate wait-time predictions and real-time queue updates.

## 🚀 Hackathon Demo Mode
The application includes a **Demo Simulation Module** (floating zap button) that allows you to:
- Auto-generate patients every few seconds.
- Simulate doctor delays.
- Observe real-time queue synchronization between Patient and Doctor portals.

## 🛠 Tech Stack
- **Frontend**: Next.js 14, Tailwind CSS, Framer Motion, Socket.io-client.
- **Backend**: Node.js, Express, Socket.io.
- **Real-time**: Bidirectional communication via WebSockets.

## 🏃‍♂️ How to Run

### 1. Start the Backend
```bash
cd backend
npm install
npm run dev
```
*Server runs on port 4000.*

### 2. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```
*Application runs on http://localhost:3000.*

## 🧩 Features
- **Patient Portal**: Book appointments, get real-time token status, and see "recommended arrival time".
- **Doctor Portal**: Manage patient flow, trigger emergency states, and mark consultations as complete.
- **Smart Logic**: Wait times recalculate dynamically based on doctor status and patient position.

---
*Built with ❤️ for the Hackathon Demo.*
