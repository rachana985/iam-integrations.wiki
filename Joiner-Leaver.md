 ```sql
```sql
SELECT * FROM (

SELECT 
    'Maturity' AS metric_type,
    ab.id AS record_id,
    ab.name AS application_name,
    FROM_UNIXTIME(ab.created/1000) AS event_date,
    YEAR(FROM_UNIXTIME(ab.created/1000)) AS event_year,
    CONCAT(YEAR(FROM_UNIXTIME(ab.created/1000)), '-Q', QUARTER(FROM_UNIXTIME(ab.created/1000))) AS year_quarter,
    CASE 
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
            WHERE ir.type IN ('AccessRequest','AccountsRequest')
        ) THEN 'L4 - Access Request'
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
            WHERE ir.type = 'Lifecycle'
        ) THEN 'L3 - Lifecycle'
        WHEN ab.name IN (
            SELECT DISTINCT ci.exception_application 
            FROM spt_certification_item ci
            JOIN spt_certification_entity ce ON ce.id = ci.certification_entity_id
            JOIN spt_certification c ON c.id = ce.certification_id
            WHERE c.phase = 'End'
        ) THEN 'L2 - Governance'
        WHEN ab.id IN (
            SELECT DISTINCT l.application FROM spt_link l WHERE l.identity_id IS NOT NULL
        ) THEN 'L1 - Visibility'
        ELSE 'L0 - Not Mature'
    END AS category
FROM spt_application ab
WHERE ab.authoritative = 0 OR ab.authoritative IS NULL

UNION ALL

SELECT 
    'Request' AS metric_type,
    ir.id AS record_id,
    CAST(NULL AS CHAR) AS application_name,
    FROM_UNIXTIME(ir.created/1000) AS event_date,
    YEAR(FROM_UNIXTIME(ir.created/1000)) AS event_year,
    CONCAT(YEAR(FROM_UNIXTIME(ir.created/1000)), '-Q', QUARTER(FROM_UNIXTIME(ir.created/1000))) AS year_quarter,
    ir.type AS category
FROM spt_identity_request ir
WHERE ir.type IN ('AccessRequest','AccountsRequest')
  AND ir.created IS NOT NULL

UNION ALL

SELECT 
    'Revocation' AS metric_type,
    ca.id AS record_id,
    CAST(NULL AS CHAR) AS application_name,
    FROM_UNIXTIME(ca.created/1000) AS event_date,
    YEAR(FROM_UNIXTIME(ca.created/1000)) AS event_year,
    CONCAT(YEAR(FROM_UNIXTIME(ca.created/1000)), '-Q', QUARTER(FROM_UNIXTIME(ca.created/1000))) AS year_quarter,
    ca.status AS category
FROM spt_certification_action ca
WHERE ca.status = 'Remediated'
  AND ca.created IS NOT NULL

UNION ALL

SELECT 
    'Joiner' AS metric_type,
    MIN(pt.id) AS record_id,
    pt.name AS application_name,
    FROM_UNIXTIME(MIN(pt.created)/1000) AS event_date,
    YEAR(FROM_UNIXTIME(MIN(pt.created)/1000)) AS event_year,
    CONCAT(YEAR(FROM_UNIXTIME(MIN(pt.created)/1000)), '-Q', QUARTER(FROM_UNIXTIME(MIN(pt.created)/1000))) AS year_quarter,
    'Create' AS category
FROM spt_provisioning_transaction pt
WHERE pt.source = 'RapidSetup'
  AND pt.operation = 'Create'
  AND pt.created IS NOT NULL
GROUP BY pt.name

UNION ALL

SELECT 
    'Leaver' AS metric_type,
    MIN(pt.id) AS record_id,
    pt.name AS application_name,
    FROM_UNIXTIME(MIN(pt.created)/1000) AS event_date,
    YEAR(FROM_UNIXTIME(MIN(pt.created)/1000)) AS event_year,
    CONCAT(YEAR(FROM_UNIXTIME(MIN(pt.created)/1000)), '-Q', QUARTER(FROM_UNIXTIME(MIN(pt.created)/1000))) AS year_quarter,
    'Disable/Delete' AS category
FROM spt_provisioning_transaction pt
WHERE pt.source = 'RapidSetup'
  AND pt.operation IN ('Disable','Delete')
  AND pt.created IS NOT NULL
GROUP BY pt.name

) AS iam_metrics
```
```