# Revocations by Quarter and Year (MySQL)

```sql
SELECT 
    YEAR(ci.modified) AS revoke_year,
    QUARTER(ci.modified) AS revoke_quarter,
    CONCAT(YEAR(ci.modified), '-Q', QUARTER(ci.modified)) AS year_quarter,
    COUNT(*) AS revocation_count
FROM spt_certification_item ci
JOIN spt_certification_entity ce 
    ON ce.id = ci.certification_entity_id
JOIN spt_certification c 
    ON c.id = ce.certification_id
WHERE ci.summary_status = 'Remediated'
  AND ci.modified IS NOT NULL
GROUP BY YEAR(ci.modified), QUARTER(ci.modified)
ORDER BY revoke_year, revoke_quarter
```