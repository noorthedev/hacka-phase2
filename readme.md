# Full-Stack Todo Web Application

Phase II – Full-Stack Todo Web Application
Project Overview
Phase II: Todo Full-Stack Web Application implements a secure multi-user todo application with persistent storage, JWT-based authentication, and a responsive frontend. The project transforms a console-based todo app into a full web application using Spec-Kit Plus and Claude Code for spec-driven development.

## Key Goals:

Multi-user task management
User authentication and authorization
Persistent storage in Neon PostgreSQL
RESTful APIs
Responsive Next.js frontend

## Features

User Authentication: Registration, login, and logout with JWT tokens
Task Management: Create, read, update, delete, and mark tasks complete
User Isolation: Each user sees only their own tasks
Persistent Storage: Tasks and users stored in Neon Serverless PostgreSQL
Responsive UI: Works on desktop and mobile
Spec-Driven Development: All features guided by Spec-Kit Plus specifications
Security:

JWT-based stateless authentication

Environment-based secrets (BETTER_AUTH_SECRET, DATABASE_URL)

Passwords hashed with bcrypt

## Tech Stack

- **Frontend**: Next.js 16+, React, TypeScript
- **Backend**: Python FastAPI
- **Database**: PostgreSQL / Neon Serverless
- **ORM**: SQLModel
- **Authentication**: JWT tokens, bcrypt password hashing
- **Security**: Environment-based secret management

## Setup Instructions

### Backend

1. `cd backend`
2. `pip install -r requirements.txt`
3. `cp .env.example .env` and edit secrets
4. Initialize DB: `python -m src.database.init_db` or `alembic upgrade head`
5. Start server: `uvicorn src.main:app --reload --port 8000`

### Frontend

1. `cd frontend`
2. `npm install`
3. `cp .env.local.example .env.local` and set API URL
4. `npm run dev`

## API Endpoints

### Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/profile`

### Tasks

- `GET /api/tasks`
- `POST /api/tasks`
- `GET /api/tasks/{id}`
- `PUT /api/tasks/{id}`
- `DELETE /api/tasks/{id}`
- `PATCH /api/tasks/{id}/complete`

# Security Notes

JWT tokens enforce stateless authentication
User isolation: Users cannot access tasks of other users
Password hashing: Uses bcrypt for storing passwords securely
Environment secrets must not be committed to repo
