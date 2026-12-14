# Lost & Found Platform

A web-based application designed to help users report lost belongings, publish found items, and manage item-related information through a centralized platform.

## Project Overview

The Lost & Found Platform provides a centralized system where users can report lost or found items. It includes user authentication, role-based access control, item management, group management, and administrative functionality.

The project is developed using React, TypeScript, FastAPI, and PostgreSQL. It is being migrated to Amazon Web Services (AWS) to improve its cloud deployment, scalability, and long-term sustainability.

## Key Features

- User registration and login
- Authentication and authorization
- Role-Based Access Control (RBAC)
- Create, view, update, and delete item reports
- Lost and found item categorization
- Group management
- Administrative dashboard
- Database integration
- Security and audit-related functionality

## Technologies Used

### Frontend
- React
- TypeScript
- Vite
- CSS

### Backend
- Python
- FastAPI
- REST API
- Psycopg

### Database
- PostgreSQL
- Supabase (existing database)

### Cloud
- Amazon Web Services (AWS) — migration target

## Project Structure

```text
Lost-Found-Platform/
├── backend/
│   ├── admin/
│   ├── auth/
│   ├── crud/
│   ├── models/
│   ├── routers/
│   ├── services/
│   ├── tests/
│   ├── main.py
│   ├── requirements.txt
│   └── schemas.py
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── types/
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── index.html
│   └── package.json
├── docs/
│   ├── FINAL_REPORT.md
│   ├── PRD.md
│   ├── SRS.md
│   └── TDD.md
├── README.md
├── LICENSE
└── vercel.json
```

## Requirements

- Python 3.10+
- Node.js 22+
- npm
- PostgreSQL database

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/tasfia-tarin/Lost-Found-Platform.git
cd Lost-Found-Platform
```

### 2. Backend Setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Configure the required environment variables in a local `.env` file. Never upload credentials or secret keys to GitHub.

Start the backend:

```bash
fastapi dev main.py
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Documentation

When the backend is running, interactive API documentation is available at:

```text
http://localhost:8000/api/docs
```

## Cloud Migration Objective

The project is being migrated to Amazon Web Services (AWS).

The migration aims to improve:

- Application availability
- Scalability
- Database reliability
- Deployment flexibility
- Long-term operational sustainability

The final AWS architecture, deployment configuration, and migration steps will be documented as part of the project submission.

## Security

- Authentication and authorization
- Role-Based Access Control
- Environment-based configuration
- Protected database credentials
- Secret files