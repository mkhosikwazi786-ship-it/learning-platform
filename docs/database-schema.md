# Database Schema

## Tables (Planned)

### users
- id (PRIMARY KEY)
- email (UNIQUE)
- password_hash
- role (student/parent/guest)
- created_at
- subscription_status

### students
- id (PRIMARY KEY)
- user_id (FOREIGN KEY)
- name
- grade_level
- parent_id (FOREIGN KEY)
- created_at

### subjects
- id (PRIMARY KEY)
- name (Maths/English)
- description
- color_code

### topics
- id (PRIMARY KEY)
- subject_id (FOREIGN KEY)
- name
- grade_level
- theory_content
- context_content
- examples
- color_code

### practice_sessions
- id (PRIMARY KEY)
- student_id (FOREIGN KEY)
- topic_id (FOREIGN KEY)
- started_at
- completed_at
- score

### progress
- id (PRIMARY KEY)
- student_id (FOREIGN KEY)
- topic_id (FOREIGN KEY)
- mastery_level (0-100)
- strengths (JSON)
- weaknesses (JSON)
- last_practiced

## To Be Implemented
Phase 2 of development
