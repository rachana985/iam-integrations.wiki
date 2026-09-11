```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Application PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Application connector="sailpoint.connector.webservices.WebServicesConnector"
             name="Qualys-WebServices"
             type="Web Services">
  <Attributes>
    <Map>
      <entry key="genericWebServiceURL" value="https://qualysapi.qualys.com"/>
      <entry key="authenticationMethod" value="Basic Auth"/>
      <entry key="username" value="QUALYS_API_USER"/>
      <entry key="password" value="QUALYS_API_PASSWORD"/>
      <entry key="customAuthHeader">
        <value>
          <List>
            <String>X-Requested-With: SailPoint-IIQ</String>
          </List>
        </value>
      </entry>
      <entry key="connectionParameters">
        <value>
          <List>
            <!-- ============ AGGREGATION ============ -->
            <Map>
              <entry key="operationType" value="Account Aggregation"/>
              <entry key="uniqueNameForOperation" value="Aggregate Qualys Users"/>
              <entry key="contextUrl" value="/msp/user_list.php"/>
              <entry key="httpMethodType" value="GET"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="Content-Type" value="application/xml"/>
                    <entry key="Accept" value="application/xml"/>
                    <entry key="X-Requested-With" value="SailPoint-IIQ"/>
                  </Map>
                </value>
              </entry>
              <entry key="responseCode">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
              <entry key="rootPath" value="$.USER_LIST_OUTPUT.USER_LIST.USER"/>
              <entry key="successResponseAttrMap">
                <value>
                  <Map>
                    <entry key="userLogin" value="USER_LOGIN"/>
                    <entry key="userId" value="USER_ID"/>
                    <entry key="firstName" value="CONTACT_INFO.FIRSTNAME"/>
                    <entry key="lastName" value="CONTACT_INFO.LASTNAME"/>
                    <entry key="email" value="CONTACT_INFO.EMAIL"/>
                    <entry key="title" value="CONTACT_INFO.TITLE"/>
                    <entry key="userRole" value="USER_ROLE"/>
                    <entry key="userStatus" value="USER_STATUS"/>
                    <entry key="company" value="CONTACT_INFO.COMPANY"/>
                    <entry key="businessUnit" value="ASSIGNED_UNITS.BUSINESS_UNIT"/>
                    <entry key="creationDate" value="CREATION_DATE"/>
                    <entry key="lastLoginDate" value="LAST_LOGIN_DATE"/>
                  </Map>
                </value>
              </entry>
              <entry key="parseResponse" value="true"/>
              <entry key="xpathNamespaces" value=""/>
            </Map>

            <!-- ============ CREATE USER ============ -->
            <Map>
              <entry key="operationType" value="Account - Create"/>
              <entry key="uniqueNameForOperation" value="Create Qualys User"/>
              <entry key="contextUrl" value="/msp/user.php?action=add&amp;send_email=0&amp;user_role=$plan.userRole$&amp;business_unit=$plan.businessUnit$&amp;first_name=$plan.firstName$&amp;last_name=$plan.lastName$&amp;title=$plan.title$&amp;email=$plan.email$&amp;address1=$plan.address1$&amp;city=$plan.city$&amp;country=$plan.country$"/>
              <entry key="httpMethodType" value="POST"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="Content-Type" value="application/x-www-form-urlencoded"/>
                    <entry key="X-Requested-With" value="SailPoint-IIQ"/>
                  </Map>
                </value>
              </entry>
              <entry key="responseCode">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
              <entry key="rootPath" value="$.USER_OUTPUT.RETURN"/>
              <entry key="successResponseAttrMap">
                <value>
                  <Map>
                    <entry key="userLogin" value="USER.USER_LOGIN"/>
                  </Map>
                </value>
              </entry>
            </Map>

            <!-- ============ UPDATE USER ============ -->
            <Map>
              <entry key="operationType" value="Account - Update"/>
              <entry key="uniqueNameForOperation" value="Update Qualys User"/>
              <entry key="contextUrl" value="/msp/user.php?action=edit&amp;login=$plan.nativeIdentity$&amp;first_name=$plan.firstName$&amp;last_name=$plan.lastName$&amp;title=$plan.title$&amp;email=$plan.email$"/>
              <entry key="httpMethodType" value="POST"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="Content-Type" value="application/x-www-form-urlencoded"/>
                    <entry key="X-Requested-With" value="SailPoint-IIQ"/>
                  </Map>
                </value>
              </entry>
              <entry key="responseCode">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
            </Map>

            <!-- ============ DELETE / DISABLE USER ============ -->
            <Map>
              <entry key="operationType" value="Account - Delete"/>
              <entry key="uniqueNameForOperation" value="Delete Qualys User"/>
              <entry key="contextUrl" value="/msp/user.php?action=delete&amp;login=$plan.nativeIdentity$"/>
              <entry key="httpMethodType" value="POST"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="Content-Type" value="application/x-www-form-urlencoded"/>
                    <entry key="X-Requested-With" value="SailPoint-IIQ"/>
                  </Map>
                </value>
              </entry>
              <entry key="responseCode">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
            </Map>
          </List>
        </value>
      </entry>
    </Map>
  </Attributes>

  <Schemas>
    <Schema displayAttribute="userLogin"
            identityAttribute="userLogin"
            instance="false"
            nativeObjectType="account"
            objectType="account">
      <AttributeDefinition name="userLogin" type="string">
        <Description>Qualys username / login</Description>
      </AttributeDefinition>
      <AttributeDefinition name="userId" type="string"/>
      <AttributeDefinition name="firstName" type="string"/>
      <AttributeDefinition name="lastName"  type="string"/>
      <AttributeDefinition name="email"     type="string"/>
      <AttributeDefinition name="title"     type="string"/>
      <AttributeDefinition name="userRole"  type="string" entitlement="true" managed="true"/>
      <AttributeDefinition name="userStatus" type="string"/>
      <AttributeDefinition name="company"   type="string"/>
      <AttributeDefinition name="businessUnit" type="string" entitlement="true" managed="true"/>
      <AttributeDefinition name="creationDate"  type="string"/>
      <AttributeDefinition name="lastLoginDate" type="string"/>
    </Schema>
  </Schemas>
</Application>
```