# Medicine Reminder Web App

A full-stack (Node.js + Express + MongoDB) Medicine Reminder Web App.

## What's included
- `backend/` – Express server, Mongoose models, routes, controllers, simple scheduler (simulated).
- `frontend/` – Minimal HTML/CSS/JS pages for Login, Dashboard, Add Medicine, Reminders, History.
- `postman_collection.json` – Example API endpoints.
- `package.json` – Backend dependencies.
- `README.md` – Instructions.

## Quick Start (Backend)
1. Ensure **Node.js (v16+)** and **MongoDB** are installed or accessible.
2. Start backend:
   ```bash
   cd backend
   npm install
   cp .env.example .env   # set MONGO_URL and JWT_SECRET
   node server.js
