```sql
WITH acct AS (
    SELECT l.display_name AS service_account,
           l.native_identity,
           ExtractValue(l.attributes, '/Attributes/Map/entry[@key="<your extensionAttribute name>"]/@value') AS ext_attr_value
    FROM identityiq.spt_link l
    JOIN identityiq.spt_application a ON l.application = a.id
    WHERE a.name = '<your AD application name>'
      AND l.display_name LIKE '%-s'
      AND l.native_identity LIKE '%OU=<your OU>%'
),
acct_cn AS (
    SELECT service_account, native_identity, ext_attr_value,
           TRIM(SUBSTRING(ext_attr_value, LENGTH('<prefix>') + 1)) AS group_cn   -- ADJUST: no prefix? use TRIM(ext_attr_value)
    FROM acct
)
SELECT ac.service_account,
       ac.native_identity,
       ac.ext_attr_value,
       ent.value AS group_dn,
       dl.value  AS team_dl_dn,
       dl.displayable_name AS team_dl_name,
       i.name AS member_id,
       i.display_name AS member_name,
       i.email AS member_email
FROM acct_cn ac
JOIN identityiq.spt_managed_attribute ent
     ON SUBSTRING_INDEX(SUBSTRING(ent.value, 4), ',', 1) = ac.group_cn
JOIN identityiq.spt_application ea ON ent.application = ea.id
JOIN identityiq.<your_inheritance_table> inh ON inh.inherits_from = ent.id
JOIN identityiq.spt_managed_attribute dl ON dl.id = inh.<your_dl_id_column>
JOIN identityiq.spt_identity_entitlement ie
     ON ie.application = dl.application
    AND ie.name = 'memberOf'
    AND ie.value = dl.value
JOIN identityiq.spt_identity i ON i.id = ie.identity_id
WHERE ea.name = '<your AD application name>'
  AND i.manager_status = 1
ORDER BY ac.service_account, dl.value, i.display_name;
```