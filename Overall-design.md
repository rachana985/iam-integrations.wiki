Excellent work! Your SQL queries are well-structured and you clearly understand the SailPoint schema. Now let me help you build this into a proper Tableau dashboard.

## 🎯 What You Have vs What You Need

### ✅ You Have:
1. **Access Requests** by Year/Quarter
2. **Access Revocations** by Year/Quarter  
3. **Application Maturity** (L0-L4 model) - Excellent framework!

### ❌ You're Missing:
- **Organization info** (no org data in SailPoint tables)
- **Application onboarding by Tier**
- **Implementation Status**

## 💡 Strategy: Work with What You Have + Enhance

Since org info isn't in SailPoint, let's use a **hybrid approach**:

### Option 1: Create a Lookup Table in MySQL (Recommended)
Ask your DBA to create a simple mapping table:

```sql
CREATE TABLE app_metadata (
    app_id VARCHAR(50) PRIMARY KEY,
    app_name VARCHAR(255),
    organization VARCHAR(100),
    tier VARCHAR(20),           -- Tier 1, Tier 2, Tier 3
    onboarding_date DATE,
    implementation_status VARCHAR(50),
    app_owner VARCHAR(100)
);
```

Then JOIN it with `spt_application` on `app_id` or `app_name`.

### Option 2: Upload a Supplemental Excel File
In Tableau Web, you can **blend** MySQL data with an uploaded Excel file containing org/tier mapping.

## 🏗️ Building Dashboard with 3 Custom SQL Data Sources

You essentially have **3 separate datasets**. In Tableau, treat each as a **separate data source** within the same workbook.

### Data Source 1: Access Requests (Your Query 1)
### Data Source 2: Access Revocations (Your Query 2)  
### Data Source 3: Application Maturity (Your Query 3)

## 🔧 Step 1: Optimize Your SQL Queries for Tableau

### 🔴 Issue with Current Queries
They're **pre-aggregated**, which limits Tableau's flexibility. Let me suggest **raw queries** so Tableau can aggregate dynamically.

### ✨ Improved Query 1: Access Requests (Raw Level)
```sql
SELECT 
    ir.id AS request_id,
    ir.type AS request_type,
    FROM_UNIXTIME(ir.created/1000) AS request_date,
    YEAR(FROM_UNIXTIME(ir.created/1000)) AS request_year,
    QUARTER(FROM_UNIXTIME(ir.created/1000)) AS request_quarter,
    CONCAT(YEAR(FROM_UNIXTIME(ir.created/1000)), '-Q', 
           QUARTER(FROM_UNIXTIME(ir.created/1000))) AS year_quarter,
    iri.application AS application_name
FROM spt_identity_request ir
LEFT JOIN spt_identity_request_item iri 
    ON ir.id = iri.identity_request_id
WHERE ir.type IN ('AccessRequest','AccountsRequest')
  AND ir.created IS NOT NULL
```

**Why this is better:**
- Tableau can filter by application, year, quarter dynamically
- You can slice by request_type
- Enables drill-down capability

### ✨ Improved Query 2: Access Revocations (Raw Level)
```sql
SELECT 
    ca.id AS action_id,
    ca.status,
    FROM_UNIXTIME(ca.created/1000) AS revoke_date,
    YEAR(FROM_UNIXTIME(ca.created/1000)) AS revoke_year,
    QUARTER(FROM_UNIXTIME(ca.created/1000)) AS revoke_quarter,
    CONCAT(YEAR(FROM_UNIXTIME(ca.created/1000)), '-Q', 
           QUARTER(FROM_UNIXTIME(ca.created/1000))) AS year_quarter
FROM spt_certification_action ca
WHERE ca.status = 'Remediated'
  AND ca.created IS NOT NULL
```

### ✨ Improved Query 3: Application Maturity (with App Details)
```sql
SELECT 
    ab.id AS app_id,
    ab.name AS application_name,
    FROM_UNIXTIME(ab.created/1000) AS app_created_date,
    YEAR(FROM_UNIXTIME(ab.created/1000)) AS onboarding_year,
    QUARTER(FROM_UNIXTIME(ab.created/1000)) AS onboarding_quarter,
    CASE 
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir 
                ON ir.id = iri.identity_request_id
            WHERE ir.type IN ('AccessRequest','AccountsRequest')
              AND iri.application IS NOT NULL
        ) THEN 'L4 - Access Request'
        WHEN ab.name IN (
            SELECT DISTINCT iri.application 
            FROM spt_identity_request_item iri
            JOIN spt_identity_request ir 
                ON ir.id = iri.identity_request_id
            WHERE ir.type = 'Lifecycle'
              AND iri.application IS NOT NULL
        ) THEN 'L3 - Lifecycle'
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
        WHEN ab.id IN (
            SELECT DISTINCT l.application
            FROM spt_link l
            WHERE l.identity_id IS NOT NULL
        ) THEN 'L1 - Visibility'
        ELSE 'L0 - Not Mature'
    END AS maturity_level
FROM spt_application ab
WHERE ab.authoritative = 0 OR ab.authoritative IS NULL
```

**Why this is better:**
- Now shows **per-app maturity** (not just counts)
- Includes **onboarding date** for tier/timeline analysis
- Can JOIN with your future `app_metadata` table for org/tier info

## 📊 Step 2: Add Data Sources in Tableau Web

1. **Create Workbook** → Connect to MySQL
2. Data Source tab → **New Custom SQL** → Paste Query 1 → Name it `Access Requests`
3. Click **"Data" menu** → **"New Data Source"** → New Custom SQL → Query 2 → Name `Access Revocations`
4. Repeat for Query 3 → Name `Application Maturity`

You'll see 3 data sources on the left panel.

## 🎨 Step 3: Build Worksheets from Each Data Source

### Worksheet 1: Access Requests Trend
**Data Source:** Access Requests
- **Columns:** `year_quarter`
- **Rows:** `COUNT(request_id)` 
- **Marks:** Line chart
- **Color:** By `request_type`

### Worksheet 2: Access Revocations Trend
**Data Source:** Access Revocations
- **Columns:** `year_quarter`
- **Rows:** `COUNT(action_id)`
- **Marks:** Bar chart

### Worksheet 3: Requests vs Revocations (Combined View)
**Approach:** Use **Data Blending**
- Primary: Access Requests
- Secondary: Access Revocations
- **Blend on:** `year_quarter`
- Create dual-axis chart

### Worksheet 4: Maturity Distribution
**Data Source:** Application Maturity
- **Columns:** `maturity_level`
- **Rows:** `COUNT(app_id)`
- **Marks:** Bar chart, colored by maturity level
- **Sort:** By maturity level (L0 → L4)

### Worksheet 5: Maturity Pyramid (Visual Impact)
- **Rows:** `maturity_level` (sorted L4→L0)
- **Columns:** `COUNT(app_id)`
- **Marks:** Horizontal bar
- Creates a **funnel/pyramid effect** — great for executives!

### Worksheet 6: KPI Cards
Create separate sheets for:
- **Total Applications** (COUNT of app_id)
- **% Mature (L3+L4)** – Calculated field
- **Total Requests YTD**
- **Total Revocations YTD**

## 🧮 Step 4: Key Calculated Fields

**On Application Maturity data source:**
```
// Is Mature Flag
[Is Mature] = IF [maturity_level] IN ("L3 - Lifecycle", "L4 - Access Request") 
              THEN 1 ELSE 0 END

// % Mature
[% Mature] = SUM([Is Mature]) / COUNT([app_id])

// Maturity Score (for weighted average)
[Maturity Score] = 
CASE LEFT([maturity_level], 2)
    WHEN "L0" THEN 0
    WHEN "L1" THEN 1
    WHEN "L2" THEN 2
    WHEN "L3" THEN 3
    WHEN "L4" THEN 4
END
```

**On Access Requests:**
```
// Current Year Flag
[Is Current Year] = YEAR([request_date]) = YEAR(TODAY())

// YTD Requests
[YTD Requests] = SUM(IF [Is Current Year] THEN 1 ELSE 0 END)
```

## 🏢 Step 5: Handling the "Organization" Gap

Until org data is added, use these workarounds:

### Workaround 1: Application Name Pattern
If your apps follow naming conventions (e.g., `FIN_App1`, `HR_App2`):
```
[Organization] = 
CASE LEFT([application_name], 3)
    WHEN "FIN" THEN "Finance"
    WHEN "HR_" THEN "Human Resources"
    WHEN "IT_" THEN "IT"
    ELSE "Other"
END
```

### Workaround 2: Excel Mapping File
1. Create `app_org_mapping.xlsx`:
   | application_name | organization | tier |
   |------------------|--------------|------|
   | App1 | Finance | Tier 1 |
   | App2 | HR | Tier 2 |

2. In Tableau: **Data → Add Data Source → Upload Excel**
3. **Relate** to Maturity data source on `application_name`

### Workaround 3: Push for Metadata Table
This is the **long-term right solution**. Draft a request to your SailPoint admin:

> "To enable executive reporting, we need an `app_metadata` table with: app_id, organization, tier, onboarding_date, implementation_status. This will allow us to slice IAM metrics by business unit for leadership visibility."

## 📋 Step 6: Executive-Ready Dashboard Layout (Given Your Data)

```
┌─────────────────────────────────────────────────────────┐
│  🎯 SAILPOINT PROGRAM DASHBOARD                         │
├─────────────────────────────────────────────────────────┤
│  [Total Apps: 250]  [% Mature: 45%]  [YTD Req: 3,200]   │
│                                       [YTD Rev: 890]     │
├─────────────────────────────────────────────────────────┤
│  Application Maturity Distribution (Pyramid)            │
│  L4 ████████░░░░  45                                    │
│  L3 ██████████░░  67                                    │
│  L2 ████░░░░░░░░  25                                    │
│  L1 ██████░░░░░░  38                                    │
│  L0 ████████████  75                                    │
├─────────────────────────────────────────────────────────┤
│  Access Requests Trend  │  Revocations Trend            │
│  (Line by Quarter)      │  (Bar by Quarter)             │
├─────────────────────────────────────────────────────────┤
│  Requests vs Revocations by Quarter (Dual Axis)         │
└─────────────────────────────────────────────────────────┘
   Filters: Year
```

## ✅ Your Immediate Next Steps

1. **Test the improved queries** in MySQL Workbench first — validate row counts
2. **Add all 3 as Custom SQL data sources** in Tableau
3. **Build the 6 worksheets** listed above
4. **Talk to SailPoint admin** about the `app_metadata` table
5. **Meanwhile**, create a simple Excel mapping for orgs/tiers

---

## 🙋 Questions to Move Forward:

1. **Do your applications have naming conventions** that indicate the org?
2. **Can you get an Excel list** from stakeholders mapping apps to orgs/tiers?
3. **Do you want me to write the Excel template structure** for the mapping?
4. **Should we build the first worksheet together** step-by-step?

Which one shall we tackle next? 🚀

```sql
SELECT
    ab.id AS app_id,
    ab.name AS application_name,
    FROM_UNIXTIME(ab.created/1000) AS app_created_date,
    YEAR(FROM_UNIXTIME(ab.created/1000)) AS onboarding_year,
    QUARTER(FROM_UNIXTIME(ab.created/1000)) AS onboarding_quarter,
    CASE
        -- L4: access requests happened OR requests are configured
        WHEN ab.name IN (
                SELECT DISTINCT iri.application
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
                WHERE ir.type IN ('AccessRequest','AccountsRequest')
                  AND iri.application IS NOT NULL
             )
          OR (COALESCE(ab.features_string,'') LIKE '%PROVISIONING%'
              AND EXISTS (SELECT 1 FROM spt_managed_attribute ma
                          WHERE ma.application = ab.id
                            AND ma.requestable = 1))
        THEN 'L4 - Access Request'

        -- L3: lifecycle requests happened OR app is configured in Rapid Setup
        WHEN ab.name IN (
                SELECT DISTINCT iri.application
                FROM spt_identity_request_item iri
                JOIN spt_identity_request ir ON ir.id = iri.identity_request_id
                WHERE ir.type = 'Lifecycle'
                  AND iri.application IS NOT NULL
             )
          OR EXISTS (SELECT 1 FROM spt_configuration c
                     WHERE c.name = 'RapidSetup'
                       AND c.attributes LIKE CONCAT('%', ab.name, '%'))
        THEN 'L3 - Lifecycle'

        -- L2: certified in a finished certification OR entitlements are cataloged
        WHEN ab.name IN (
                SELECT DISTINCT ci.exception_application
                FROM spt_certification_item ci
                JOIN spt_certification_entity ce ON ce.id = ci.certification_entity_id
                JOIN spt_certification c ON c.id = ce.certification_id
                WHERE c.phase = 'End'
                  AND ci.exception_application IS NOT NULL
             )
          OR EXISTS (SELECT 1 FROM spt_managed_attribute ma
                     WHERE ma.application = ab.id)
        THEN 'L2 - Governance'

        -- L1: accounts are linked to identities OR an aggregation task targets the app
        WHEN ab.id IN (
                SELECT DISTINCT l.application
                FROM spt_link l
                WHERE l.identity_id IS NOT NULL
             )
          OR EXISTS (SELECT 1 FROM spt_task_definition td
                     WHERE td.type = 'Account Aggregation'
                       AND td.arguments LIKE CONCAT('%', ab.name, '%'))
        THEN 'L1 - Visibility'

        ELSE 'L0 - Not Mature'
    END AS maturity_level
FROM spt_application ab
WHERE ab.authoritative = 0 OR ab.authoritative IS NULL;
```