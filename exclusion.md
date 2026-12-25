```java
import sailpoint.object.*;
import sailpoint.tools.Util;
import java.util.*;

String appName = "GitHub";
String teamAttr = "teams";
String repoAttr = "repositories";
String soxAttr = "compliance_framework";

Map soxCache = new HashMap();
List excludeList = new ArrayList();
int total = 0;
int excluded = 0;

if (items != null) {
    for (Iterator it = items.iterator(); it.hasNext();) {
        total++;
        Certifiable certifiable = (Certifiable) it.next();
        if (!(certifiable instanceof CertificationItem)) continue;
        CertificationItem item = (CertificationItem) certifiable;

        if (!appName.equals(item.getExceptionApplicationName())) continue;
        String attr = item.getExceptionAttributeName();
        String value = item.getExceptionAttributeValue();
        if (value == null) continue;
        if (!teamAttr.equals(attr) && !repoAttr.equals(attr)) continue;

        // Maintainer teams are always excluded
        if (teamAttr.equals(attr) && value.toLowerCase().endsWith("-maintainers")) {
            excludeList.add(certifiable);
            excluded++;
            continue;
        }

        // SOX lookup for this team or repo, cached per value
        String cacheKey = attr + "|" + value;
        Boolean isSox = (Boolean) soxCache.get(cacheKey);
        if (isSox == null) {
            isSox = Boolean.FALSE; // not found = not confirmed SOX

            QueryOptions qo = new QueryOptions();
            qo.addFilter(Filter.eq("application.name", appName));
            qo.addFilter(Filter.eq("attribute", attr));
            qo.addFilter(Filter.eq("value", value));

            Iterator mit = context.search(ManagedAttribute.class, qo);
            try {
                if (mit != null && mit.hasNext()) {
                    ManagedAttribute ma = (ManagedAttribute) mit.next();
                    Object cf = ma.getAttribute(soxAttr);
                    if (cf instanceof List) {
                        for (Iterator fi = ((List) cf).iterator(); fi.hasNext();) {
                            if ("true".equalsIgnoreCase(String.valueOf(fi.next()).trim())) {
                                isSox = Boolean.TRUE;
                                break;
                            }
                        }
                    } else if (cf != null) {
                        isSox = Boolean.valueOf("true".equalsIgnoreCase(cf.toString().trim()));
                    }
                }
            } finally {
                Util.flushIterator(mit);
            }
            soxCache.put(cacheKey, isSox);
        }

        if (!isSox.booleanValue()) {
            excludeList.add(certifiable);
            excluded++;
        }
    }

    items.removeAll(excludeList);
    itemsToExclude.addAll(excludeList);
}

return (excluded == 0) ? null
    : "Excluded " + excluded + " of " + total + " GitHub team and repo items";

```