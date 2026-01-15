# Architecture Documentation

## System Overview
Learning Platform - AI-powered adaptive education system

## Tech Stack
- Frontend: Next.js 16, React 19, TypeScript, Tailwind CSS
- Backend: FastAPI (Python 3.14)
- Database: PostgreSQL (to be set up)
- AI: Claude API

## Folder Structure
```
learning-platform/
├── backend/
│   ├── app/
│   │   ├── models/       # Database models
│   │   ├── routes/       # API endpoints
│   │   ├── services/     # Business logic
│   │   ├── utils/        # Helper functions
│   │   ├── main.py       # FastAPI app
│   │   ├── config.py     # Configuration
│   │   └── database.py   # DB connection
│   ├── tests/
│   ├── venv/
│   └── requirements.txt
├── frontend/
│   ├── app/              # Next.js pages
│   ├── components/       # React components
│   ├── lib/              # Utilities
│   └── public/           # Static assets
├── docs/
│   ├── architecture.md
│   ├── database-schema.md
│   ├── api-endpoints.md
│   └── learning-notes.md
└── scripts/
```

## Current Status
- ✅ Backend structure created
- ✅ Frontend initialized
- ⏳ Database pending
- ⏳ Authentication pending
