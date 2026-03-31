# Hibernate HQL Skill 3 - Sorting, Pagination & Aggregates

## Overview
This project demonstrates advanced HQL operations including:
- Sorting (ASC/DESC)
- Pagination
- Aggregate functions (COUNT, MIN, MAX, AVG, SUM)
- GROUP BY operations
- Filtering with WHERE and BETWEEN
- Pattern matching with LIKE

## Technologies
- Java 11
- Hibernate 6.4
- MySQL 8
- Maven

## Setup
1. Open MySQL and create the database:
```sql
CREATE DATABASE inventory_db;
```
2. Update `src/main/resources/hibernate.cfg.xml` with your MySQL password
3. Right-click `ProductDataLoader.java` → Run As → Java Application (run once to insert data)
4. Right-click `HQLDemo.java` → Run As → Java Application

## Tasks Completed
✅ Product entity setup (Task 1)  
✅ Sample data insertion - 8 products (Task 2)  
✅ Sorting by price ASC/DESC (Task 3)  
✅ Sorting by quantity DESC (Task 4)  
✅ Pagination - first 3 and next 3 (Task 5)  
✅ Aggregate: COUNT, MIN, MAX (Task 6)  
✅ GROUP BY with AVG and SUM (Task 7)  
✅ Price range filtering with BETWEEN (Task 8)  
✅ LIKE pattern matching (Task 9)  
✅ Pushed to GitHub with .gitignore (Task 10)  

## Author
[Your Name]
