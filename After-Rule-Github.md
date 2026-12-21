```java
//before rule
import sailpoint.tools.GeneralException;
import sailpoint.tools.Util;

Map transientValues = application.getAttributeValue("transientValues");
if (transientValues == null) {
    throw new GeneralException("transientValues not set; run Get Org Install List first");
}

List orgList = (List) transientValues.get("orgList");
Integer idxObj = (Integer) transientValues.get("currentIndex");
int idx = idxObj != null ? idxObj.intValue() : 0;
if (orgList == null || idx >= orgList.size()) {
    throw new GeneralException("No org at index " + idx);
}

Map org = (Map) orgList.get(idx);
String orgLogin = (String) org.get("name");
String token = generateAccessTokenWithId(org.get("id").toString()).replace("\"", "");
if (Util.isNullOrEmpty(token)) {
    throw new GeneralException("No token for org " + orgLogin);
}

// The after rule reads this to record the result against the right org
transientValues.put("currentOrgLogin", orgLogin);
application.setAttribute("transientValues", transientValues);

requestEndPoint.setFullUrl("%%GITHUB_BASE_URL%%/api/v3/orgs/" + orgLogin
    + "/properties/values?per_page=100");

Map headers = requestEndPoint.getHeader();
headers.put("Authorization", "Bearer " + token);
headers.put("Accept", "application/vnd.github+json");
headers.put("X-GitHub-Api-Version", "2022-11-28");
requestEndPoint.setHeader(headers);

return requestEndPoint;

//after rule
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