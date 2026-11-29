# Pizza Delivery Manager

A full-stack web application for managing a pizza delivery business: menu, customers, couriers and orders. The frontend is built with Angular and talks to a FastAPI REST API backed by PostgreSQL.


## Features

- **Menu management** – add, edit and delete pizzas (name, size, price, ingredients)
- **Customers** – full CRUD for customer records, with email validation
- **Couriers** – manage delivery staff and their active/inactive status
- **Orders** – create orders with multiple pizzas, assign a courier and track the order status: `PLASATA` → `IN LIVRARE` → `LIVRATA` (or `ANULATA`)
- **Order details** – view the items, quantities and subtotals of each order

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 20, TypeScript, standalone components, Angular Router, services for API calls |
| Backend | Python, FastAPI, Pydantic (data validation), psycopg2 |
| Database | PostgreSQL |

## Data Model

| Entity | Main fields |
|---|---|
| `clienti` | name, date of birth, email, address, phone |
| `pizza` | name, size, price, ingredients |
| `livratori` | name, phone, active |
| `comenzi` | customer, courier, status, total |
| `continut_comanda` | order, pizza, quantity, subtotal |

## API

REST endpoints with full CRUD (`GET`, `POST`, `PUT`, `DELETE`) for each resource:

`/clienti` · `/pizza` · `/livratori` · `/comenzi` · `/continut-comanda`

Interactive API docs are available at `http://localhost:8000/docs` when the backend is running.

## Getting Started

### Prerequisites
- Python 3.10+
- Node.js 20+ and Angular CLI
- PostgreSQL

### 1. Database
Create a PostgreSQL database named `proiect` and run the schema script:
```bash
createdb proiect
psql -d proiect -f database/schema.sql
```

### 2. Backend
```bash
cd pizza-backend
pip install fastapi uvicorn psycopg2-binary "pydantic[email]" python-dotenv
uvicorn main:app --reload
```

### 3. Frontend
```bash
cd pizza-frontend
npm install
ng serve
```
Open `http://localhost:4200`.
