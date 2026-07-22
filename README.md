# Class 10th Prep — Working Prototype

## Run
Open `index.html` in a browser. No build step is required.

## Demo accounts
- Student: `student@class10prep.local` / `student123`
- Admin: `admin@class10prep.local` / `admin123`

## Included
- Student login persisted in browser storage
- Automatic progress saving
- Mathematics, Science and English syllabus navigation
- Notes, PDF and video resources
- Topic quizzes and admin-created mock tests
- Admin content manager for notes, PDFs and videos
- Admin syllabus manager for chapters/topics
- Admin mock-test creator using JSON questions
- Users/progress overview

## Important for production
This version is a self-contained browser prototype using localStorage. For a real public website with secure accounts, cross-device sync, real file uploads, role-based security and database persistence, connect the same UI to a backend such as Supabase/Firebase or a custom Node/PostgreSQL API. Never store real passwords in localStorage.
