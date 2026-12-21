```java
import sailpoint.tools.GeneralException;
import sailpoint.tools.Util;

Map transientValues = application.getAttributeValue("transientValues");
List orgList = (List) transientValues.get("orgList");
int idx = ((Integer) transientValues.get("currentIndex")).intValue();
String orgLogin = (String) transientValues.get("currentOrgLogin");

// A 403/404 comes back as a Map, not a list. Fail this org instead of marking it non-SOX.
if (!(processedResponseObject instanceof List)) {
    throw new GeneralException("Unexpected properties response for " + orgLogin);
}

boolean sox = false;
for (Object o : (List) processedResponseObject) {
    Map prop = (Map) o;
    if (prop == null || !"compliance_framework".equals(prop.get("property_name"))) continue;

    Object v = prop.get("value");
    if (v instanceof List) {
        sox = ((List) v).contains("SOX");
    } else {
        sox = "SOX".equalsIgnoreCase(String.valueOf(v));
    }
}

// Accumulate org -> "true"/"false" across the run
Map soxMap = transientValues.get("orgSoxMap") != null
    ? (Map) transientValues.get("orgSoxMap") : new HashMap();
soxMap.put(orgLogin, sox ? "true" : "false");
transientValues.put("orgSoxMap", soxMap);

// Advance to the next org
int next = idx + 1;
transientValues.put("currentIndex", next);
transientValues.put("hasMore", next < orgList.size());
application.setAttribute("transientValues", transientValues);

// Return this org's record
Map rec = new HashMap();
rec.put("name", orgLogin);
rec.put("sox", sox ? "true" : "false");

List data = new ArrayList();
data.add(rec);
Map updatedMapInfo = new HashMap();
updatedMapInfo.put("data", data);
return updatedMapInfo;
```