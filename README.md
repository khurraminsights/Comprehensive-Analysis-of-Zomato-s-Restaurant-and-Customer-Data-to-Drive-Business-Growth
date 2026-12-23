# Zomato-inspired restaurant and customer analytics | SQL case study

A SQL query-design exercise for restaurant performance, order behavior, delivery operations and referral networks. **Independent educational scenario; no company data or deployment is established.**

[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [Project index](https://github.com/khurraminsights/Portfolio-) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)

## Business objective

Design reporting queries that could help a food-delivery business understand item demand, customer activity, service performance and referral relationships. This repository is a **documentation-only query notebook**: it contains SQL examples and a schema illustration, but no database creation script, seed dataset or independently reproduced results.

## Analytical coverage

| Business question | SQL approach |
|---|---|
| Which dishes are most ordered at a restaurant? | Filter by restaurant, aggregate quantity, rank with TOP |
| Which users bought from more than three restaurants? | COUNT(DISTINCT RestaurantID), HAVING |
| Which restaurants have the highest order value? | GROUP BY and comparison with overall AVG |
| How does cuisine revenue vary? | SUM grouped by cuisine |
| How do restaurants rank within cities? | RANK() OVER (PARTITION BY City...) |
| Which dishes lead each restaurant? | CTE with partitioned ranking |
| Which dishes does each active user order most? | Month and user grouping with ranking |
| Which referral paths exist? | Recursive CTE |
| Which restaurants have shorter delivery times? | AVG and ORDER BY |

## Selected T-SQL examples

These patterns use the illustrative table names from the original notebook; adapt them to a real validated schema before running.

```sql
-- Item demand in units, not distinct orders
SELECT TOP (5) DishName, SUM(Quantity) AS UnitsOrdered
FROM Orders
WHERE RestaurantID = 'R101'
GROUP BY DishName
ORDER BY UnitsOrdered DESC;

-- Restaurants by city and recorded order value
WITH RevenueByCity AS (
  SELECT RestaurantID, City, SUM(Amount) AS RecordedValue
  FROM CityOrders
  GROUP BY RestaurantID, City
)
SELECT RestaurantID, City, RecordedValue,
       RANK() OVER (PARTITION BY City ORDER BY RecordedValue DESC) AS CityRank
FROM RevenueByCity;
```

<details>
<summary>Additional query patterns from the original notebook</summary>

```sql
-- Recent orders for one user
SELECT * FROM UserOrders
WHERE UserID = 'U123' AND OrderDate >= DATEADD(DAY, -30, GETDATE());

-- Recorded amount across all records in the last rolling month
SELECT SUM(Amount) AS RecordedValue
FROM RestaurantRevenue
WHERE OrderDate >= DATEADD(MONTH, -1, GETDATE());

-- Rating comparison with sample size
SELECT TOP (10) RestaurantID, AVG(CAST(Rating AS decimal(10,2))) AS AverageRating,
       COUNT(Rating) AS ReviewCount
FROM Ratings GROUP BY RestaurantID
ORDER BY AverageRating DESC;

-- Users ordering from more than three distinct restaurants
SELECT UserID FROM Orders
GROUP BY UserID HAVING COUNT(DISTINCT RestaurantID) > 3;

-- Above-average recorded amount per row
WITH RestaurantAverage AS (
  SELECT RestaurantID, AVG(Amount) AS AvgValue
  FROM RestaurantRevenue GROUP BY RestaurantID
)
SELECT RestaurantID, AvgValue FROM RestaurantAverage
WHERE AvgValue > (SELECT AVG(Amount) FROM RestaurantRevenue);

-- Cuisine comparison
SELECT Cuisine, SUM(Amount) AS RecordedValue
FROM CuisineOrders GROUP BY Cuisine ORDER BY RecordedValue DESC;

-- Current calendar month and reporting bands (illustrative thresholds)
SELECT RestaurantID, SUM(Amount) AS RecordedMonthlyValue,
       CASE WHEN SUM(Amount) > 300 THEN 'High'
            WHEN SUM(Amount) >=150 THEN 'Medium' ELSE 'Low' END AS ValueBand
FROM RestaurantRevenue
WHERE OrderDate >= DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)
  AND OrderDate < DATEADD(MONTH, 1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1))
GROUP BY RestaurantID;

-- Most ordered dishes within each restaurant, including ties
WITH RankedDishes AS (
  SELECT RestaurantID, DishName, SUM(Quantity) AS TotalQuantity,
         RANK() OVER (PARTITION BY RestaurantID ORDER BY SUM(Quantity) DESC) AS DishRank
  FROM Orders WHERE City = 'New York'
  GROUP BY RestaurantID, DishName
)
SELECT RestaurantID, DishName, TotalQuantity FROM RankedDishes WHERE DishRank <= 3;

-- Monthly distinct active users (separate from individual favorite dishes)
SELECT DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1) AS MonthStart,
       COUNT(DISTINCT UserID) AS ActiveUsers
FROM Orders
WHERE OrderDate >= DATEADD(MONTH, -6, GETDATE())
GROUP BY DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1)
ORDER BY MonthStart;

-- Average delivery time with record count
SELECT TOP (5) RestaurantID, AVG(CAST(DeliveryTime AS decimal(10,2))) AS AvgDeliveryTime,
       COUNT(DeliveryTime) AS DeliveryCount
FROM DeliveryTimes GROUP BY RestaurantID ORDER BY AvgDeliveryTime;
```

The referral example in the prior notebook uses a recursive CTE to walk a referral hierarchy; the schema and cycle-handling rules are not supplied. Confirm graph constraints before running recursive traversal.

</details>

## Measurement and quality considerations

- Revenue must use one defined grain and include only eligible completed, non-refunded orders. Unit quantities are not order counts.
- Compare average ratings alongside review volume; a few reviews can distort rankings.
- A monthly active-user KPI needs a distinct user count per month; the original dish-ranking example instead returns favorite dishes per user-month.
- Monthly date filters should include the year or explicit date boundaries; filtering only MONTH() mixes years.
- Recursive referral queries should prevent cycles and repeated paths before measuring indirect referrals.
- No source records are supplied here; cuisine rankings, flash-sale uplift and customer churn conclusions cannot be verified.

## Next steps for reproducibility

Publish an anonymized or clearly simulated dataset and executable schema, define primary and foreign keys, run the notebook in SQL Server, and add expected results and data-quality checks. Only then use outputs for operational recommendations.

**Skills illustrated:** aggregation, window functions, CTEs, scalar subqueries, segmentation and KPI definition.

<details>
<summary>Original project previews</summary>

![DALL·E 2025-02-05 04 35 36 - A vibrant and professional cover image in a 16_9 aspect ratio representing Zomato and its association with food, restaurants, and dining experiences  ](https://github.com/user-attachments/assets/583bef2f-b0df-4b51-acdc-585e49100089)

![SCHEMA](https://github.com/user-attachments/assets/c9ab1a94-37ac-48dc-a6d6-a311f64382b5)

</details>

---

**Khurram Naveed** | Independent analytics portfolio
