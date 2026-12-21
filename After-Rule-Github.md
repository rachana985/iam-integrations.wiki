```java
import sailpoint.tools.GeneralException;

Map transientValues = application.getAttributeValue("transientValues");
List orgList = (List) transientValues.get("orgList");
int idx = ((Integer) transientValues.get("currentIndex")).intValue();
String orgLogin = (String) transientValues.get("currentOrgLogin");

// A 403/404 comes back as a Map, not a list. Fail this org instead of recording empty values.
if (!(processedResponseObject instanceof List)) {
    throw new GeneralException("Unexpected properties response for " + orgLogin);
}

// Collect compliance_framework as a list; accepts a List or a single String value
List frameworks = new ArrayList();
for (Object o : (List) processedResponseObject) {
    Map prop = (Map) o;
    if (prop == null || !"compliance_framework".equals(prop.get("property_name"))) continue;

    Object v = prop.get("value");
    if (v instanceof List) {
        for (Object f : (List) v) {
            if (f != null) frameworks.add(f.toString());
        }
    } else if (v != null) {
        frameworks.add(v.toString());
    }
}

// Accumulate org -> frameworks across the run
Map frameworkMap = transientValues.get("orgFrameworkMap") != null
    ? (Map) transientValues.get("orgFrameworkMap") : new HashMap();
frameworkMap.put(orgLogin, frameworks);
transientValues.put("orgFrameworkMap", frameworkMap);

// Advance to the next org
int next = idx + 1;
transientValues.put("currentIndex", next);
transientValues.put("hasMore", next < orgList.size());
application.setAttribute("transientValues", transientValues);

// Return this org's record
Map rec = new HashMap();
rec.put("name", orgLogin);
rec.put("compliance_framework", frameworks);

List data = new ArrayList();
data.add(rec);
Map updatedMapInfo = new HashMap();
updatedMapInfo.put("data", data);
return updatedMapInfo;
```