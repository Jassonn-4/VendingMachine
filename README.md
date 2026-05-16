# Vending Machine Company Database System

## Project Description

This project implements a relational database system for a fictional vending machine company. The system manages vending machines, their locations, products, transactions, employees, and supplier details. The implementation includes table creation, data insertion, SQL queries, views, and triggers to maintain data integrity and automate operations.

---

## Files and Structure

### `schema.sql`

All `CREATE TABLE` statements (14 tables).

### `insert_data.sql`

All `INSERT INTO` values (locations, products, transactions, logs, etc.).

### `queries.sql`

All 18 `SELECT` queries to retrieve and report data from the database.

### `triggers.sql`

All 3 triggers:

- `Sub_on_Transaction`
- `Add_on_Inventory_Log`
- `Process_Restock`

### `test_cases.sql`

The testing inserts for the triggers + verification queries.

---

## Testing Instructions

1. Run `schema.sql` to create the database tables.
2. Run `insert_data.sql` to populate the tables with sample data.
3. Run `queries.sql` to execute data analysis and reports.
4. Run `triggers.sql` to install inventory management automation.
5. Run `test_cases.sql` to test trigger functionality and view results.
