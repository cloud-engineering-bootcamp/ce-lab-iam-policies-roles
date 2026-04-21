# Lab Solution: IAM Policies and Roles

**Student Name:** Guangzheng Li
**Date:** 21/04/2026
**Lab Completion Time:** 150 minutes

---

## Part 1: Understanding IAM Policy Structure

### Task 1: Policy Components Explanation

**Explain each component in your own words:**

**Version:**
```
Specifies the language syntax version. Much like a programming language version (e.g., Python 3.12), it tells AWS how to interpret the policy logic. The current standard is 2012-10-17.
```

**Statement:**
```
The main body of the policy. It is an array [] that can contain multiple individual permission rules, allowing you to bundle different permissions into a single document.
```

**Sid:**
```
An optional identifier that provides a description for each statement. It helps organize and distinguish different blocks of permissions within the same policy.
```

**Effect:**
```
Determines whether the statement results in an "Allow" or a "Deny". It defines the outcome of the permissions listed in that specific block. Note: "Deny" always takes precedence.
```

**Action:**
```
Defines the specific operations or API calls allowed or denied (e.g., s3:GetObject or ec2:RunInstances). It answers the question: "What can the user do?"
```

**Resource:**
```
Specifies the specific AWS objects (identified by ARNs) the actions apply to. It defines the scope of the permission, answering the question: "Which specific resources are affected?"
```

---

## Part 2: Custom IAM Policies Created

### S3 Read-Only Policy

**Policy Name:** S3-ReadOnly-SpecificBucket

**Bucket Name Used:** dev-bucket-047612973365

**Policy JSON:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ListSpecificBucket",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::dev-bucket-047612973365"
        },
        {
            "Sid": "ReadObjectsInBucket",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::dev-bucket-047612973365/*"
        }
    ]
}
```

**Screenshot 1: S3 Custom Policy**
![S3 Policy](screenshots/01-s3-policy.png)

---

### EC2 Start/Stop Policy

**Policy Name:** EC2-StartStop-Only

**Policy ARN:** arn:aws:iam::047612973365:policy/EC2-StartStop-Only

**Screenshot 2: EC2 Custom Policy**
![EC2 Policy](screenshots/02-ec2-policy.png)

---

### CloudWatch Logs Write Policy

**Policy Name:** CloudWatch-Logs-Write-Only

**Policy ARN:** arn:aws:iam::047612973365:policy/CloudWatch-Logs-Write-Only

**Screenshot 3: CloudWatch Logs Policy**
![CloudWatch Policy](screenshots/03-cloudwatch-policy.png)

---

## Part 3: Policy Attachments

### Policy Attached to User

**User Name:** alice

**Policy Attached:** S3-ReadOnly-SpecificBucket

**Attachment Method:** Console

**CLI Command (if used):**
```bash
_____________________________________________________________
_____________________________________________________________
```

**Screenshot 4: Policy Attached**
![Policy Attachment](screenshots/04-policy-attached.png)

---

## Part 4: IAM Roles Created

### EC2 Service Role

**Role Name:** EC2-S3-ReadOnly-Role

**Role ARN:** arn:aws:iam::047612973365:instance-profile/EC2-S3-ReadOnly-Role

**Trusted Entity:** EC2

**Attached Policies:**
1. AmazonS3ReadOnlyAccess
2. ___________________________

**Trust Relationship JSON:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*",
                "s3:Describe*",
                "s3-object-lambda:Get*",
                "s3-object-lambda:List*"
            ],
            "Resource": "*"
        }
    ]
}
```

**Screenshot 5: EC2 Service Role**
![EC2 Role](screenshots/05-ec2-role.png)

---

### Lambda Execution Role

**Role Name:** Lambda-Basic-Execution-Role

**Role ARN:** arn:aws:iam::047612973365:role/Lambda-Basic-Execution-Role

**Attached Policies:**
1. AWSLambdaBasicExecutionRole
2. CloudWatch-Logs-Write-Only

**Screenshot 6: Lambda Role**
![Lambda Role](screenshots/06-lambda-role.png)

---

### Cross-Account Access Role

**Role Name:** CrossAccount-ReadOnly-Role

**Role ARN:** [___________________________](https://signin.aws.amazon.com/switchrole?roleName=CrossAccount-ReadOnly-Role&account=047612973365)

**External Account ID:** 047612973365

**External ID:** unique-external-id-123

**Attached Policies:**
1. AIDevOpsAgentReadOnlyAccess

**Screenshot 7: Cross-Account Role**
![Cross-Account Role](screenshots/07-cross-account-role.png)

---

## Part 5: Policy Testing

### Policy Simulator Results

**Policy Tested:** S3-ReadOnly-SpecificBucket

**Test Results:**

| Action | Expected Result | Actual Result | Pass/Fail |
|--------|----------------|---------------|-----------|
| s3:GetObject | Allowed | | ☐ Pass ☐ Fail |
| s3:PutObject | Denied | | ☐ Pass ☐ Fail |
| s3:DeleteObject | Denied | | ☐ Pass ☐ Fail |
| ec2:StartInstances | | | ☐ Pass ☐ Fail |
| ec2:TerminateInstances | | | ☐ Pass ☐ Fail |

**Screenshot 8: Policy Simulator**
![Policy Simulator](screenshots/08-policy-simulator.png)

---

### AWS CLI Testing

**Test 1: S3 List Bucket**
```bash
# Command:
aws s3 ls s3://dev-bucket-047612973365/
# Output:
# nothing

# Result: ☐ Success ☐ Access Denied
```

**Test 2: S3 Upload File**
```bash
# Command:
echo "test" > test.txt
aws s3 cp test.txt s3://dev-bucket-047612973365/

# Output:
upload: ./test.txt to s3://dev-bucket-047612973365/test.txt

# Result: ☐ Success ☐ Access Denied (Expected)
```

**Test 3: S3 Download File**
```bash
# Command:
aws s3 cp s3://dev-bucket-047612973365/test.txt ./
# Output:
download: s3://dev-bucket-047612973365/test.txt to ./test.txt

# Result: ☐ Success ☐ Access Denied
```

---

## Part 6: Least Privilege Implementation

### Custom Policy with Conditions

**Policy Name:** limit-s3-access-by-ip

**Condition Type Used:** ☐ IP Address ☐ Time Window ☐ MFA ☐ Other: _______

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": "*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

**Rationale for this policy:**
```
Limit S3 access by IP address
```

---

## Part 7: Troubleshooting

### Issue Encountered (if any)

**Issue Description:**
```
aws: [ERROR]: An error occurred (NoSuchEntity) when calling the GetUserPolicy operation: The user policy with name limit-s3-access-by-ip cannot be found.
```

**Commands Used to Diagnose:**
```bash
aws iam get-policy-version \
    --policy-arn arn:aws:iam::047612973365:policy/limit-s3-access-by-ip \
    --version-id v1
```

**Resolution:**
```
The error occurred because limit-s3-access-by-ip is a Managed Policy, not an Inline Policy.
```

**Screenshot 9: Troubleshooting Output**
![Troubleshooting](screenshots/09-troubleshooting.png)

---

## Reflection Questions

### 1. Why are IAM roles preferred over access keys for EC2 instances?

**Your answer:**
```
IAM roles are more secure because they provide temporary, short-lived credentials that are automatically rotated by AWS. This eliminates the risk of hardcoding long-term access keys on the instance, which could be compromised if the server is breached.
```

### 2. Explain the principle of least privilege and how you applied it in this lab.

**Your answer:**
```
The Principle of Least Privilege means granting only the minimum permissions necessary to perform a task. In this lab, I applied it by creating a custom policy that limited S3 access to a specific bucket and read-only actions, instead of granting full access to all S3 resources.
```

### 3. What is the difference between identity-based and resource-based policies?

**Your answer:**
```
Identity-based policies are attached to IAM users, groups, or roles to define what that identity can do. Resource-based policies (like S3 Bucket Policies) are attached directly to a resource to specify which principals have permission to access it.
```

### 4. When would you use an explicit "Deny" in a policy?

**Your answer:**
```
An explicit "Deny" is used to ensure a specific action is strictly prohibited, as it overrides any "Allow" statements. It is commonly used for safety rails, such as preventing the deletion of production databases or restricting access from unauthorized IP ranges.
```

### 5. Describe a scenario where you'd use conditions in IAM policies.

**Your answer:**
```
Conditions are used for context-aware security. For example, you can enforce a policy that only allows EC2 instance termination if the user has authenticated with MFA, or restrict S3 uploads to originate only from a specific Corporate IP address range.
```

---

## Summary of Resources Created

**IAM Policies:**
1. DevBucketAccessPolicy  (ARN: arn:aws:iam::047612973365:policy/DevBucketAccessPolicy)
2. CloudWatch-Logs-Write-Only  (ARN: arn:aws:iam::047612973365:policy/CloudWatch-Logs-Write-Only)
3. EC2-StartStop-Only  (ARN: arn:aws:iam::047612973365:policy/EC2-StartStop-Only)

**IAM Roles:**
1. S3-ReadOnly-SpecificBucket  (ARN: arn:aws:iam::047612973365:policy/S3-ReadOnly-SpecificBucket)
2. EC2-StartStop-Only  (ARN: arn:aws:iam::047612973365:policy/EC2-StartStop-Only)
3. CloudWatch-Logs-Write-Only  (ARN: arn:aws:iam::047612973365:policy/CloudWatch-Logs-Write-Only)


**Users Modified:**
1. muzixiaowuwuyi-user1

---

## Cleanup Confirmation

- [ ] Detached all custom policies from users
- [ ] Deleted custom IAM policies
- [ ] Detached policies from roles
- [ ] Deleted test IAM roles
- [ ] Verified no resources remain

**Cleanup Commands:**
```bash
clear
```

---

## Self-Assessment

**Rate your understanding (1-5):**

| Concept | Before Lab | After Lab | Improvement |
|---------|-----------|-----------|-------------|
| IAM Policy Structure | ___/5 | ___/5 | +___ |
| Custom Policy Creation | ___/5 | ___/5 | +___ |
| IAM Roles | ___/5 | ___/5 | +___ |
| Service Roles | ___/5 | ___/5 | +___ |
| Trust Relationships | ___/5 | ___/5 | +___ |
| Policy Testing | ___/5 | ___/5 | +___ |
| Least Privilege | ___/5 | ___/5 | +___ |
| Troubleshooting IAM | ___/5 | ___/5 | +___ |

---

## Instructor Verification

**Instructor Name:** ___________________________

**Date Reviewed:** ___________________________

**All policies validated:** ☐ Yes ☐ No

**Roles properly configured:** ☐ Yes ☐ No

**Comments:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Grade/Status:** ___________________________

---

**Lab Status:** ☐ Complete ☐ Needs Revision

**Submission Date:** ___________________________
