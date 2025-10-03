# Mini OLAP System – DSA2040A_OLAP_Assignment

## Project Description

This project implements a basic OLAP system using SQLite (for ROLAP), Pandas (for MOLAP), and a hybrid approach (HOLAP). It demonstrates OLAP operations like Slice, Dice, Roll-Up, and Drill-Down on a star schema dataset involving product sales.

---

##  Schema

### Fact Table: `sales`
- sale_id
- date
- product_id
- quantity
- revenue

### Dimension Tables:
- `products`: product_id, category, name, price
- `dates`: date, year, quarter, month

---

##  OLAP Architectures Implemented

###  ROLAP (SQL):
- Average revenue by category
- Total sales by year
- Best-selling product in each category

###  MOLAP (Pandas Pivot Table):
- Revenue cube by Category × Year

###  HOLAP:
- SQL data fetch + Pandas aggregation (e.g., revenue summary by year-category)

---

## OLAP Operations

| Operation    | Description                                       |
|--------------|---------------------------------------------------|
| Slice        | Filter sales for 2024 only                        |
| Dice         | Filter Q1 2024 for Electronics                    |
| Roll-Up      | Aggregation from product → category → year        |
| Drill-Down   | Breakdown from year → quarter → month             |

---

##  Visualizations

- Bar plot: Revenue by Category per Year
- Heatmap: Revenue by Category × Year

---

##  Deliverables

- `olap_assignment.ipynb` → All code + output
- `README.md` → Documentation
