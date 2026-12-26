# Harisharan Portfolio

Personal portfolio site with a public React frontend and an Express admin API. Content such as projects, experience, skills, certificates, and resume files is managed from the admin screens.

## Stack

- Frontend: React, React Router, Tailwind CSS, Framer Motion
- Backend: Node.js, Express, MongoDB, JWT
- File storage: Supabase

## Project layout

```
frontend/   React app
backend/    Express API and admin routes
```

## Run locally

1. Copy the environment template and fill in real values:

```bash
cp backend/.env.example backend/.env
```

2. Install and start the API:

```bash
cd backend
npm install
npm run dev
```

The API listens on port `5001` by default.

3. Install and start the frontend:

```bash
cd frontend
npm install
npm start
```

The React app expects the API at `http://localhost:5001/api` unless `REACT_APP_API_URL` is set.

## Admin

Public pages include home, about, projects, experience, resume, and contact. Admin routes under `/admin` require login and cover projects, skills, education, experience, certificates, resumes, and social links.

## Environment

See `backend/.env.example` for MongoDB, JWT, email, and Supabase settings. Do not commit a filled `.env` file.
