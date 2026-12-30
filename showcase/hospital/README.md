# MediCare Smart Healthcare Management Platform — Database Showcase

Interactive demo: https://nabila-iftikhar.github.io/showcase/hospital/
Demo with sample data — database design by Nabila Iftikhar, MySQL schema included.

## Tables
- **patients** (patient_id PK, full_name, age, phone, registered_on)
- **doctors** (doctor_id PK, full_name, department, specialisation)
- **appointments** (appointment_id PK, patient_id FK, doctor_id FK, appt_date, status)
- **billing** (bill_id PK, patient_id FK, amount, paid_status)

## Sample Queries
```sql
SELECT p.full_name, d.full_name AS doctor, a.appt_date
FROM appointments a
JOIN patients p ON p.patient_id = a.patient_id
JOIN doctors d ON d.doctor_id = a.doctor_id
WHERE DATE(a.appt_date) = CURDATE();

SELECT department, COUNT(*) AS appointments
FROM appointments a JOIN doctors d ON d.doctor_id = a.doctor_id
GROUP BY department;
```
Tools: MySQL schema design, SQL joins, HTML/CSS/JavaScript demo UI.

## Demo Features
Professional SaaS dashboard UI: sidebar navigation, KPI cards with trends, live charts, searchable/filterable/sortable/paginated data table (24 sample records), add/edit/delete modal forms, status actions, toast notifications, ER diagram, schema tables, sample SQL and normalisation notes. Responsive single-file HTML/CSS/JavaScript, no external dependencies.

## Tech Stack
HTML5 · CSS3 · JavaScript · Bootstrap 5 · MySQL (schema design & SQL queries)
