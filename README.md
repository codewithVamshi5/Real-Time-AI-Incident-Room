# Real-Time AI Incident Room

A lightweight real-time incident management system where teams can collaboratively track live incidents, post updates in real time, and generate AI-powered incident summaries.

---

# Features

## Incident Dashboard
- View all incidents
- Display:
  - Title
  - Priority
  - Status
  - Latest update
  - Created time
  - Updated time

## Create Incident
- Create new incidents with:
  - Title
  - Description
  - Priority
  - Reporter name

## Real-Time Updates
- Live updates using Socket.IO
- Multi-user synchronization
- Updates appear instantly without page refresh

## AI Incident Summary
- Generate AI-powered incident summaries using Groq API
- Rule-based fallback summary if API is unavailable

## Status Workflow
- Open
- Investigating
- Resolved

## UX Features
- Loading states
- Empty states
- Validation
- Inline error handling
- Responsive UI

---

# Tech Stack

## Frontend
- React (Vite)
- Tailwind CSS
- Axios
- Socket.IO Client

## Backend
- Node.js
- Express.js
- Socket.IO

## Database
- SQLite

## AI
- Groq API

---

# Project Structure

```txt
real-time-ai-incident-room/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── sockets/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   ├── incident-room.db
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── socket/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

---

# Setup Instructions

## 1. Clone Repository

```bash
git clone <your-github-repo-link>
```

---

# Backend Setup

## Navigate to backend

```bash
cd backend
```

## Install dependencies

```bash
npm install
```

## Create .env file

Inside backend folder create:

```env
GROQ_API_KEY=your_groq_api_key
```

## Start backend server

```bash
npm run dev
```

Backend runs on:

```txt
http://localhost:5000
```

---

# Frontend Setup

## Open new terminal

```bash
cd frontend
```

## Install dependencies

```bash
npm install
```

## Start frontend

```bash
npm run dev
```

Frontend runs on:

```txt
http://localhost:5173
```

---

# How to Test the Application

## 1. Create Incident
- Fill incident form
- Submit incident
- Verify incident appears on dashboard

## 2. Real-Time Updates
- Open same incident in two browser tabs
- Add update in one tab
- Verify second tab updates instantly without refresh

## 3. Status Workflow
- Change incident status:
  - Open
  - Investigating
  - Resolved

## 4. AI Summary
- Add several updates
- Click "Generate AI Summary"
- Verify AI summary appears

---

# AI Fallback Logic

If Groq API is unavailable or fails, the application automatically generates a fallback rule-based summary using recent incident updates.

---

# Database

SQLite is used for local persistence.

Tables:
- incidents
- incident_updates
- ai_results

---

# Realtime Communication

Socket.IO is used for:
- Live incident updates
- Multi-user synchronization
- Real-time collaboration

---

# Submission Notes

This project was intentionally kept simple and practical according to the assignment requirements.

Focus areas:
- Real-time collaboration
- Clean frontend/backend integration
- Structured data handling
- Practical AI usage
- Maintainable code structure
