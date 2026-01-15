# API Endpoints

## Authentication
- POST /api/auth/signup - Create new user
- POST /api/auth/login - User login
- POST /api/auth/logout - User logout

## Students
- GET /api/students/:id - Get student profile
- PUT /api/students/:id - Update student profile

## Subjects
- GET /api/subjects - List all subjects
- GET /api/subjects/:id - Get subject details

## Topics
- GET /api/topics - List topics by grade
- GET /api/topics/:id - Get topic content

## Practice
- POST /api/practice/start - Start practice session
- POST /api/practice/submit - Submit answers
- GET /api/practice/feedback - Get AI feedback

## Progress
- GET /api/progress/:student_id - Get student progress
- GET /api/reports/weekly/:student_id - Weekly report

## Status Check
- GET / - Health check (currently returns {"status": "ok"})

## To Be Implemented
All endpoints above are planned for Phase 1-3
