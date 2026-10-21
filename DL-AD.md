# Populating a SailPoint IIQ Workgroup from an Exchange Distribution List

Since the DL lives in **Exchange**, here's the end-to-end approach. Exchange DLs are typically surfaced in IIQ through either the **Exchange connector** or (more commonly) via **Active Directory**, since mail-enabled DLs are AD group objects with Exchange attributes.

---

## Step 1: Confirm How the DL Is Aggregated

Exchange DLs usually appear in IIQ one of two ways:

| Source | DL Appears As |
|--------|---------------|
| **AD Connector** | `group` object with `groupType` indicating distribution/mail-enabled; `member` attribute holds users |
| **Exchange Connector (PowerShell)** | Separate `DistributionGroup` schema with `Members` attribute |

Check in: **Applications → [AD or Exchange] → Schema → group / DistributionGroup**.

> 💡 **Tip:** If the DL is already visible under a user's entitlements (e.g., `memberOf` includes the DL DN), you're set — use that attribute as the driver.

---

## Step 2: Make Sure the DL Is Aggregated as a Managed Attribute

Run a **Group Aggregation** task on the AD or Exchange application so the DL exists as a `ManagedAttribute` in IIQ. Verify under:

**Applications → Entitlement Catalog → search for the DL name**

---

## Step 3: Create the Workgroup Sync Task

Below is a complete **Custom Task** that syncs an Exchange DL (via AD `memberOf`) into an IIQ workgroup.

### TaskDefinition XML

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE TaskDefinition PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<TaskDefinition name="Sync Exchange DL to Workgroup"
                executor="sailpoint.task.BeanShellTaskExecutor"
                resultAction="Delete"
                subType="Generic">
  <Attributes>
    <Map>
      <entry key="dlDN" value="CN=Finance-DL,OU=Distribution Lists,DC=corp,DC=com"/>
      <entry key="workgroupName" value="Finance-Workgroup"/>
      <entry key="applicationName" value="Active Directory"/>
      <entry key="script">
        <value>
          <Script>
            <Source><![CDATA[
import sailpoint.object.*;
import sailpoint.api.*;
import java.util.*;

String dlDN = (String) context.getObjectByName(TaskDefinition.class, 
                "Sync Exchange DL to Workgroup").getArgument("dlDN");
String wgName = "Finance-Workgroup";
String appName = "Active Directory";

// 1. Find the workgroup
Identity workgroup = context.getObjectByName(Identity.class, wgName);
if (workgroup == null || !workgroup.isWorkgroup()) {
    throw new Exception("Workgroup not found: " + wgName);
}

// 2. Find all identities whose AD link has this DL in memberOf
QueryOptions qo = new QueryOptions();
qo.addFilter(Filter.and(
    Filter.eq("links.application.name", appName),
    Filter.containsAll("links.attributes.memberOf", 
        Arrays.asList(dlDN))
));

Set desiredMembers = new HashSet();
Iterator it = context.search(Identity.class, qo);
while (it.hasNext()) {
    desiredMembers.add((Identity) it.next());
}

// 3. Get current workgroup members
QueryOptions qoCurrent = new QueryOptions();
qoCurrent.addFilter(Filter.contains("workgroups", workgroup));
Set currentMembers = new HashSet();
Iterator cit = context.search(Identity.class, qoCurrent);
while (cit.hasNext()) {
    currentMembers.add((Identity) cit.next());
}

// 4. Add new members
int added = 0, removed = 0;
for (Identity id : desiredMembers) {
    if (!currentMembers.contains(id)) {
        List wgs = id.getWorkgroups();
        if (wgs == null) wgs = new ArrayList();
        wgs.add(workgroup);
        id.setWorkgroups(wgs);
        context.saveObject(id);
        added++;
    }
}

// 5. Remove stale members
for (Identity id : currentMembers) {
    if (!desiredMembers.contains(id)) {
        List wgs = id.getWorkgroups();
        wgs.remove(workgroup);
        id.setWorkgroups(wgs);
        context.saveObject(id);
        removed++;
    }
}

context.commitTransaction();
log.info("DL Sync Complete. Added: " + added + ", Removed: " + removed);
            ]]></Source>
          </Script>
        </value>
      </entry>
    </Map>
  </Attributes>
</TaskDefinition>
```

Import via:
```bash
iiq console
> import SyncExchangeDLToWorkgroup.xml
```

Then **schedule it** under *Setup → Tasks → Schedule New Task*.

---

## Step 4: Alternative — Use a Population + Rule (No-Code-ish)

If you prefer not to write a full task:

1. **Create a Population** (Advanced Analytics → Identity Search → Save as Population):
   ```
   Filter: links.application.name = "Active Directory" 
           AND links.attributes.memberOf contains "CN=Finance-DL,OU=...,DC=corp,DC=com"
   ```
2. Create a **small rule** (same logic as above but iterates the population).
3. Hook it into a scheduled task.

---

## Step 5: Keep It Dynamic (Optional)

To make membership update **automatically** whenever the DL changes:

- Enable **Account Aggregation** on AD/Exchange on a schedule (hourly/daily).
- Enable **Identity Refresh** right after aggregation.
- Chain the **DL-to-Workgroup task** to run after Identity Refresh (via a Sequential Task).

Pipeline:
```
AD Account Aggregation → Identity Refresh → Sync DL to Workgroup
```

---

## Gotchas with Exchange DLs

| Issue | Mitigation |
|-------|------------|
| Nested DLs (DL inside DL) | Flatten using PowerShell `Get-DistributionGroupMember -Recursive` through Exchange connector, or expand in rule |
| Dynamic Distribution Groups (DDGs) | `memberOf` is **empty** on users for DDGs — must query Exchange directly via PS connector |
| Contacts / External members | Won't map to IIQ Identities — rule should skip non-Identity members |
| DN changes when DL is moved OU | Use `objectGUID` or `mail` attribute instead of DN as the matching key |

---

## Questions Before Final Tuning

1. Is the DL a **standard distribution group** or a **dynamic distribution group**?
2. Are you using the **AD connector**, **Exchange PowerShell connector**, or both?
3. Does the DL contain **nested groups** you need expanded?
4. Should external contacts / shared mailboxes be ignored?

Share these and I can refine the rule — particularly for DDGs, which need a different approach (PowerShell query at runtime).