# Campus Notifications Platform

A full-stack application that fetches and displays campus notifications with priority-based sorting.

---

## Project Structure

```
.
├── logging_middleware/          # shared reusable logging utility
├── notification_system_backend/ # design doc for the notification system
├── notification_app_be/         # Express backend (Node.js)
└── notification_app_fe/         # Next.js frontend (React + TypeScript)
```

---

## Getting Started

### 1. Backend

```bash
cd notification_app_be
npm install
# create .env (see .env example in the folder)
npm run dev
```

Server starts on `http://localhost:5000`

### 2. Frontend

```bash
cd notification_app_fe
npm install
# update .env.local with your auth token
npm run dev
```

App runs on `http://localhost:3000`

---

## Features

- Priority-based notification ranking (Result > Placement > Event > News > General)
- Filter notifications by type
- Pagination support
- Tracks new vs already-seen notifications
- Auto-refreshes every 30 seconds
- Logging middleware integrated throughout (backend + frontend)

---

## Tech Stack

**Backend:** Node.js, Express, Axios  
**Frontend:** Next.js 14, React, TypeScript, Material UI  
**Logging:** Custom middleware calling the evaluation log API

---

## Notes

- Auth token should be set in `.env` (backend) and `.env.local` (frontend) — not committed to git
- Notifications are fetched live from the test server, no local DB needed
- New notifications are highlighted in blue on the UI
