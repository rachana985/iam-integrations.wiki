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
                </value>
              </entry>
              <entry key="body">
                <value>
                  <Map>
                    <entry key="bodyFormat" value="raw"/>
                    <entry key="jsonBody" value='{"status":"Enabled"}'/>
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
            
            <!-- ========== DISABLE ACCOUNT ========== -->
            <Map>
              <entry key="operationType" value="Disable Account"/>
              <entry key="uniqueNameForOperation" value="Disable User"/>
              <entry key="sequenceNumberForEndpoint" value="9"/>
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
                    <entry key="jsonBody" value='{"status":"Disabled"}'/>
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
            
            <!-- ========== ADD ENTITLEMENT (Role) ========== -->
            <Map>
              <entry key="operationType" value="Add Entitlement"/>
              <entry key="uniqueNameForOperation" value="Assign Role"/>
              <entry key="sequenceNumberForEndpoint" value="10"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$/roles"/>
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
                    <entry key="jsonBody" value='{"roles":[{"roleName":"$plan.roles$"}]}'/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>201</String>
                    <String>204</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== REMOVE ENTITLEMENT (Role) ========== -->
            <Map>
              <entry key="operationType" value="Remove Entitlement"/>
              <entry key="uniqueNameForOperation" value="Remove Role"/>
              <entry key="sequenceNumberForEndpoint" value="11"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$/roles"/>
              <entry key="httpMethodType" value="DELETE"/>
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
                    <entry key="jsonBody" value='{"roles":[{"roleName":"$plan.roles$"}]}'/>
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
            
            <!-- ========== ADD GROUP MEMBERSHIP ========== -->
            <Map>
              <entry key="operationType" value="Add Group"/>
              <entry key="uniqueNameForOperation" value="Add User to Group"/>
              <entry key="sequenceNumberForEndpoint" value="12"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$/groups"/>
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
                    <entry key="jsonBody" value='{"groups":[{"groupName":"$plan.groups$"}]}'/>
                  </Map>
                </value>
              </entry>
              <entry key="successCodes">
                <value>
                  <List>
                    <String>200</String>
                    <String>201</String>
                    <String>204</String>
                  </List>
                </value>
              </entry>
            </Map>
            
            <!-- ========== REMOVE GROUP MEMBERSHIP ========== -->
            <Map>
              <entry key="operationType" value="Remove Group"/>
              <entry key="uniqueNameForOperation" value="Remove User from Group"/>
              <entry key="sequenceNumberForEndpoint" value="13"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$/groups"/>
              <entry key="httpMethodType" value="DELETE"/>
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
                    <entry key="jsonBody" value='{"groups":[{"groupName":"$plan.groups$"}]}'/>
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
            
            <!-- ========== CHANGE PASSWORD ========== -->
            <Map>
              <entry key="operationType" value="Set Password"/>
              <entry key="uniqueNameForOperation" value="Reset Password"/>
              <entry key="sequenceNumberForEndpoint" value="14"/>
              <entry key="contextUrl" value="/saas/public/core/v3/users/$plan.nativeIdentity$/password"/>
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
                    <entry key="jsonBody" value='{"newPassword":"$plan.password$"}'/>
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
            
          </List>
        </value>
      </entry>
    </Map>
  </Attributes>
  
  <!-- ============ ACCOUNT SCHEMA ============ -->
  <Schemas>
    <Schema displayAttribute="userName" 
            identityAttribute="id" 
            instanceAttribute="" 
            nativeObjectType="User" 
            objectType="account">
      <AttributeDefinition name="id" type="string">
        <Description>Unique User Identifier</Description>
      </AttributeDefinition>
      <AttributeDefinition name="userName" type="string">
        <Description>Username / Login</Description>
      </AttributeDefinition>
      <AttributeDefinition name="firstName" type="string">
        <Description>First Name</Description>
      </AttributeDefinition>
      <AttributeDefinition name="lastName" type="string">
        <Description>Last Name</Description>
      </AttributeDefinition>
      <AttributeDefinition name="email" type="string">
        <Description>Email Address</Description>
      </AttributeDefinition>
      <AttributeDefinition name="phone" type="string">
        <Description>Phone Number</Description>
      </AttributeDefinition>
      <AttributeDefinition name="jobTitle" type="string">
        <Description>Job Title</Description>
      </AttributeDefinition>
      <AttributeDefinition name="description" type="string">
        <Description>User Description</Description>
      </AttributeDefinition>
      <AttributeDefinition name="status" type="string">
        <Description>Account Status (Enabled/Disabled)</Description>
      </AttributeDefinition>
      <AttributeDefinition name="authentication" type="string">
        <Description>Authentication Type (Native/SAML)</Description>
      </AttributeDefinition>
      <AttributeDefinition name="maxLoginAttempts" type="int">
        <Description>Maximum Login Attempts</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createTime" type="string">
        <Description>Account Creation Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updateTime" type="string">
        <Description>Last Updated Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createdBy" type="string">
        <Description>Created By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updatedBy" type="string">
        <Description>Updated By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="roles" 
                           type="string" 
                           multi="true" 
                           managed="true" 
                           entitlement="true" 
                           schemaObjectType="group">
        <Description>Assigned Roles</Description>
      </AttributeDefinition>
      <AttributeDefinition name="groups" 
                           type="string" 
                           multi="true" 
                           managed="true" 
                           entitlement="true" 
                           schemaObjectType="userGroup">
        <Description>Group Memberships</Description>
      </AttributeDefinition>
    </Schema>
    
    <!-- ============ GROUP/ROLE SCHEMA ============ -->
    <Schema aggregationType="group" 
            displayAttribute="roleName" 
            identityAttribute="id" 
            instanceAttribute="" 
            nativeObjectType="Role" 
            objectType="group">
      <AttributeDefinition name="id" type="string">
        <Description>Role Unique Identifier</Description>
      </AttributeDefinition>
      <AttributeDefinition name="roleName" type="string">
        <Description>Role Name</Description>
      </AttributeDefinition>
      <AttributeDefinition name="description" type="string">
        <Description>Role Description</Description>
      </AttributeDefinition>
      <AttributeDefinition name="status" type="string">
        <Description>Role Status</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createTime" type="string">
        <Description>Role Creation Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updateTime" type="string">
        <Description>Role Update Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createdBy" type="string">
        <Description>Created By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updatedBy" type="string">
        <Description>Updated By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="privileges" 
                           type="string" 
                           multi="true">
        <Description>Role Privileges</Description>
      </AttributeDefinition>
    </Schema>
    
    <!-- ============ USER GROUP SCHEMA ============ -->
    <Schema aggregationType="group" 
            displayAttribute="groupName" 
            identityAttribute="id" 
            instanceAttribute="" 
            nativeObjectType="userGroup" 
            objectType="userGroup">
      <AttributeDefinition name="id" type="string">
        <Description>Group Unique Identifier</Description>
      </AttributeDefinition>
      <AttributeDefinition name="groupName" type="string">
        <Description>Group Name</Description>
      </AttributeDefinition>
      <AttributeDefinition name="description" type="string">
        <Description>Group Description</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createTime" type="string">
        <Description>Group Creation Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updateTime" type="string">
        <Description>Group Update Time</Description>
      </AttributeDefinition>
      <AttributeDefinition name="createdBy" type="string">
        <Description>Created By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="updatedBy" type="string">
        <Description>Updated By</Description>
      </AttributeDefinition>
      <AttributeDefinition name="roles" 
                           type="string" 
                           multi="true">
        <Description>Roles assigned to Group</Description>
      </AttributeDefinition>
    </Schema>
  </Schemas>
  
  <!-- ============ CORRELATION CONFIG ============ -->
  <CorrelationConfig>
    <CorrelationConfig name="Informatica Correlation">
      <AttributeAssignments>
        <AttributeAssignment>
          <ApplicationAttribute name="email"/>
          <IdentityAttribute name="email"/>
        </AttributeAssignment>
        <AttributeAssignment>
          <ApplicationAttribute name="userName"/>
          <IdentityAttribute name="name"/>
        </AttributeAssignment>
      </AttributeAssignments>
    </CorrelationConfig>
  </CorrelationConfig>
  
  <!-- ============ PROVISIONING FORM ============ -->
  <ProvisioningForms>
    <Form name="Informatica Create Account Form" objectType="account" type="Create">
      <Attributes>
        <Map>
          <entry key="pageTitle" value="Informatica Account Creation"/>
        </Map>
      </Attributes>
      <Section name="Account Information">
        <Field displayName="Username" 
               name="userName" 
               required="true" 
               type="string">
          <Script>
            <Source>
              return identity.getName();
            </Source>
          </Script>
        </Field>
        <Field displayName="First Name" 
               name="firstName" 
               required="true" 
               type="string">
          <Script>
            <Source>
              return identity.getFirstname();
            </Source>
          </Script>
        </Field>
        <Field displayName="Last Name" 
               name="lastName" 
               required="true" 
               type="string">
          <Script>
            <Source>
              return identity.getLastname();
            </Source>
          </Script>
        </Field>
        <Field displayName="Email" 
               name="email" 
               required="true" 
               type="string">
          <Script>
            <Source>
              return identity.getEmail();
            </Source>
          </Script>
        </Field>
        <Field displayName="Phone" 
               name="phone" 
               type="string">
          <Script>
            <Source>
              return identity.getAttribute("phone");
            </Source>
          </Script>
        </Field>
        <Field displayName="Job Title" 
               name="jobTitle" 
               type="string">
          <Script>
            <Source>
              return identity.getAttribute("title");
            </Source>
          </Script>
        </Field>
        <Field displayName="Authentication Type" 
               name="authentication" 
               type="string" 
               value="Native"/>
        <Field displayName="Password" 
               name="password" 
               required="true" 
               type="secret">
          <Script>
            <Source>
              import sailpoint.api.PasswordGenerator;
              PasswordGenerator pg = new PasswordGenerator(context);
              return pg.generatePassword(identity, application);
            </Source>
          </Script>
        </Field>
      </Section>
    </Form>
  </ProvisioningForms>
  
  <!-- ============ PASSWORD POLICY ============ -->
  <PasswordPolicies>
    <PasswordPolicyHolder>
      <PasswordPolicy>
        <Attributes>
          <Map>
            <entry key="minLength" value="8"/>
            <entry key="maxLength" value="32"/>
            <entry key="minAlpha" value="1"/>
            <entry key="minNumeric" value="1"/>
            <entry key="minSpecial" value="1"/>
            <entry key="minUpper" value="1"/>
            <entry key="minLower" value="1"/>
            <entry key="passwordExpiration" value="90"/>
          </Map>
        </Attributes>
      </PasswordPolicy>
    </PasswordPolicyHolder>
  </PasswordPolicies>
  
</Application>


```