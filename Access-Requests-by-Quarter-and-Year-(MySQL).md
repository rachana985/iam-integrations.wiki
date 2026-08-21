# Access Requests by Quarter and Year (MySQL)

```sql
SELECT 
    YEAR(FROM_UNIXTIME(ir.created/1000)) AS request_year,
    QUARTER(FROM_UNIXTIME(ir.created/1000)) AS request_quarter,
    CONCAT(YEAR(FROM_UNIXTIME(ir.created/1000)), '-Q', 
           QUARTER(FROM_UNIXTIME(ir.created/1000))) AS year_quarter,
    COUNT(*) AS request_count
FROM spt_identity_request ir
WHERE ir.type IN ('AccessRequest','AccountsRequest')
  AND ir.created IS NOT NULL
GROUP BY YEAR(FROM_UNIXTIME(ir.created/1000)), 
         QUARTER(FROM_UNIXTIME(ir.created/1000))
ORDER BY request_year, request_quarter
```