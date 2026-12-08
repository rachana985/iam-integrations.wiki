```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Rule PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Rule name="Rule-PreDelegation-ServiceAccount-StaticList" type="CertificationPreDelegation" language="beanshell">
  <Description>Routes ownerless service accounts to managers defined in a static Custom mapping.</Description>
  <Signature returnType="Map">
    <Inputs>
      <Argument name="context"/>
      <Argument name="log"/>
      <Argument name="certification"/>
      <Argument name="certificationEntity"/>
      <Argument name="certContext"/>
      <Argument name="state"/>
    </Inputs>
  </Signature>
  <Source><![CDATA[
import sailpoint.object.*;
import java.util.*;

String MAPPING_NAME = "Custom-ServiceAccount-Manager-Mapping";

Custom mapping = context.getObjectByName(Custom.class, MAPPING_NAME);
if (mapping == null) {
    log.error("Mapping object " + MAPPING_NAME + " not found.");
    return null;
}

String managerName = null;
String matchedAccount = null;

// Look through the accounts in this certification entity
List items = certificationEntity.getItems();
if (items != null) {
    for (Object o : items) {
        CertificationItem item = (CertificationItem) o;
        EntitlementSnapshot snap = item.getExceptionEntitlements();
        if (snap == null) continue;

        String app     = snap.getApplication();
        String account = snap.getNativeIdentity();
        String display = snap.getDisplayName();   // e.g. sAMAccountName when nativeIdentity is a DN

        // 1. App-specific match (nativeIdentity, then display name)
        managerName = mapping.getString(app + "::" + account);
        if (managerName == null && display != null)
            managerName = mapping.getString(app + "::" + display);

        // 2. Account-name-only match
        if (managerName == null) managerName = mapping.getString(account);
        if (managerName == null && display != null) managerName = mapping.getString(display);

        if (managerName != null) {
            matchedAccount = app + " / " + (display != null ? display : account);
            break;
        }
    }
}

// 3. Fallback
String reason;
if (managerName != null) {
    reason = "Static mapping for " + matchedAccount;
} else {
    managerName = mapping.getString("DEFAULT");
    reason = "Account not in static list - routed to default certifier";
}

if (managerName == null) return null;

// Validate the manager exists and is active
Identity mgr = context.getObjectByName(Identity.class, managerName);
if (mgr == null || (!mgr.isWorkgroup() && mgr.isInactive())) {
    log.warn("Manager " + managerName + " not found or inactive; using DEFAULT.");
    managerName = mapping.getString("DEFAULT");
    reason = "Mapped manager invalid - routed to default certifier";
}

// Skip if already assigned to this certifier
List current = certification.getCertifiers();
if (current != null && current.contains(managerName)) return null;

Map result = new HashMap();
result.put("recipientName", managerName);
result.put("reassign", Boolean.TRUE);
result.put("description", "Service Account Review: " + certificationEntity.getIdentity());
result.put("comments", "Auto-routed. " + reason);
return result;
  ]]></Source>
</Rule>
```