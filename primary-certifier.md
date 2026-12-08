```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Rule PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Rule name="Rule-Certifier-ThousandEyes-ServiceAccounts" type="Certifier" language="beanshell">
  <Description>
    Targeted Certification certifier rule for ThousandEyes service accounts.
    Looks up the account Native Identity in Custom-ServiceAccount-Manager-Mapping
    (key format: ThousandEyes::nativeId). Returns an Identity or Workgroup name.
    Falls back to the DEFAULT entry if no valid mapping is found.
  </Description>
  <Source><![CDATA[
import sailpoint.object.*;
import sailpoint.api.IdentityService;
import java.util.*;

String APP_NAME     = "ThousandEyes";
String MAPPING_NAME = "Custom-ServiceAccount-Manager-Mapping";

// ---------- Load mapping ----------
Custom mapping = context.getObjectByName(Custom.class, MAPPING_NAME);
if (mapping == null) {
    log.error("ThousandEyes Certifier: Custom object " + MAPPING_NAME + " not found.");
    return null;
}

// ---------- Return name only if it is an active user or a workgroup ----------
String validCertifier(String name) {
    if (name == null) return null;
    Identity c = context.getObjectByName(Identity.class, name);
    if (c == null) return null;
    if (!c.isWorkgroup() && c.isInactive()) return null;
    return c.getName();
}

// ---------- Safely read optional inputs ----------
Object item = null;
if (certifiable != void && certifiable != null) item = certifiable;

Identity ident = null;
if (entity != void && entity instanceof Identity)              ident = (Identity) entity;
else if (identity != void && identity instanceof Identity)     ident = (Identity) identity;
else if (item instanceof Identity)                             ident = (Identity) item;

// ---------- Collect ThousandEyes native identities ----------
List nativeIds = new ArrayList();

// Item level: account passed as EntitlementGroup
if (item instanceof EntitlementGroup) {
    EntitlementGroup eg = (EntitlementGroup) item;
    if (APP_NAME.equalsIgnoreCase(eg.getApplicationName()) && eg.getNativeIdentity() != null) {
        nativeIds.add(eg.getNativeIdentity());
    }
}
// Item level: account passed as Link
else if (item instanceof Link) {
    Link lk = (Link) item;
    if (APP_NAME.equalsIgnoreCase(lk.getApplicationName()) && lk.getNativeIdentity() != null) {
        nativeIds.add(lk.getNativeIdentity());
    }
}

// Entity level fallback: all ThousandEyes accounts of the identity
if (nativeIds.isEmpty() && ident != null) {
    Application app = context.getObjectByName(Application.class, APP_NAME);
    if (app != null) {
        List links = new IdentityService(context).getLinks(ident, app);
        if (links != null) {
            for (Object l : links) {
                String nid = ((Link) l).getNativeIdentity();
                if (nid != null) nativeIds.add(nid);
            }
        }
    }
}

// ---------- Look up certifier ----------
for (Object n : nativeIds) {
    String mapped = mapping.getString(APP_NAME + "::" + n);
    if (mapped == null) continue;

    String certifier = validCertifier(mapped);
    if (certifier != null) {
        if (log.isDebugEnabled()) log.debug("ThousandEyes Certifier: " + n + " -> " + certifier);
        return certifier;
    }
    log.warn("ThousandEyes Certifier: mapped certifier [" + mapped + "] for " + n + " is missing or inactive. Using DEFAULT.");
    break;
}

// ---------- Fallback ----------
String fallback = validCertifier(mapping.getString("DEFAULT"));
if (fallback == null) {
    log.warn("ThousandEyes Certifier: no valid mapping or DEFAULT for " +
             (ident != null ? ident.getName() : "unknown entity") + ". Backup certifier will be used.");
}
return fallback;
  ]]></Source>
</Rule>
```xml