# LibraSys Digital Library & Circulation Platform — Database Showcase

Interactive demo: https://nabila-iftikhar.github.io/showcase/library/
Demo with sample data — database design by Nabila Iftikhar, MySQL schema included.

## Tables
- **books** (book_id PK, title, author, category, copies)
- **members** (member_id PK, full_name, email UNIQUE, joined_on)
- **loans** (loan_id PK, book_id FK, member_id FK, issue_date, due_date, return_date)

## Sample Queries
```sql
SELECT b.title, m.full_name, DATEDIFF(CURDATE(), l.due_date) AS days_overdue
FROM loans l
JOIN books b ON b.book_id = l.book_id
JOIN members m ON m.member_id = l.member_id
WHERE l.return_date IS NULL AND l.due_date < CURDATE();
```
Tools: MySQL schema design, SQL joins, HTML/CSS/JavaScript demo UI.

## Demo Features
Professional SaaS dashboard UI: sidebar navigation, KPI cards with trends, live charts, searchable/filterable/sortable/paginated data table (24 sample records), add/edit/delete modal forms, status actions, toast notifications, ER diagram, schema tables, sample SQL and normalisation notes. Responsive single-file HTML/CSS/JavaScript, no external dependencies.

## Tech Stack
HTML5 · CSS3 · JavaScript · Bootstrap 5 · MySQL (schema design & SQL queries)
