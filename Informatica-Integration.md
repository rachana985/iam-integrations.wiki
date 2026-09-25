```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE Application PUBLIC "sailpoint.dtd" "sailpoint.dtd">
<Application connector="sailpoint.connector.webservices.WebServicesConnector"
             name="Informatica IDMC"
             type="Web Services"
             featuresString="ENABLE, DISABLE, PROVISIONING, GROUP_PROVISIONING, NO_RANDOM_ACCESS, SEARCH, SYNC_PROVISIONING">
  
  <Attributes>
    <Map>
      <!-- ============ CONNECTION SETTINGS ============ -->
      <entry key="genericWebServiceBaseUrl" value="https://dm-us.informaticacloud.com"/>
      <entry key="authenticationType" value="Custom"/>
      <entry key="username" value="your-infa-username"/>
      <entry key="password">
        <value>
          <sailpoint.tools.xml.EncryptedData>your-encrypted-password</sailpoint.tools.xml.EncryptedData>
        </value>
      </entry>
      
      <!-- Custom Auth Header - Will be populated by BeforeOperationRule -->
      <entry key="custAuthHeader" value=""/>
      <entry key="sessionId" value=""/>
      <entry key="serverUrl" value=""/>
      
      <!-- Session timeout in minutes -->
      <entry key="sessionTimeout" value="25"/>
      
      <!-- ============ CONNECTOR SETTINGS ============ -->
      <entry key="pageSize" value="200"/>
      <entry key="timeoutInSeconds" value="60"/>
      <entry key="retries" value="3"/>
      <entry key="sleepTime" value="10"/>
      
      <!-- ============ HTTP HEADERS ============ -->
      <entry key="header">
        <value>
          <Map>
            <entry key="Content-Type" value="application/json"/>
            <entry key="Accept" value="application/json"/>
          </Map>
        </value>
      </entry>
      
      <!-- ============ CUSTOM AUTH RULE ============ -->
      <entry key="customAuthenticationRule" value="Informatica-CustomAuth-Rule"/>
      <entry key="beforeOperationRule" value="Informatica-BeforeOperation-Rule"/>
      <entry key="afterOperationRule" value="Informatica-AfterOperation-Rule"/>
      
      <!-- ============ WEBSERVICE OPERATIONS ============ -->
      <entry key="connectorServices">
        <value>
          <List>
            
            <!-- ========== TEST CONNECTION ========== -->
            <Map>
              <entry key="operationType" value="Test Connection"/>
              <entry key="uniqueNameForOperation" value="Test Connection"/>
              <entry key="sequenceNumberForEndpoint" value="1"/>
              <entry key="contextUrl" value="/public/core/v3/login"/>
              <entry key="httpMethodType" value="POST"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="Content-Type" value="application/json"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="body">
                <value>
                  <Map>
                    <entry key="bodyFormat" value="raw"/>
                    <entry key="bodyFormData" value='{"username":"$application.username$","password":"$application.password$"}'/>
                  </Map>
                </value>
              </entry>
              <entry key="resMappingObj">
                <value>
                  <Map>
                    <entry key="userSessionId" value="userInfo.sessionId"/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>201</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== ACCOUNT AGGREGATION ========== -->
            <Map>
              <entry key="operationType" value="Account Aggregation"/>
              <entry key="uniqueNameForOperation" value="Aggregate Users"/>
              <entry key="sequenceNumberForEndpoint" value="2"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users"/>
              <entry key="httpMethodType" value="GET"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="rootPath" value="$."/>
              <entry key="pagingInitialOffset" value="0"/>
              <entry key="pagingSize" value="200"/>
              <entry key="paginationSteps">
                <value>
                  <String>
                    TERMINATE_IF $response.length$ = 0
                    TERMINATE_IF $response.length$ &lt; $pagingSize$
                  </String>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
              <entry key="resMappingObj">
                <value>
                  <Map>
                    <entry key="id" value="id"/>
                    <entry key="userName" value="userName"/>
                    <entry key="firstName" value="firstName"/>
                    <entry key="lastName" value="lastName"/>
                    <entry key="email" value="email"/>
                    <entry key="status" value="status"/>
                    <entry key="phone" value="phone"/>
                    <entry key="jobTitle" value="jobTitle"/>
                    <entry key="description" value="description"/>
                    <entry key="createTime" value="createTime"/>
                    <entry key="updateTime" value="updateTime"/>
                    <entry key="createdBy" value="createdBy"/>
                    <entry key="updatedBy" value="updatedBy"/>
                    <entry key="maxLoginAttempts" value="maxLoginAttempts"/>
                    <entry key="authentication" value="authentication"/>
                    <entry key="roles" value="roles[*].roleName"/>
                    <entry key="groups" value="groups[*].groupName"/>
                  </Map>
                </value>
              </entry>
            </Map>
            
            <!-- ========== GET SINGLE OBJECT ========== -->
            <Map>
              <entry key="operationType" value="Get Object"/>
              <entry key="uniqueNameForOperation" value="Get User"/>
              <entry key="sequenceNumberForEndpoint" value="3"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$getObject.nativeIdentity$"/>
              <entry key="httpMethodType" value="GET"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="rootPath" value="$."/>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== GROUP/ROLE AGGREGATION ========== -->
            <Map>
              <entry key="operationType" value="Group Aggregation"/>
              <entry key="uniqueNameForOperation" value="Aggregate Roles"/>
              <entry key="sequenceNumberForEndpoint" value="4"/>
              <entry key="contextUrl" value="/saas/public/core/v3/roles"/>
              <entry key="httpMethodType" value="GET"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="rootPath" value="$."/>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                  </List>
                </value>
              </entry>
              <entry key="resMappingObj">
                <value>
                  <Map>
                    <entry key="id" value="id"/>
                    <entry key="roleName" value="roleName"/>
                    <entry key="description" value="description"/>
                    <entry key="status" value="status"/>
                    <entry key="createTime" value="createTime"/>
                    <entry key="updateTime" value="updateTime"/>
                    <entry key="createdBy" value="createdBy"/>
                    <entry key="updatedBy" value="updatedBy"/>
                    <entry key="privileges" value="privileges[*].name"/>
                  </Map>
                </value>
              </entry>
            </Map>
            
            <!-- ========== CREATE ACCOUNT ========== -->
            <Map>
              <entry key="operationType" value="Create Account"/>
              <entry key="uniqueNameForOperation" value="Create User"/>
              <entry key="sequenceNumberForEndpoint" value="5"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users"/>
              <entry key="httpMethodType" value="POST"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Content-Type" value="application/json"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="body">
                <value>
                  <Map>
                    <entry key="bodyFormat" value="raw"/>
                    <entry key="jsonBody" value='{
                      "userName": "$plan.userName$",
                      "firstName": "$plan.firstName$",
                      "lastName": "$plan.lastName$",
                      "email": "$plan.email$",
                      "password": "$plan.password$",
                      "authentication": "Native",
                      "maxLoginAttempts": 10,
                      "roles": $plan.roles$,
                      "groups": $plan.groups$
                    }'/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>201</String>
                  </List>
                </value>
              </entry>
              <entry key="resMappingObj">
                <value>
                  <Map>
                    <entry key="id" value="id"/>
                    <entry key="userName" value="userName"/>
                  </Map>
                </value>
              </entry>
            </Map>
            
            <!-- ========== UPDATE ACCOUNT ========== -->
            <Map>
              <entry key="operationType" value="Update Account"/>
              <entry key="uniqueNameForOperation" value="Update User"/>
              <entry key="sequenceNumberForEndpoint" value="6"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$"/>
              <entry key="httpMethodType" value="PATCH"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Content-Type" value="application/json"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="body">
                <value>
                  <Map>
                    <entry key="bodyFormat" value="raw"/>
                    <entry key="jsonBody" value='{
                      "firstName": "$plan.firstName$",
                      "lastName": "$plan.lastName$",
                      "email": "$plan.email$",
                      "phone": "$plan.phone$",
                      "jobTitle": "$plan.jobTitle$"
                    }'/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>204</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== DELETE ACCOUNT ========== -->
            <Map>
              <entry key="operationType" value="Delete Account"/>
              <entry key="uniqueNameForOperation" value="Delete User"/>
              <entry key="sequenceNumberForEndpoint" value="7"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$"/>
              <entry key="httpMethodType" value="DELETE"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>204</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== ENABLE ACCOUNT ========== -->
            <Map>
              <entry key="operationType" value="Enable Account"/>
              <entry key="uniqueNameForOperation" value="Enable User"/>
              <entry key="sequenceNumberForEndpoint" value="8"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$"/>
              <entry key="httpMethodType" value="PATCH"/>
              <entry key="header">
                <value>
                  <Map>
                    <entry key="INFA-SESSION-ID" value="$application.sessionId$"/>
                    <entry key="Content-Type" value="application/json"/>
                    <entry key="Accept" value="application/json"/>
                  </Map>
                </value


```