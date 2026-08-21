
# SailPoint Application Maturity Query

```sql
SELECT 
    maturity_level,
    COUNT(*) AS app_count,
    (SELECT COUNT(*) FROM spt_application 
     WHERE authoritative = 0 OR authoritative IS NULL) AS total_onboarded
FROM (
    SELECT 
        ab.id,
        CASE 
            -- L4: match by NAME
            WHEN ab.name IN (
                SELECT DISTINCT iri.application 
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir 
                    ON ir.id = iri.identity_request_id
                WHERE ir.type IN ('AccessRequest','AccountsRequest')
                  AND iri.application IS NOT NULL
            ) THEN 'L4 - Access Request'

            -- L3: match by NAME
            WHEN ab.name IN (
                SELECT DISTINCT iri.application 
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir 
                    ON ir.id = iri.identity_request_id
                WHERE ir.type = 'Lifecycle'
                  AND iri.application IS NOT NULL
            ) THEN 'L3 - Lifecycle'

            -- L2: match by NAME (exception_application usually stores name too)
            WHEN ab.name IN (
                SELECT DISTINCT ci.exception_application 
                FROM spt_certification_item ci
                JOIN spt_certification_entity ce 
                    ON ce.id = ci.certification_entity_id
                JOIN spt_certification c 
                    ON c.id = ce.certification_id
                WHERE c.phase = 'End'
                  AND ci.exception_application IS NOT NULL
            ) THEN 'L2 - Governance'

            -- L1: match by ID (spt_link uses IDs)
            WHEN ab.id IN (
                SELECT DISTINCT l.application
                FROM spt_link l
                WHERE l.identity_id IS NOT NULL
            ) THEN 'L1 - Visibility'

            ELSE 'L0 - Not Mature'
        END AS maturity_level
    FROM spt_application ab
    WHERE ab.authoritative = 0 OR ab.authoritative IS NULL
) t
GROUP BY maturity_level
```
