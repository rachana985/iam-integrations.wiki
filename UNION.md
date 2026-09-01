# Unified IAM Metrics Query

> Single MySQL query combining **Application Maturity**, **Access Requests**, and **Access Revocations** into one Tableau data source using `UNION ALL`.

## 📊 Output Columns

| Column | Description |
|--------|-------------|
| `metric_type` | `Maturity` \| `Request` \| `Revocation` |
| `record_id` | Unique ID of the record |
| `application_name` | App involved (NULL for revocations) |
| `event_date` | Date of the event |
| `event_year` | Year of the event |
| `year_quarter` | Formatted as `YYYY-Qx` |
| `category` | Maturity level, request type, or status |

## 🧾 SQL Query

```sql
# 🔐 Unified IAM Metrics Query

> Single MySQL query combining **Application Maturity**, **Access Requests**, and **Access Revocations** into one Tableau data source using `UNION ALL`.

---

## 📊 Output Columns

| Column | Type | Description |
|--------|------|-------------|
| `metric_type` | String | `Maturity` \| `Request` \| `Revocation` |
| `record_id` | String | Unique ID of the record |
| `application_name` | String | App name (populated for Maturity only) |
| `event_date` | Date | Date of the event |
| `event_year` | Integer | Year of the event |
| `year_quarter` | String | Formatted as `YYYY-Qx` |
| `category` | String | Maturity level, request type, or status |

---

## 🧾 SQL Query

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

) AS iam_metrics
```


## ✅ Usage in Tableau

1. Connect to MySQL
2. Drag **New Custom SQL** into canvas
3. Paste the query above
4. Name it: `IAM Metrics`
5. Filter each worksheet by `metric_type` (`Maturity`, `Request`, or `Revocation`)