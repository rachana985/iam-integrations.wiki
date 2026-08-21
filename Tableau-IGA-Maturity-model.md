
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
            -- L4: Self-service access request
            WHEN ab.id IN (
                SELECT DISTINCT iri.application 
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir 
                    ON ir.id = iri.identity_request_id
                WHERE ir.type IN ('AccessRequest','RoleAssignment')
                  AND iri.application IS NOT NULL
            ) THEN 'L4 - Access Request'

            -- L3: Lifecycle (JML)
            WHEN ab.id IN (
                SELECT DISTINCT iri.application 
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir 
                    ON ir.id = iri.identity_request_id
                WHERE ir.type = 'LifecycleEvent'
                  AND iri.application IS NOT NULL
            ) THEN 'L3 - Lifecycle'

            -- L2: Included in certifications
            WHEN ab.id IN (
                SELECT DISTINCT ci.exception_application 
                FROM spt_certification_item ci
                JOIN spt_certification_entity ce 
                    ON ce.id = ci.certification_entity_id
                JOIN spt_certification c 
                    ON c.id = ce.certification_id
                WHERE c.phase = 'End'
                  AND ci.exception_application IS NOT NULL
            ) THEN 'L2 - Governance'

            -- L1: Successfully aggregated AND identities correlated
            WHEN ab.id IN (
                SELECT DISTINCT t.target_id 
                FROM spt_task_result t
                WHERE t.type = 'AccountAggregation'
                  AND t.completion_status = 'Success'
                  AND t.target_id IS NOT NULL
            )
            AND ab.id IN (
                SELECT DISTINCT l.application
                FROM spt_link l
                WHERE l.identity_id IS NOT NULL
            )
            THEN 'L1 - Visibility'

            ELSE 'L0 - Not Mature'
        END AS maturity_level
    FROM spt_application ab
    WHERE ab.authoritative = 0 OR ab.authoritative IS NULL
) t
GROUP BY maturity_level
```
