# 🟣 HabitTracker

A full-stack habit tracking application built with the MERN stack.

HabitTracker allows users to create and manage habits, track daily progress, view habit logs, and analyze their progress through weekly reports.

The application uses JWT authentication with HTTP-only cookies and is deployed using Vercel and Render.

---

## 🚀 Live Demo


https://habit-tracker-sigma-green.vercel.app



---

## ✨ Features

### 🔐 Authentication

- User registration
- User login
- User logout
- JWT authentication
- HTTP-only authentication cookies
- Protected routes
- User profile
- Secure password hashing using bcrypt

### 📋 Habit Management

- Create new habits
- Edit habits
- Delete habits
- View all habits
- Track habit completion
- Daily habit logging

### 📊 Progress Tracking

- View daily habit progress
- View habit logs
- Weekly reports
- Track completed and missed habits
- Analyze weekly performance

### ⚡ Frontend

- React
- React Router
- Redux Toolkit
- Axios
- Lazy loading
- React Suspense
- Error Boundary
- Responsive UI
- Tailwind CSS

### 🛡️ Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- HTTP-only cookies
- CORS

---

## 🛠️ Tech Stack

### Frontend

- React
- Vite
- React Router
- Redux Toolkit
- Axios
- Tailwind CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- cookie-parser
- CORS

### Deployment

- Vercel — Frontend
- Render — Backend
- MongoDB Atlas — Database



## Local setup

1. Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`.
2. Set `JWT_SECRET` in `backend/.env` to a fresh random value generated with `openssl rand -hex 32`. Keep it server-side.
3. Start local MongoDB, or set `MongoUrl` in `backend/.env` to your database connection string.
4. Run `npm ci && npm run dev` from `backend/` and `frontend/` in separate terminals.

In production, configure backend secrets in the hosting dashboard. Commit only example files, never real environment files. If a JWT signing secret is exposed, replace it on the server and redeploy; deleting the file from Git does not revoke the key.
