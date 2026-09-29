```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Rule PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Rule language="beanshell" name="WS - Informatica Before Operation Rule" type="WebServiceBeforeOperationRule">
    <Description>
        Before Operation Rule for Informatica IDMC Web Services Connector.
        Handles:
          - Create User        : POST   /public/core/v3/users
          - Delete User        : DELETE /public/core/v3/users/{userId}
          - Add User Groups    : POST   /public/core/v3/users/{userId}/addGroups
          - Remove User Groups : POST   /public/core/v3/users/{userId}/removeGroups
        firstName / lastName are pulled directly from the Identity.
        URL placeholder replacement is centralized and reusable.
    </Description>
    <Signature returnType="Map">
        <Inputs>
            <Argument name="log"/>
            <Argument name="context"/>
            <Argument name="requestEndPoint"/>
            <Argument name="application"/>
            <Argument name="provisioningPlan"/>
            <Argument name="oldResponseMap"/>
            <Argument name="restClient"/>
        </Inputs>
        <Returns>
            <Argument name="updatedRequestEndPoint"/>
        </Returns>
    </Signature>
    <Source><![CDATA[
        import sailpoint.object.Identity;
        import sailpoint.object.ProvisioningPlan;
        import sailpoint.object.ProvisioningPlan.AccountRequest;
        import sailpoint.object.ProvisioningPlan.AttributeRequest;
        import sailpoint.object.ProvisioningPlan.Operation;
        import sailpoint.tools.Util;
        import org.json.JSONObject;
        import org.json.JSONArray;
        import java.util.Map;
        import java.util.HashMap;
        import java.util.List;
        import java.util.ArrayList;
        import java.util.Iterator;

        log.debug("=== Entering Informatica Before Operation Rule ===");

        // ==========================================================
        // ---------- Reusable Helpers ----------
        // ==========================================================

        /**
         * Replaces all placeholders in a URL using the provided replacements map.
         * Supports both $key$ and {key} placeholder styles.
         */
        String replaceUrlPlaceholders(String urlIn, Map replacements) {
            if (urlIn == null || replacements == null || replacements.isEmpty()) return urlIn;
            String result = urlIn;
            for (Iterator it = replacements.entrySet().iterator(); it.hasNext();) {
                Map.Entry entry = (Map.Entry) it.next();
                String key = (String) entry.getKey();
                Object val = entry.getValue();
                if (val == null || Util.isNullOrEmpty(val.toString())) continue;
                result = result.replace("$" + key + "$", val.toString())
                               .replace("{" + key + "}", val.toString());
            }
            return result;
        }

        Object getAttrValue(AccountRequest ar, String name) {
            AttributeRequest a = (ar != null) ? ar.getAttributeRequest(name) : null;
            return (a != null) ? a.getValue() : null;
        }

        List toList(Object obj) {
            List out = new ArrayList();
            if (obj == null) return out;
            if (obj instanceof List) {
                for (Object o : (List) obj) {
                    if (o != null && Util.isNotNullOrEmpty(o.toString())) out.add(o.toString());
                }
            } else if (Util.isNotNullOrEmpty(obj.toString())) {
                out.add(obj.toString());
            }
            return out;
        }

        JSONArray toJsonArray(List values) {
            JSONArray arr = new JSONArray();
            for (Object v : values) arr.put(v.toString());
            return arr;
        }

        Identity resolveIdentity(ProvisioningPlan plan) {
            if (plan == null || plan.getIdentity() == null) return null;
            String idName = plan.getIdentity().getName();
            if (Util.isNullOrEmpty(idName)) return null;
            return context.getObjectByName(Identity.class, idName);
        }
        
        String resolveGroupName(String groupId, String appName) {
            if (Util.isNullOrEmpty(groupId)) return null;
            try {
                ManagedAttribute ma = ManagedAttributer.get(context, appName, false, "groups", groupId);
                if (ma != null) {
                    // Try attribute 'groupName' first, then displayName, then displayableName
                    Object gn = ma.getAttribute("groupName");
                    if (gn != null && Util.isNotNullOrEmpty(gn.toString())) return gn.toString();
                    if (Util.isNotNullOrEmpty(ma.getDisplayName())) return ma.getDisplayName();
                    if (Util.isNotNullOrEmpty(ma.getDisplayableName())) return ma.getDisplayableName();
                }
                log.warn("Could not resolve groupName for groupId: " + groupId + " (returning ID as fallback)");
            } catch (Exception e) {
                log.error("Error resolving groupName for groupId '" + groupId + "': " + e.getMessage());
            }
            return groupId; // fallback to ID if lookup fails
        }

        /**
         * Resolves a list of groupIds to their corresponding groupNames.
         */
        List resolveGroupNames(List groupIds, String appName) {
            List names = new ArrayList();
            if (groupIds == null) return names;
            for (Object gid : groupIds) {
                String name = resolveGroupName(gid.toString(), appName);
                if (Util.isNotNullOrEmpty(name)) names.add(name);
            }
            return names;
        }



        // ==========================================================
        // ---------- Locate AccountRequest ----------
        // ==========================================================
        AccountRequest accountRequest = null;
        if (provisioningPlan != null
                && provisioningPlan.getAccountRequests() != null
                && !provisioningPlan.getAccountRequests().isEmpty()) {
            accountRequest = provisioningPlan.getAccountRequests().get(0);
        }
        if (accountRequest == null) {
            log.error("No AccountRequest found in provisioning plan");
            return requestEndPoint;
        }

        Operation op       = accountRequest.getOperation();
        String    nativeId = accountRequest.getNativeIdentity();

        // ==========================================================
        // ---------- 1. URL placeholder replacement (top-level) ----
        // ==========================================================
        Map placeholders = new HashMap();
        placeholders.put("userId", nativeId);
        // Future placeholders can be added here, e.g.:
        // placeholders.put("groupId", someGroupId);

        String url = replaceUrlPlaceholders(requestEndPoint.getFullUrl(), placeholders);
        requestEndPoint.setFullUrl(url);
        String urlLower = (url != null) ? url.toLowerCase() : "";

        log.debug("Operation: " + op + ", NativeIdentity: " + nativeId + ", URL: " + url);

        // ==========================================================
        // ---------- 2. Common headers -----------------------------
        // ==========================================================
        Map headers = requestEndPoint.getHeader();
        if (headers == null) headers = new HashMap();
        headers.put("Content-Type", "application/json");
        headers.put("Accept", "application/json");
        requestEndPoint.setHeader(headers);

        // ==========================================================
        // ---------- 3. Build body per operation -------------------
        // ==========================================================
        String body = null;

        if (Operation.Create.equals(op)) {
            log.debug("Processing CREATE");

            Identity identity = resolveIdentity(provisioningPlan);
            if (identity == null) {
                log.warn("Could not resolve Identity for plan; firstName/lastName may be blank");
            }

            String firstName = (identity != null) ? identity.getFirstname() : null;
            String lastName  = (identity != null) ? identity.getLastname()  : null;
            String email     = (String) getAttrValue(accountRequest, "email");
            String name      = (String) getAttrValue(accountRequest, "name");
            List   groupIds  = toList(getAttrValue(accountRequest, "groups"));

            if (Util.isNullOrEmpty(email) && identity != null) email = identity.getEmail();
            if (Util.isNullOrEmpty(name)) {
                name = Util.isNotNullOrEmpty(nativeId) ? nativeId
                        : (identity != null ? identity.getName() : null);
            }

            JSONObject json = new JSONObject();
            if (Util.isNotNullOrEmpty(name))      json.put("name", name);
            if (Util.isNotNullOrEmpty(firstName)) json.put("firstName", firstName);
            if (Util.isNotNullOrEmpty(lastName))  json.put("lastName", lastName);
            if (Util.isNotNullOrEmpty(email))     json.put("email", email);
            if (!groupIds.isEmpty())              json.put("groups", toJsonArray(groupIds));

            body = json.toString();
        }
        else if (Operation.Delete.equals(op)) {
            log.debug("Processing DELETE");
            body = "";
        }
        else if (Operation.Modify.equals(op)) {
            log.debug("Processing MODIFY");

            boolean isAdd    = urlLower.contains("addgroups");
            boolean isRemove = urlLower.contains("removegroups");

            List targetGroups = new ArrayList();
            List attrRequests = accountRequest.getAttributeRequests();
            if (attrRequests != null) {
                for (AttributeRequest ar : attrRequests) {
                    if (!"groups".equalsIgnoreCase(ar.getName())) continue;
                    Operation attrOp = ar.getOperation();

                    if (isAdd && (Operation.Add.equals(attrOp) || Operation.Set.equals(attrOp))) {
                        targetGroups.addAll(toList(ar.getValue()));
                    } else if (isRemove && Operation.Remove.equals(attrOp)) {
                        targetGroups.addAll(toList(ar.getValue()));
                    }
                }
            }
            // Resolve groupIds -> groupNames
            List targetGroupNames = resolveGroupNames(targetGroupIds, appName);
            log.debug("Resolved group names for MODIFY: " + targetGroupNames);

            if (!targetGroupNames.isEmpty()) {
                JSONObject json = new JSONObject();
                json.put("groups", toJsonArray(targetGroupNames));
                body = json.toString();
            } else {
                log.warn("MODIFY called but no matching groups found for URL: " + url);
                body = "";
            }
        }

        if (body != null) {
            requestEndPoint.setBody(body);
            log.debug("Request Body: " + body);
        }

        log.debug("=== Exiting Informatica Before Operation Rule ===");
        return requestEndPoint;
    ]]></Source>
</Rule>
```