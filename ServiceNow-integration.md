<html><head></head><body><p>Here's the full three-piece setup: a service user in the management account, a customer-managed policy (CMP) letting it call <code>sts:AssumeRole</code> into target accounts, and a role in each target account whose trust policy allows only that service user to assume it (with External ID + IP conditions), carrying the discovery permissions.</p>
<p><strong>1. Customer-managed policy — attached to the service user in the management account</strong></p>
<p>Allows <code>sts:AssumeRole</code> only against the specific target-account role ARNs (not <code>*</code>, so the user can't assume arbitrary roles).</p>
<pre><code class="language-json">{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeDiscoveryRoleInTargetAccounts",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": [
        "arn:aws:iam::&lt;TARGET_ACCOUNT_ID_1&gt;:role/&lt;DISCOVERY_ROLE_NAME&gt;",
        "arn:aws:iam::&lt;TARGET_ACCOUNT_ID_2&gt;:role/&lt;DISCOVERY_ROLE_NAME&gt;"
      ],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": [
            "&lt;IP_ADDRESS_1&gt;/32",
            "&lt;IP_ADDRESS_2&gt;/32"
          ]
        }
      }
    }
  ]
}
</code></pre>
<p>Add one ARN per target account to the <code>Resource</code> list as you onboard accounts; keep the role name consistent across accounts so this stays a simple list.</p>
<p><strong>2. Trust policy — attached to the IAM role in each target account</strong></p>
<p>This is what actually lets the management-account service user assume the role. Put the service user's ARN (not the account root, since you want to scope it to that one user) as the principal.</p>
<pre><code class="language-json">{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowManagementAccountServiceUser",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::&lt;MANAGEMENT_ACCOUNT_ID&gt;:user/&lt;SERVICE_USER_NAME&gt;"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "&lt;EXTERNAL_ID_VALUE&gt;"
        },
        "IpAddress": {
          "aws:SourceIp": [
            "&lt;IP_ADDRESS_1&gt;/32",
            "&lt;IP_ADDRESS_2&gt;/32"
          ]
        }
      }
    }
  ]
}
</code></pre>
<p><strong>3. Permissions policy — attached to the same role in each target account</strong></p>
<p>This is the discovery-only permissions policy from the ServiceNow doc, attached directly to the role (not the service user, since the user itself has no discovery permissions — only the ability to assume this role).</p>
<pre><code class="language-json">{
   "Version":"2012-10-17",
   "Statement":[
      {
         "Sid":"PermissionsNeededForDiscovery",
         "Effect":"Allow",
         "Action":[
            "account:ListRegions",
            "apigateway:GET",
            "application-autoscaling:Describe*",
            "autoscaling-plans:Describe*",
            "autoscaling:Describe*",
            "autoscaling:DescribeAutoScalingGroups",
            "autoscaling:DescribeLaunchConfigurations",
            "cloudformation:Describe*",
            "cloudformation:DescribeStack*",
            "cloudformation:List*",
            "cloudwatch:Get*",
            "cloudwatch:List*",
            "config:ListDiscoveredResources",
            "dynamodb:Describe*",
            "dynamodb:DescribeTable",
            "dynamodb:ListGlobalTables",
            "dynamodb:ListTables",
            "ec2:Describe*",
            "ec2:ReportInstanceStatus",
            "ecs:Describe*",
            "ecs:List*",
            "eks:Describe*",
            "eks:List*",
            "elasticache:Describe*",
            "elasticache:List*",
            "elasticfilesystem:Describe*",
            "elasticloadbalancing:Describe*",
            "lambda:Get*",
            "lambda:List*",
            "organizations:Describe*",
            "organizations:DescribeOrganization",
            "organizations:List*",
            "rds:Describe*",
            "redshift:Describe*",
            "route53:GetHostedZone",
            "route53:List*",
            "s3:ListAllMyBuckets",
            "s3:GetBucketLocation",
            "s3:GetBucketAcl",
            "s3:GetEncryptionConfiguration",
            "s3:GetBucketPolicy",
            "s3:GetReplicationConfiguration",
            "s3:GetBucketNotification",
            "tag:GetResources",
            "sdb:GetAttributes",
            "sns:GetEndpointAttributes",
            "sns:GetSubscriptionAttributes",
            "sns:List*",
            "sns:ListPlatformApplications",
            "sns:ListSubscriptions",
            "sns:ListSubscriptionsByTopic",
            "sns:ListTopics"
         ],
         "Resource":"*"
      }
   ]
}
</code></pre>
<p>(<code>s3:ListAllMyBuckets</code> stays as <code>Resource: "*"</code> — it doesn't work scoped to one bucket ARN.)</p>
<p><strong>How it fits together</strong></p>

Component | Location | Contains
-- | -- | --
Service IAM user | Management account | No permissions of its own except the CMP below
CMP (piece 1) | Attached to the service user | sts:AssumeRole → target account role ARNs
Discovery role | Each target account | Trust policy (piece 2) + permissions policy (piece 3)


<p><strong>Placeholders to fill in:</strong> <code>&lt;TARGET_ACCOUNT_ID_1/2&gt;</code>, <code>&lt;DISCOVERY_ROLE_NAME&gt;</code>, <code>&lt;MANAGEMENT_ACCOUNT_ID&gt;</code>, <code>&lt;SERVICE_USER_NAME&gt;</code>, <code>&lt;EXTERNAL_ID_VALUE&gt;</code>, <code>&lt;IP_ADDRESS_1/2&gt;</code>.</p>
<p><strong>A few things worth checking before you deploy:</strong></p>
<ul>
<li>The External ID doesn't need to be a secret per se, but it should be unique per integration — generate one and reuse the same value in both the CMP-caller side (if your tool lets you pass it) and the trust policy.</li>
<li>If ServiceNow calls AWS through a MID Server, the <code>aws:SourceIp</code> should be that MID Server's egress IP, not the ServiceNow SaaS instance's IP — confirm which one is actually making the AWS API calls in your architecture.</li>
<li>Since the service user has no direct permissions beyond <code>AssumeRole</code>, you don't need MFA-on-assume unless your security policy requires it — but you can add <code>"aws:MultiFactorAuthPresent": "true"</code> to the trust policy condition if you want that extra layer.</li>
<li>This scales cleanly: onboarding a new target account just means creating the role there and adding one ARN to the CMP's <code>Resource</code> list.</li>
</ul></body></html>