```java
import sailpoint.object.*;
import sailpoint.tools.Util;
import java.util.*;

String appName = "GitHub";
String attrName = "teams";
String soxAttr = "compliance_framework";

Map<String, Boolean> cache = new HashMap<String, Boolean>();
List<Object> toExclude = new ArrayList<Object>();

if (items != null) {
    for (Object o : items) {
        if (!(o instanceof CertificationItem)) continue;
        CertificationItem item = (CertificationItem) o;
        if (!attrName.equals(item.getExceptionAttributeName())) continue;
        if (!appName.equals(item.getExceptionApplicationName())) continue;

        String teamValue = item.getExceptionAttributeValue();
        if (teamValue == null) { toExclude.add(o); continue; }

        Boolean isSox = cache.get(teamValue);
        if (isSox == null) {
            isSox = Boolean.FALSE;
            QueryOptions qo = new QueryOptions();
            qo.addFilter(Filter.eq("application.name", appName));
            qo.addFilter(Filter.eq("attribute", attrName));
            qo.addFilter(Filter.eq("value", teamValue));
            Iterator it = context.search(ManagedAttribute.class, qo);
            try {
                if (it != null && it.hasNext()) {
                    ManagedAttribute ma = (ManagedAttribute) it.next();
                    Object cf = ma.getAttribute(soxAttr);
                    if (cf instanceof List) {
                        for (Object f : (List) cf) {
                            if ("true".equalsIgnoreCase(String.valueOf(f).trim())) { isSox = Boolean.TRUE; break; }
                        }
                    } else if (cf != null) {
                        isSox = Boolean.valueOf("true".equalsIgnoreCase(cf.toString().trim()));
                    }
                }
            } finally {
                Util.flushIterator(it);
            }
            cache.put(teamValue, isSox);
        }
        if (!isSox.booleanValue()) toExclude.add(o);
    }
    for (Object o : toExclude) items.remove(o);
}
return null;
=============================================================================
import sailpoint.object.*;
import sailpoint.tools.Util;
import java.util.*;

String appName = "GitHub";
String repoAttr = "repositories";   // verify this name on the account schema
String orgType = "org";             // the org group object type from the schema

// Build the set of SOX org names once
Set<String> soxOrgs = new HashSet<String>();
QueryOptions oq = new QueryOptions();
oq.addFilter(Filter.eq("application.name", appName));
oq.addFilter(Filter.eq("type", orgType));
Iterator oit = context.search(ManagedAttribute.class, oq);
try {
    while (oit != null && oit.hasNext()) {
        ManagedAttribute ma = (ManagedAttribute) oit.next();
        Object cf = ma.getAttribute("compliance_framework");
        boolean sox = false;
        if (cf instanceof List) {
            for (Object f : (List) cf) {
                if ("true".equalsIgnoreCase(String.valueOf(f).trim())) { sox = true; break; }
            }
        } else if (cf != null) {
            sox = "true".equalsIgnoreCase(cf.toString().trim());
        }
        if (sox) soxOrgs.add(ma.getValue());
    }
} finally {
    Util.flushIterator(oit);
}

List<Object> toExclude = new ArrayList<Object>();
if (items != null) {
    for (Object o : items) {
        if (!(o instanceof CertificationItem)) continue;
        CertificationItem item = (CertificationItem) o;
        if (!repoAttr.equals(item.getExceptionAttributeName())) continue;
        if (!appName.equals(item.getExceptionApplicationName())) continue;

        // Repo value is assumed to look like "org-repo-permission"
        String value = item.getExceptionAttributeValue();
        boolean inSoxOrg = false;
        if (value != null) {
            for (String org : soxOrgs) {
                if (value.startsWith(org + "-")) { inSoxOrg = true; break; }
            }
        }
        if (!inSoxOrg) toExclude.add(o);
    }
    for (Object o : toExclude) items.remove(o);
}
return null;

```