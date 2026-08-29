Excellent approach! This is the **right architectural decision** — automating metadata sync via triggers ensures your dashboard always reflects the latest applications. Let me design this properly.

## 🎯 Solution Architecture

```
┌─────────────────────┐         ┌──────────────────────┐
│   spt_application   │────────▶│    app_metadata      │
│   (SailPoint)       │ Trigger │    (Custom)          │
│                     │  Auto   │                      │
│ - id                │  Sync   │ - app_id             │
│ - name              │         │ - app_name           │
│ - created           │         │ - organization ◀── Manual entry
│ - authoritative     │         │ - tier         ◀── Manual entry
└─────────────────────┘         │ - impl_status  ◀── Manual entry
                                │ - onboarding_date    │
                                │ - last_synced        │
                                └──────────────────────┘
```

**Strategy:** Trigger auto-inserts new apps with defaults; you manually update org/tier/status later via a simple UI or SQL.

## 📋 Step 1: Create the Metadata Table

```sql
CREATE TABLE app_metadata (
    app_id VARCHAR(32) PRIMARY KEY,
    app_name VARCHAR(255) NOT NULL,
    organization VARCHAR(100) DEFAULT 'Unassigned',
    tier VARCHAR(20) DEFAULT 'Untiered',
    implementation_status VARCHAR(50) DEFAULT 'Planned',
    app_owner VARCHAR(100) DEFAULT NULL,
    business_criticality VARCHAR(20) DEFAULT 'Medium',
    onboarding_date DATETIME DEFAULT NULL,
    last_synced DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP 
                          ON UPDATE CURRENT_TIMESTAMP,
    is_active TINYINT(1) DEFAULT 1,
    
    -- Constraints for data quality
    CONSTRAINT chk_tier CHECK (tier IN ('Tier 1', 'Tier 2', 'Tier 3', 'Untiered')),
    CONSTRAINT chk_status CHECK (implementation_status IN 
        ('Planned', 'In Progress', 'Completed', 'On Hold', 'Deprecated')),
    CONSTRAINT chk_criticality CHECK (business_criticality IN 
        ('Critical', 'High', 'Medium', 'Low')),
    
    -- Indexes for Tableau join performance
    INDEX idx_app_name (app_name),
    INDEX idx_organization (organization),
    INDEX idx_tier (tier),
    INDEX idx_status (implementation_status)
);
```

## 📥 Step 2: Initial Data Load (One-Time Backfill)

Before triggers can help with new apps, backfill existing ones:

```sql
INSERT INTO app_metadata (app_id, app_name, onboarding_date, last_synced)
SELECT 
    ab.id,
    ab.name,
    FROM_UNIXTIME(ab.created/1000),
    NOW()
FROM spt_application ab
WHERE (ab.authoritative = 0 OR ab.authoritative IS NULL)
  AND ab.id NOT IN (SELECT app_id FROM app_metadata);
```

✅ **Verify:**
```sql
SELECT COUNT(*) FROM app_metadata;
SELECT COUNT(*) FROM spt_application WHERE authoritative = 0 OR authoritative IS NULL;
-- Both should match
```

## ⚙️ Step 3: Create Triggers

### 🟢 Trigger 1: AFTER INSERT (New app added to SailPoint)

```sql
DELIMITER $$

CREATE TRIGGER trg_app_metadata_insert
AFTER INSERT ON spt_application
FOR EACH ROW
BEGIN
    -- Only sync non-authoritative apps (business apps, not identity sources)
    IF (NEW.authoritative = 0 OR NEW.authoritative IS NULL) THEN
        INSERT INTO app_metadata (
            app_id, 
            app_name, 
            onboarding_date, 
            last_synced,
            organization,
            tier,
            implementation_status
        )
        VALUES (
            NEW.id,
            NEW.name,
            FROM_UNIXTIME(NEW.created/1000),
            NOW(),
            'Unassigned',      -- Default, update manually later
            'Untiered',        -- Default
            'Planned'          -- Default
        )
        ON DUPLICATE KEY UPDATE
            app_name = NEW.name,
            last_synced = NOW();
    END IF;
END$$

DELIMITER ;
```

### 🟡 Trigger 2: AFTER UPDATE (App renamed or modified)

```sql
DELIMITER $$

CREATE TRIGGER trg_app_metadata_update
AFTER UPDATE ON spt_application
FOR EACH ROW
BEGIN
    -- If name changed, sync it
    IF NEW.name != OLD.name OR NEW.authoritative != OLD.authoritative THEN
        
        -- If it became non-authoritative, ensure it exists in metadata
        IF (NEW.authoritative = 0 OR NEW.authoritative IS NULL) THEN
            INSERT INTO app_metadata (
                app_id, app_name, onboarding_date, last_synced
            )
            VALUES (
                NEW.id, 
                NEW.name, 
                FROM_UNIXTIME(NEW.created/1000), 
                NOW()
            )
            ON DUPLICATE KEY UPDATE
                app_name = NEW.name,
                last_synced = NOW();
        END IF;
        
    END IF;
END$$

DELIMITER ;
```

### 🔴 Trigger 3: AFTER DELETE (App removed - soft delete recommended)

```sql
DELIMITER $$

CREATE TRIGGER trg_app_metadata_delete
AFTER DELETE ON spt_application
FOR EACH ROW
BEGIN
    -- Soft delete: mark inactive instead of hard delete
    -- Preserves historical dashboard data
    UPDATE app_metadata 
    SET is_active = 0,
        last_synced = NOW()
    WHERE app_id = OLD.id;
END$$

DELIMITER ;
```

## 🔐 Step 4: Permissions Check

Ensure your MySQL user has these privileges:

```sql
-- Check current privileges
SHOW GRANTS FOR CURRENT_USER();

-- If needed, request from DBA:
GRANT CREATE, ALTER, TRIGGER, INSERT, UPDATE, DELETE, SELECT 
ON your_database.* TO 'your_user'@'%';
```

⚠️ **Trigger creation typically requires `SUPER` or `TRIGGER` privilege.**

## 🧪 Step 5: Test the Triggers

### Test Insert Trigger:
```sql
-- Simulate a new app in SailPoint (test carefully!)
-- Better: Wait for actual sync from SailPoint

-- Verify triggers are active
SHOW TRIGGERS WHERE `Table` = 'spt_application';

-- Check metadata table after any SailPoint sync
SELECT * FROM app_metadata 
ORDER BY created_at DESC 
LIMIT 10;
```

### Test the Sync Health:
```sql
-- Find apps in SailPoint but NOT in metadata (should be zero)
SELECT ab.id, ab.name
FROM spt_application ab
LEFT JOIN app_metadata am ON ab.id = am.app_id
WHERE (ab.authoritative = 0 OR ab.authoritative IS NULL)
  AND am.app_id IS NULL;
```

## 📊 Step 6: Updated Custom SQL for Tableau

Now your queries become **much more powerful**:

### 🚀 Enhanced Maturity Query (with Org/Tier)
```sql
SELECT 
    ab.id AS app_id,
    ab.name AS application_name,
    am.organization,
    am.tier,
    am.implementation_status,
    am.business_criticality,
    am.app_owner,
    FROM_UNIXTIME(ab.created/1000) AS app_created_date,
    YEAR(FROM_UNIXTIME(ab.created/1000)) AS onboarding_year,
    QUARTER(FROM_UNIXTIME(ab.created/1000)) AS onboarding_quarter,
    CONCAT(YEAR(FROM_UNIXTIME(ab.created/1000)), '-Q', 
           QUARTER(FROM_UNIXTIME(ab.created/1000))) AS onboarding_year_quarter,
    CASE 
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
            WHERE ir.type IN ('AccessRequest','AccountsRequest')
              AND iri.application IS NOT NULL
        ) THEN 'L4 - Access Request'
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
            WHERE ir.type = 'Lifecycle' AND iri.application IS NOT NULL
        ) THEN 'L3 - Lifecycle'
        WHEN ab.name IN (
            SELECT DISTINCT ci.exception_application 
            FROM spt_certification_item ci
            JOIN spt_certification_entity ce ON ce.id = ci.certification_entity_id
            JOIN spt_certification c ON c.id = ce.certification_id
            WHERE c.phase = 'End' AND ci.exception_application IS NOT NULL
        ) THEN 'L2 - Governance'
        WHEN ab.id IN (
            SELECT DISTINCT l.application FROM spt_link l
            WHERE l.identity_id IS NOT NULL
        ) THEN 'L1 - Visibility'
        ELSE 'L0 - Not Mature'
    END AS maturity_level
FROM spt_application ab
INNER JOIN app_metadata am ON ab.id = am.app_id
WHERE (ab.authoritative = 0 OR ab.authoritative IS NULL)
  AND am.is_active = 1
```

## 🖥️ Step 7: How to Update Metadata (Post-Sync)

Since org/tier/status need manual entry, here are 3 options:

### Option A: Direct SQL Updates (Simplest)
```sql
UPDATE app_metadata 
SET organization = 'Finance', 
    tier = 'Tier 1', 
    implementation_status = 'Completed',
    app_owner = 'John Doe'
WHERE app_name = 'SAP Finance';
```

### Option B: Bulk Update via CSV
```sql
-- Create a temp staging table, load CSV, then update
CREATE TEMPORARY TABLE metadata_updates (
    app_name VARCHAR(255),
    organization VARCHAR(100),
    tier VARCHAR(20),
    implementation_status VARCHAR(50)
);

-- Load your CSV into metadata_updates
-- Then:
UPDATE app_metadata am
INNER JOIN metadata_updates mu ON am.app_name = mu.app_name
SET am.organization = mu.organization,
    am.tier = mu.tier,
    am.implementation_status = mu.implementation_status;
```

### Option C: Build a Simple Web Form (Long-term)
A small PHP/Python Flask app for non-technical users to update metadata.

## 📋 Step 8: Monitoring & Maintenance

### Weekly Health Check Query:
```sql
-- Dashboard: Metadata completeness
SELECT 
    COUNT(*) AS total_apps,
    SUM(CASE WHEN organization = 'Unassigned' THEN 1 ELSE 0 END) AS missing_org,
    SUM(CASE WHEN tier = 'Untiered' THEN 1 ELSE 0 END) AS missing_tier,
    SUM(CASE WHEN implementation_status = 'Planned' THEN 1 ELSE 0 END) AS still_planned,
    ROUND(SUM(CASE WHEN organization != 'Unassigned' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS pct_org_complete
FROM app_metadata
WHERE is_active = 1;
```

Add this as a **KPI card in Tableau** — shows metadata quality to leadership!

## ⚠️ Important Considerations

### 🚨 Risks of Triggers on SailPoint Tables

1. **SailPoint upgrades** may drop/alter tables → triggers can break
2. **Performance impact** – Triggers add overhead to INSERT/UPDATE
3. **Vendor support** – Custom modifications may void support

### ✅ Safer Alternative: Scheduled Sync Instead

Instead of triggers, use a **scheduled event** (safer, non-invasive):

```sql
-- Enable event scheduler
SET GLOBAL event_scheduler = ON;

-- Create a scheduled sync (runs every hour)
DELIMITER $$

CREATE EVENT evt_sync_app_metadata
ON SCHEDULE EVERY 1 HOUR
DO
BEGIN
    -- Insert new apps
    INSERT INTO app_metadata (app_id, app_name, onboarding_date, last_synced)
    SELECT 
        ab.id, 
        ab.name, 
        FROM_UNIXTIME(ab.created/1000), 
        NOW()
    FROM spt_application ab
    LEFT JOIN app_metadata am ON ab.id = am.app_id
    WHERE (ab.authoritative = 0 OR ab.authoritative IS NULL)
      AND am.app_id IS NULL;
    
    