# EduCore Smart Campus Learning Platform — Database Showcase

Interactive demo: https://nabila-iftikhar.github.io/showcase/lms/
Demo with sample data — database design by Nabila Iftikhar, MySQL schema included.

## Tables
- **students** (student_id PK, full_name, email UNIQUE, city, enrolled_on)
- **courses** (course_id PK, title, instructor, credit_hours)
- **enrollments** (enrollment_id PK, student_id FK, course_id FK, progress_pct CHECK 0–100)
- **results** (result_id PK, enrollment_id FK, marks, grade)

## Sample Queries
```sql
SELECT s.full_name, c.title, e.progress_pct
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
JOIN courses c ON c.course_id = e.course_id
ORDER BY e.progress_pct DESC;

SELECT c.title, COUNT(*) AS students, AVG(e.progress_pct) AS avg_progress
FROM courses c JOIN enrollments e ON e.course_id = c.course_id
GROUP BY c.title;
```
Tools: MySQL schema design, SQL joins, HTML/CSS/JavaScript demo UI.

## Demo Features
Professional SaaS dashboard UI: sidebar navigation, KPI cards with trends, live charts, searchable/filterable/sortable/paginated data table (24 sample records), add/edit/delete modal forms, status actions, toast notifications, ER diagram, schema tables, sample SQL and normalisation notes. Responsive single-file HTML/CSS/JavaScript, no external dependencies.

## Tech Stack
HTML5 · CSS3 · JavaScript · Bootstrap 5 · MySQL (schema design & SQL queries)
