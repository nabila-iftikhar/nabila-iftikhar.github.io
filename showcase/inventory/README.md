# StockPro Enterprise Inventory & Supply Chain Platform — Database Showcase

Interactive demo: https://nabila-iftikhar.github.io/showcase/inventory/
Demo with sample data — database design by Nabila Iftikhar, MySQL schema included.

## Tables
- **products** (product_id PK, sku UNIQUE, name, category, price, stock_qty)
- **suppliers** (supplier_id PK, name, city, phone)
- **orders** (order_id PK, supplier_id FK, order_date, total_amount)
- **order_items** (item_id PK, order_id FK, product_id FK, qty, unit_price)

## Sample Queries
```sql
SELECT sku, name, stock_qty FROM products
WHERE stock_qty < 20 ORDER BY stock_qty ASC;

SELECT category, SUM(price * stock_qty) AS stock_value
FROM products GROUP BY category;
```
Tools: MySQL schema design, SQL reporting, HTML/CSS/JavaScript demo UI.

## Demo Features
Professional SaaS dashboard UI: sidebar navigation, KPI cards with trends, live charts, searchable/filterable/sortable/paginated data table (24 sample records), add/edit/delete modal forms, status actions, toast notifications, ER diagram, schema tables, sample SQL and normalisation notes. Responsive single-file HTML/CSS/JavaScript, no external dependencies.

## Tech Stack
HTML5 · CSS3 · JavaScript · Bootstrap 5 · MySQL (schema design & SQL queries)
