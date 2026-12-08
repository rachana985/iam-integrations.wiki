```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Rule PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Rule name="Rule-PreDelegation-ThousandEyes-ServiceAccounts" type="CertificationPreDelegation" language="beanshell">
  <Description>Routes ThousandEyes service accounts to managers using the Custom mapping object (key: ThousandEyes::nativeId).</Description>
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

String APP_NAME     = "ThousandEyes";
String MAPPING_NAME = "Custom-ServiceAccount-Manager-Mapping";

Custom mapping = context.getObjectByName(Custom.class, MAPPING_NAME);
if (mapping == null) {
    log.error("ThousandEyes PreDelegation: Custom object " + MAPPING_NAME + " not found.");
    return null;
}

String managerName = null;
String matchedAccount = null;

List items = certificationEntity.getItems();
if (items != null) {
    for (Object o : items) {
        CertificationItem item = (CertificationItem) o;
        EntitlementSnapshot snap = item.getExceptionEntitlements();
        if (snap == null) continue;

        if (!APP_NAME.equalsIgnoreCase(snap.getApplication())) continue;

        String nativeId = snap.getNativeIdentity();
        if (nativeId == null) continue;

        managerName = mapping.getString(APP_NAME + "::" + nativeId);
        if (managerName != null) {
            matchedAccount = nativeId;
            break;
        }
    }
}

// No mapping found -> use DEFAULT (if defined)
if (managerName == null) {
    managerName = mapping.getString("DEFAULT");
    if (managerName == null) return null;
}

// Validate the manager, fall back to DEFAULT if invalid
Identity mgr = context.getObjectByName(Identity.class, managerName);
if (mgr == null || (!mgr.isWorkgroup() && mgr.isInactive())) {
    log.warn("ThousandEyes PreDelegation: manager " + managerName + " not found or inactive, using DEFAULT.");
    managerName = mapping.getString("DEFAULT");
    if (managerName == null) return null;
}

Map result = new HashMap();
result.put("recipientName", managerName);
result.put("reassign", Boolean.TRUE);
result.put("description", "ThousandEyes Service Account Review: " + (matchedAccount != null ? matchedAccount : certificationEntity.getIdentity()));
result.put("comments", "Auto-routed based on service account owner list.");
return result;
  ]]></Source>
</Rule>
```