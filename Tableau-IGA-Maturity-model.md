`SELECT 
    maturity_level,
    COUNT(*) AS app_count,
    (SELECT COUNT(*) FROM spt_application 
     WHERE authoritative = 0 OR authoritative IS NULL) AS total_onboarded
FROM (
    SELECT 
        ab.id,
        CASE 
            WHEN ab.id IN (SELECT DISTINCT iri.application 
                           FROM spt_identity_request_item iri
                           JOIN spt_identity_request ir 
                             ON ir.id = iri.identity_request_id
                           WHERE ir.type IN ('AccessRequest','RoleAssignment'))
                 THEN 'L4 - Access Request'
            WHEN ab.id IN (SELECT DISTINCT pp.application 
                           FROM spt_provisioning_plan pp
                           JOIN spt_workflow_case wc 
                             ON wc.id = pp.workflow_case_id
                           WHERE wc.launcher IN ('Joiner','Mover','Leaver','LifecycleEvent'))
                 THEN 'L3 - Lifecycle'
            WHEN ab.id IN (SELECT DISTINCT ci.application 
                           FROM spt_certification_item ci
                           JOIN spt_certification c 
                             ON c.id = ci.certification_id
                           WHERE c.phase = 'End')
                 THEN 'L2 - Governance'
            WHEN ab.id IN (SELECT DISTINCT l.application 
                           FROM spt_link l
                           JOIN spt_task_result t 
                             ON t.target_id = l.application
                           WHERE t.completion_status = 'Success'
                             AND t.type = 'AccountAggregation'
                             AND l.identity_id IS NOT NULL)
                 THEN 'L1 - Visibility'
            ELSE 'L0 - Not Mature'
        END AS maturity_level
    FROM spt_application ab
    WHERE ab.authoritative = 0 OR ab.authoritative IS NULL
) t
GROUP BY maturity_level`