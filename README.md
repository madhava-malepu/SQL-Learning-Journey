# SQL Learning Journey

## About This Repository

Documentation of SQL concepts, queries, and techniques I use in my data analysis work. As a Data Analyst working with financial reconciliation and operational reporting, I use SQL daily for data extraction, transformation, and analysis.

## SQL Skills Demonstrated

### Data Extraction & Filtering
- SELECT statements with complex WHERE clauses
- Filtering with multiple conditions (AND, OR, IN, BETWEEN)
- Pattern matching with LIKE and wildcards
- NULL handling

### Data Aggregation
- GROUP BY with multiple columns
- HAVING clauses for filtered aggregation
- Aggregate functions: COUNT, SUM, AVG, MIN, MAX
- DISTINCT for unique values

### Joins & Relationships
- INNER JOIN for matching records
- LEFT JOIN for including all records from left table
- Multiple table joins
- Self joins for hierarchical data

### Advanced Techniques
- Subqueries and nested queries
- Common Table Expressions (CTEs)
- Window functions (ROW_NUMBER, RANK, PARTITION BY)
- CASE statements for conditional logic

## Real-World Query Examples

### Financial Reconciliation
```sql
-- Daily transaction summary
SELECT 
    transaction_date,
    payment_method,
    COUNT(*) as transaction_count,
    SUM(amount) as total_amount,
    ROUND(AVG(amount), 2) as average_transaction
FROM transactions
WHERE transaction_date = CURRENT_DATE
GROUP BY transaction_date, payment_method
ORDER BY total_amount DESC;
```

### KPI Calculation
```sql
-- Hotel occupancy rate calculation
SELECT 
    date,
    total_rooms,
    occupied_rooms,
    ROUND((occupied_rooms * 100.0 / total_rooms), 2) as occupancy_rate,
    CASE 
        WHEN (occupied_rooms * 100.0 / total_rooms) >= 90 THEN 'High'
        WHEN (occupied_rooms * 100.0 / total_rooms) >= 70 THEN 'Medium'
        ELSE 'Low'
    END as occupancy_status
FROM daily_operations
ORDER BY date DESC;
```

### Data Quality Checks
```sql
-- Identify duplicate bookings
SELECT 
    booking_id,
    customer_name,
    COUNT(*) as duplicate_count
FROM bookings
GROUP BY booking_id, customer_name
HAVING COUNT(*) > 1
ORDER BY duplicate_count DESC;
```

### Variance Analysis
```sql
-- Compare actual vs forecast performance
WITH monthly_summary AS (
    SELECT 
        YEAR(date) as year,
        MONTH(date) as month,
        SUM(actual_revenue) as actual,
        SUM(forecasted_revenue) as forecast
    FROM revenue_data
    GROUP BY YEAR(date), MONTH(date)
)
SELECT 
    year,
    month,
    actual,
    forecast,
    (actual - forecast) as variance,
    ROUND(((actual - forecast) / forecast) * 100, 2) as variance_percentage
FROM monthly_summary
ORDER BY year DESC, month DESC;
```

## Query Optimization Techniques

- Using indexes effectively
- Avoiding SELECT *
- Limiting result sets
- Using EXPLAIN to analyze query performance
- Proper JOIN order for large tables

## Tools & Environments

- SQL Server Management Studio
- Opera PMS Database (hospitality industry)
- Power BI (DAX for calculated columns)
- Excel Power Query (M language)

## Learning Resources

- **DataCamp** - SQL Fundamentals, Intermediate, and Advanced courses
- **Mode Analytics** - SQL Tutorial and Analytics Training
- **SQLZoo** - Interactive SQL exercises
- **LeetCode** - SQL practice problems (Easy to Hard)
- **HackerRank** - SQL skill certification

## Current Focus

- Advanced window functions for time-series analysis
- Query optimization for large datasets
- Complex CTEs for multi-step transformations
- Integration with Python (pandas + SQLAlchemy)

---

*This repository is continuously updated as I learn new techniques and solve real-world data challenges.*

**Connect with me:**
- 💼 LinkedIn: [linkedin.com/in/madhava-chary-malepu-338ab9252](https://linkedin.com/in/madhava-chary-malepu-338ab9252)
- 📧 Email: malepumadhava12@gmail.com
