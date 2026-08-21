# Revocations by Quarter and Year (MySQL)

```sql
SELECT 
    YEAR(FROM_UNIXTIME(ca.created/1000)) AS revoke_year,
    QUARTER(FROM_UNIXTIME(ca.created/1000)) AS revoke_quarter,
    CONCAT(YEAR(FROM_UNIXTIME(ca.created/1000)), '-Q', 
           QUARTER(FROM_UNIXTIME(ca.created/1000))) AS year_quarter,
    COUNT(*) AS revocation_count
FROM spt_certification_action ca
WHERE ca.status = 'Remediated'
  AND ca.created IS NOT NULL
GROUP BY YEAR(FROM_UNIXTIME(ca.created/1000)), 
         QUARTER(FROM_UNIXTIME(ca.created/1000))
ORDER BY revoke_year, revoke_quarter
```