# Complete Step-by-Step: Creating Atlassian CMK from AWS Console

Here's the full walkthrough in the correct order. Follow each phase sequentially.

---

# 🏁 PHASE 1: Create the KMS Key

## Step 1: Navigate to KMS

1. Login to **AWS Console**
2. In the top search bar, type **KMS**
3. Click **Key Management Service**
4. **IMPORTANT**: Verify you're in the correct **region** (top-right corner)
   - Must be an Atlassian-supported region (e.g., `us-east-1`)

## Step 2: Start Key Creation

1. In the left sidebar, click **Customer managed keys**
2. Click the orange **Create key** button (top right)

## Step 3: Configure Key (Screen 1 of 5)

| Setting | Selection |
|---------|-----------|
| **Key type** | ⦿ **Symmetric** |
| **Key usage** | ⦿ **Encrypt and decrypt** |

Click **Advanced options** to expand:

| Setting | Selection |
|---------|-----------|
| **Key material origin** | ⦿ **KMS** |
| **Regionality** | ⦿ **Single-Region key** |

Click **Next**

## Step 4: Add Labels (Screen 2 of 5)

| Field | Value |
|-------|-------|
| **Alias** | `atlassian-cmk-prod` |
| **Description** | `Customer Managed Key for Atlassian Cloud encryption` |

### Add Tags:
Click **Add tag** three times and enter:

| Tag Key | Tag Value |
|---------|-----------|
| `Service` | `Atlassian` |
| `Environment` | `Production` |
| `Purpose` | `CMK-Encryption` |

Click **Next**

## Step 5: Define Key Administrators (Screen 3 of 5)

1. In the search box, type your current username or admin role
2. ☑ Check the box next to your user/role (this is **temporary** — we'll switch to a role later)
3. Scroll down:
   - ☑ **Allow key administrators to delete this key**

Click **Next**

## Step 6: Define Key Usage Permissions (Screen 4 of 5)

- **Skip this screen** — leave everything unchecked
- (We'll add Atlassian's permissions directly in the key policy later)

Click **Next**

## Step 7: Review and Edit Key Policy (Screen 5 of 5)

1. Review the auto-generated policy
2. Click **Finish**

✅ **Key is now created!**

---

# 🏁 PHASE 2: Capture Key Details

## Step 8: Copy the Key ARN

1. You'll be redirected to the key details page
2. Under **General configuration**, you'll see:
   - **ARN**: `arn:aws:kms:us-east-1:111122223333:key/1234abcd-...`
   - **Key ID**: `1234abcd-12ab-34cd-56ef-1234567890ab`
3. **Copy both values** — paste into Notepad/text file:

```
Key ARN:    arn:aws:kms:us-east-1:XXXX:key/XXXX
Key ID:     1234abcd-12ab-34cd-56ef-1234567890ab
Region:     us-east-1
Alias:      alias/atlassian-cmk-prod
```

## Step 9: Enable Key Rotation

1. Still on the key details page
2. Click the **Key rotation** tab
3. ☑ Check **Automatically rotate this KMS key every year**
4. Click **Save**

---

# 🏁 PHASE 3: Create the IAM Role

## Step 10: Navigate to IAM

1. In the top search bar, type **IAM**
2. Click **IAM** (Identity and Access Management)

## Step 11: Create the Role

1. In the left sidebar, click **Roles**
2. Click **Create role** (top right)

## Step 12: Select Trusted Entity (Screen 1 of 4)

| Setting | Selection |
|---------|-----------|
| **Trusted entity type** | ⦿ **AWS account** |
| **An AWS account** | ⦿ **This account** |
| **Options** | ☑ **Require MFA** |

Click **Next**

## Step 13: Add Permissions (Screen 2 of 4)

- **Skip** — we'll create a custom policy next
- Don't select anything

Click **Next**

## Step 14: Name, Review, and Create (Screen 3 of 4)

| Field | Value |
|-------|-------|
| **Role name** | `AtlassianCMKAdminRole` |
| **Description** | `Role for administering the Atlassian Cloud CMK` |

### Add Tags:
| Tag Key | Tag Value |
|---------|-----------|
| `Service` | `Atlassian` |
| `Purpose` | `CMK-Admin` |

Click **Create role**

✅ **Role is created!**

---

# 🏁 PHASE 4: Create the IAM Policy

## Step 15: Navigate to Policies

1. In the IAM left sidebar, click **Policies**
2. Click **Create policy**

## Step 16: Define Policy

1. Click the **JSON** tab (switch from Visual)
2. **Delete** the default content
3. **Paste** this policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowKMSKeyAdministration",
            "Effect": "Allow",
            "Action": [
                "kms:DescribeKey",
                "kms:GetKeyPolicy",
                "kms:GetKeyRotationStatus",
                "kms:ListResourceTags",
                "kms:ListGrants",
                "kms:ListKeyPolicies",
                "kms:PutKeyPolicy",
                "kms:UpdateKeyDescription",
                "kms:UpdateAlias",
                "kms:TagResource",
                "kms:UntagResource",
                "kms:EnableKey",
                "kms:DisableKey",
                "kms:EnableKeyRotation",
                "kms:DisableKeyRotation",
                "kms:ScheduleKeyDeletion",
                "kms:CancelKeyDeletion",
                "kms:RevokeGrant"
            ],
            "Resource": "PASTE_YOUR_KEY_ARN_HERE"
        },
        {
            "Sid": "AllowListingKMSKeys",
            "Effect": "Allow",
            "Action": [
                "kms:ListKeys",
                "kms:ListAliases"
            ],
            "Resource": "*"
        }
    ]
}
```

4. **Replace** `PASTE_YOUR_KEY_ARN_HERE` with your actual Key ARN from Step 8
5. Click **Next**

## Step 17: Name and Create Policy

| Field | Value |
|-------|-------|
| **Policy name** | `AtlassianCMKAdminPolicy` |
| **Description** | `Permissions to administer the Atlassian CMK` |

Click **Create policy**

---

# 🏁 PHASE 5: Attach Policy to Role

## Step 18: Attach Policy to the Role

1. Go to **IAM → Roles**
2. Click **AtlassianCMKAdminRole**
3. In the **Permissions** tab, click **Add permissions → Attach policies**
4. Search for `AtlassianCMKAdminPolicy`
5. ☑ Check the box next to it
6. Click **Add permissions**

---

# 🏁 PHASE 6: Configure Role Trust Policy

## Step 19: Update Trust Relationships

1. Still in the role (AtlassianCMKAdminRole)
2. Click the **Trust relationships** tab
3. Click **Edit trust policy**
4. **Replace** the content with:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowSpecificUsersToAssumeRole",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:user/USERNAME_1",
                    "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:user/USERNAME_2"
                ]
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "Bool": {
                    "aws:MultiFactorAuthPresent": "true"
                },
                "NumericLessThan": {
                    "aws:MultiFactorAuthAge": "3600"
                }
            }
        }
    ]
}
```

5. **Replace**:
   - `YOUR_AWS_ACCOUNT_ID` → Your 12-digit AWS account ID
   - `USERNAME_1`, `USERNAME_2` → Actual IAM users who should assume this role

6. Click **Update policy**

### 💡 Copy the Role ARN:
From the role summary at the top, copy the **Role ARN**:
```
arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/AtlassianCMKAdminRole
```

---

# 🏁 PHASE 7: Allow Users to Assume the Role

## Step 20: Create Assume-Role Policy

1. Go to **IAM → Policies → Create policy**
2. Click **JSON** tab
3. Paste:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAssumingAtlassianCMKAdminRole",
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/AtlassianCMKAdminRole"
        }
    ]
}
```

4. Replace `YOUR_AWS_ACCOUNT_ID` with your account ID
5. Click **Next**

| Field | Value |
|-------|-------|
| **Policy name** | `AssumeAtlassianCMKAdminRole` |
| **Description** | `Allows users to assume the Atlassian CMK admin role` |

6. Click **Create policy**

## Step 21: Attach to Users

1. Go to **IAM → Users**
2. Click on each user who should have access
3. Click **Add permissions → Attach policies directly**
4. Search for `AssumeAtlassianCMKAdminRole`
5. ☑ Check it
6. Click **Next → Add permissions**

Repeat for each authorized user.

---

# 🏁 PHASE 8: Update KMS Key Policy to Use the Role

## Step 22: Edit the KMS Key Policy

1. Go back to **KMS → Customer managed keys**
2. Click **atlassian-cmk-prod**
3. Scroll to **Key policy** section
4. Click **Edit** (if in Default view, click **Switch to policy view** first)
5. **Replace** the entire policy with:

```json
{
    "Version": "2012-10-17",
    "Id": "atlassian-cmk-key-policy",
    "Statement": [
        {
            "Sid": "EnableIAMUserPermissions",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:root"
            },
            "Action": "kms:*",
            "Resource": "*"
        },
        {
            "Sid": "AllowKeyAdministrators",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/AtlassianCMKAdminRole"
                ]
            },
            "Action": [
                "kms:Create*",
                "kms:Describe*",
                "kms:Enable*",
                "kms:List*",
                "kms:Put*",
                "kms:Update*",
                "kms:Revoke*",
                "kms:Disable*",
                "kms:Get*",
                "kms:Delete*",
                "kms:TagResource",
                "kms:UntagResource",
                "kms:ScheduleKeyDeletion",
                "kms:CancelKeyDeletion"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AllowAtlassianToUseTheKey",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::ATLASSIAN_AWS_ACCOUNT_ID:root"
            },
            "Action": [
                "kms:Encrypt",
                "kms:Decrypt",
                "kms:ReEncrypt*",
                "kms:GenerateDataKey*",
                "kms:DescribeKey"
            ],
            "Resource": "*"
        },
        {
            "Sid": "AllowAtlassianToCreateGrants",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::ATLASSIAN_AWS_ACCOUNT_ID:root"
            },
            "Action": [
                "kms:CreateGrant",
                "kms:ListGrants",
                "kms:RevokeGrant"
            ],
            "Resource": "*",
            "Condition": {
                "Bool": {
                    "kms:GrantIsForAWSResource": "true"
                }
            }
        }
    ]
}
```

6. **Replace**:
   - `YOUR_AWS_ACCOUNT_ID` → Your AWS account ID (both occurrences)
   - `ATLASSIAN_AWS_ACCOUNT_ID` → Atlassian's AWS account ID (get this from Atlassian admin console during setup)

> ⚠️ **If you don't have Atlassian's Account ID yet**: Remove the two "Atlassian" statements. Add them later when you have the ID.

7. Click **Save changes**

---

# 🏁 PHASE 9: Test the Setup

## Step 23: Test Role Assumption

1. **Sign out** of AWS Console (or open an incognito window)
2. **Sign in** as one of the users listed in the trust policy (e.g., `USERNAME_1`)
3. **Enable MFA session** (if not already active)
4. In the top-right, click your **username → Switch role**
5. Enter:
   - **Account**: Your AWS account ID
   - **Role**: `AtlassianCMKAdminRole`
   - **Display name**: `