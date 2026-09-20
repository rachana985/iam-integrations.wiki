<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Rule PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Rule language="beanshell" name="Qualys-WebService-AfterRule" type="WebServiceAfterOperationRule">

  <Description>
    Handles Qualys legacy XML responses:
    - Strips external DTD reference (fixes accessExternalDTD SAXParseException)
    - Parses XML with XXE-safe parser settings
    - Flattens nested CONTACT_INFO elements to top-level attributes
    - Unwraps CDATA content automatically
    - Derives IIQDisabled from USER_STATUS
    - Returns List of Maps compatible with IIQ aggregation
  </Description>

  <Signature returnType="List">
    <Inputs>
      <Argument name="log" type="org.apache.commons.logging.Log">
        <Description>Logger instance</Description>
      </Argument>
      <Argument name="rawResponseObject" type="Object">
        <Description>Raw HTTP response body (typically a String)</Description>
      </Argument>
      <Argument name="processedResponseObject" type="Object">
        <Description>Response already parsed by connector (may be null)</Description>
      </Argument>
      <Argument name="restClient" type="Object">
        <Description>REST client used for the call</Description>
      </Argument>
      <Argument name="requestEndPoint" type="Object">
        <Description>Endpoint configuration</Description>
      </Argument>
      <Argument name="application" type="sailpoint.object.Application">
        <Description>Application object</Description>
      </Argument>
    </Inputs>
    <Returns>
      <Argument name="processedResponseObject" type="List">
        <Description>List of Maps representing accounts</Description>
      </Argument>
    </Returns>
  </Signature>

  <Source><![CDATA[
    import java.io.ByteArrayInputStream;
    import java.util.ArrayList;
    import java.util.HashMap;
    import java.util.List;
    import java.util.Map;
    import javax.xml.parsers.DocumentBuilder;
    import javax.xml.parsers.DocumentBuilderFactory;
    import org.w3c.dom.Document;
    import org.w3c.dom.Element;
    import org.w3c.dom.Node;
    import org.w3c.dom.NodeList;

    log.debug("=== Qualys AfterRule START ===");

    List accountList = new ArrayList();

    try {
        // ------------------------------------------------------------
        // 1. Retrieve raw XML response
        // ------------------------------------------------------------
        String rawXml = null;
        if (rawResponseObject != null) {
            rawXml = rawResponseObject.toString();
        }

        if (rawXml == null || rawXml.trim().isEmpty()) {
            log.warn("Qualys AfterRule: Empty response, returning empty list");
            return accountList;
        }

        log.debug("Qualys AfterRule: Raw response length = " + rawXml.length());

        // ------------------------------------------------------------
        // 2. Strip DOCTYPE declaration to avoid external DTD fetch
        // ------------------------------------------------------------
        String cleanedXml = rawXml.replaceAll("(?s)<!DOCTYPE[^>]*>", "");
        cleanedXml = cleanedXml.replaceAll("(?s)<!DOCTYPE[^\\[]*\\[.*?\\]>", "");

        // ------------------------------------------------------------
        // 3. Configure XXE-safe XML parser
        // ------------------------------------------------------------
        DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
        dbf.setFeature("http://apache.org/xml/features/nonvalidating/load-external-dtd", false);
        dbf.setFeature("http://xml.org/sax/features/external-general-entities", false);
        dbf.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
        dbf.setValidating(false);
        dbf.setNamespaceAware(false);
        dbf.setXIncludeAware(false);
        dbf.setExpandEntityReferences(false);

        DocumentBuilder builder = dbf.newDocumentBuilder();
        Document doc = builder.parse(new ByteArrayInputStream(cleanedXml.getBytes("UTF-8")));
        doc.getDocumentElement().normalize();

        // ------------------------------------------------------------
        // 4. Locate all <USER> elements
        // ------------------------------------------------------------
        NodeList userNodes = doc.getElementsByTagName("USER");
        log.debug("Qualys AfterRule: Found " + userNodes.getLength() + " USER elements");

        // ------------------------------------------------------------
        // 5. Build a flat Map per user
        // ------------------------------------------------------------
        for (int i = 0; i < userNodes.getLength(); i++) {
            Node userNode = userNodes.item(i);
            if (userNode.getNodeType() != Node.ELEMENT_NODE) {
                continue;
            }

            Element userElement = (Element) userNode;
            Map account = new HashMap();

            // Direct child elements of USER
            addTextIfPresent(account, userElement, "USER_LOGIN");
            addTextIfPresent(account, userElement, "USER_ID");
            addTextIfPresent(account, userElement, "USER_ROLE");
            addTextIfPresent(account, userElement, "USER_STATUS");
            addTextIfPresent(account, userElement, "ASSIGNED_UNIT");
            addTextIfPresent(account, userElement, "LAST_LOGIN_DATE");
            addTextIfPresent(account, userElement, "CREATION_DATE");

            // Flatten CONTACT_INFO nested element
            NodeList contactList = userElement.getElementsByTagName("CONTACT_INFO");
            if (contactList.getLength() > 0) {
                Element contact = (Element) contactList.item(0);
                addTextIfPresent(account, contact, "FIRSTNAME");
                addTextIfPresent(account, contact, "LASTNAME");
                addTextIfPresent(account, contact, "EMAIL");
                addTextIfPresent(account, contact, "TITLE");
                addTextIfPresent(account, contact, "PHONE");
                addTextIfPresent(account, contact, "FAX");
                addTextIfPresent(account, contact, "ADDRESS1");
                addTextIfPresent(account, contact, "ADDRESS2");
                addTextIfPresent(account, contact, "CITY");
                addTextIfPresent(account, contact, "COUNTRY");
                addTextIfPresent(account, contact, "STATE");
                addTextIfPresent(account, contact, "ZIP_CODE");
                addTextIfPresent(account, contact, "COMPANY");
            }

            // Derive IIQDisabled from status
            String status = (String) account.get("USER_STATUS");
            if (status != null) {
                boolean disabled = !"Active".equalsIgnoreCase(status.trim());
                account.put("IIQDisabled", new Boolean(disabled));
            }

            // Only add if native identity present
            if (account.get("USER_LOGIN") != null) {
                accountList.add(account);
                log.debug("Qualys AfterRule: Added account -> " + account.get("USER_LOGIN"));
            } else {
                log.warn("Qualys AfterRule: Skipping USER without USER_LOGIN");
            }
        }

        log.debug("Qualys AfterRule: Total accounts parsed = " + accountList.size());

    } catch (Exception e) {
        log.error("Qualys AfterRule: Exception while parsing response", e);
        throw e;
    }

    log.debug("=== Qualys AfterRule END ===");
    return accountList;


    // ================================================================
    // Helper: Extract direct-child element text and add to map
    // ================================================================
    void addTextIfPresent(Map targetMap, Element parent, String tagName) {
        NodeList nl = parent.getElementsByTagName(tagName);
        if (nl.getLength() > 0) {
            Node node = nl.item(0);
            if (node.getParentNode() == parent) {
                String value = getElementText(node);
                if (value != null && !value.trim().isEmpty()) {
                    targetMap.put(tagName, value.trim());
                }
            }
        }
    }

    // ================================================================
    // Helper: Get element text (auto-unwraps CDATA)
    // ================================================================
    String getElementText(Node node) {
        if (node == null) return null;
        StringBuilder sb = new StringBuilder();
        NodeList children = node.getChildNodes();
        for (int i = 0; i < children.getLength(); i++) {
            Node child = children.item(i);
            short type = child.getNodeType();
            if (type == Node.TEXT_NODE || type == Node.CDATA_SECTION_NODE) {
                sb.append(child.getNodeValue());
            }
        }
        return sb.toString();
    }
  ]]></Source>
</Rule>