# Lab Solution: IAM Policies and Roles

**Student Name:** Mos
**Date:** 21.04.2026
**Lab Completion Time:** 90 minutes

---

## Part 1: Understanding IAM Policy Structure

### Task 1: Policy Components Explanation

**Explain each component in your own words:**

**Version:**
```
The policy language version — always set to "2012-10-17". This tells AWS which syntax rules to use when interpreting the policy document.
```

**Statement:**
```
The core of the policy, an array that holds one or more permission blocks. 
Each block defines what is allowed or denied, and for which resources.
```

**Sid:**
```
An optional label you give a statement to identify it. 
Useful for organizing complex policies and understanding what each block does at a glance.
```

**Effect:**
```
Controls whether the statement grants or blocks access. 
The only two values are Allow and Deny and Deny always wins if both apply.
```

**Action:**
```
The specific AWS operations being permitted or denied, written in service:action format for example "s3:GetObject".
```

**Resource:**
```
The specific AWS resource the actions apply to, identified by their ARN. 
We can use "*" to target all resources, or a specific ARN to narrow scope.
```

---

## Part 2: Custom IAM Policies Created

### S3 Read-Only Policy

**Policy Name:** S3-ReadOnly-SpecificBucket

**Bucket Name Used:** test-bucket-123-m

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSpecificBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::test-bucket-123-m"
    },
    {
      "Sid": "ReadObjectsInBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::test-bucket-123-m/*"
    }
  ]
}
```

**Screenshot 1: S3 Custom Policy**
![S3 Policy](screenshots/01-s3-policy.png)

---

### EC2 Start/Stop Policy

**Policy Name:** EC2-StartStop-Only

**Policy ARN:** arn:aws:iam::120822896302:policy/EC2-StartStop-Only

**Screenshot 2: EC2 Custom Policy**
![EC2 Policy](screenshots/02-ec2-policy.png)

---

### CloudWatch Logs Write Policy

**Policy Name:** CloudWatch-Logs-Write-Only

**Policy ARN:** arn:aws:iam::120822896302:policy/CloudWatch-Logs-Write-Only

**Screenshot 3: CloudWatch Logs Policy**
![CloudWatch Policy](screenshots/03-cloudwatch-policy.png)

---

## Part 3: Policy Attachments

### Policy Attached to User

**User Name:** test-developer

**Policy Attached:** S3-ReadOnly-SpecificBucket

**Attachment Method:** ☐ Console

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

**Role ARN:** arn:aws:iam::120822896302:role/EC2-S3-ReadOnly-Role

**Trusted Entity:** ec2.amazonaws.com

**Attached Policies:**
1. AmazonS3ReadOnlyAccess


**Trust Relationship JSON:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

**Screenshot 5: EC2 Service Role**
![EC2 Role](screenshots/05-ec2-role.png)

---

### Lambda Execution Role

**Role Name:** Lambda-Basic-Execution-Role

**Role ARN:** arn:aws:iam::120822896302:role/Lambda-Basic-Execution-Role

**Attached Policies:**
1. AWSLambdaBasicExecutionRole


**Screenshot 6: Lambda Role**
![Lambda Role](screenshots/06-lambda-role.png)

---

### Cross-Account Access Role

**Role Name:** CrossAccount-ReadOnly-Role

**Role ARN:** arn:aws:iam::120822896302:role/CrossAccount-ReadOnly-Role

**External Account ID:** 120822896302

**External ID:** unique-external-id-123

**Attached Policies:**
1. AmazonS3ReadOnlyAccess

**Screenshot 7: Cross-Account Role**
![Cross-Account Role](screenshots/07-cross-account-role.png)

---

## Part 5: Policy Testing

### Policy Simulator Results

**Policy Tested:** AmazonS3ReadOnlyAccess

**Test Results:**

| Action | Expected Result | Actual Result | Pass/Fail |
|--------|----------------|---------------|-----------|
| s3:GetObject | Allowed | | Pass |
| s3:PutObject | Denied | | Fail |
| s3:DeleteObject | Denied | | Fail |
| ec2:StartInstances | Denied | |  ☐ Fail |
| ec2:TerminateInstances | Denied | |  ☐ Fail |

**Screenshot 8: Policy Simulator**
![Policy Simulator](screenshots/08-policy-simulator.png)

---

### AWS CLI Testing

**Test 1: S3 List Bucket**
```bash
# Command:
aws s3 ls s3://test-bucket-123-m/

# Output:
Nothing

# Result: Success
```

**Test 2: S3 Upload File**
```bash
# Command: 
aws s3 cp test.txt s3://test-bucket-123-m/

# Output:
upload failed: ./test.txt to s3://test-bucket-123-m/test.txt An error occurred (AccessDenied) when calling the PutObject operation: User: arn:aws:iam::120822896302:user/test-developer is not authorized to perform: s3:PutObject on resource: "arn:aws:s3:::test-bucket-123-m/test.txt" because no identity-based policy allows the s3:PutObject action

# Result: Access Denied (Expected)
```

**Test 3: S3 Download File**
```bash
# Command: 
aws s3 cp s3://test-bucket-123-m/somefile.txt ./

# Output:
download: s3://test-bucket-123-m/somefile.txt to ./somefile.txt

# Result: Success
```

---

## Part 6: Least Privilege Implementation

### Custom Policy with Conditions

**Policy Name:** WorkingHoursDev

**Condition Type Used:** ☐ IP Address ☐ Time Window ☐ MFA ☐ Other: Time Window

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:*"],
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {"aws:CurrentTime": "2026-01-01T00:00:00Z"},
        "DateLessThan": {"aws:CurrentTime": "2026-12-31T00:00:00Z"},
        "StringLike": {"aws:CurrentTime": ["*T09:*", "*T10:*", "*T11:*", "*T12:*", "*T13:*", "*T14:*", "*T15:*", "*T16:*"]}
      }
    }
  ]
}
```

**Rationale for this policy:**
```
Access to this instance should only be during working time from 9:00 to 16:00. It is meants for a dev environment.
```

---

## Part 7: Troubleshooting

### Issue Encountered (if any)

**Issue Description:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Commands Used to Diagnose:**
```bash
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Resolution:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Screenshot 9: Troubleshooting Output**
![Troubleshooting](screenshots/09-troubleshooting.png)

---

## Reflection Questions

### 1. Why are IAM roles preferred over access keys for EC2 instances?

**Your answer:**
```
IAM roles are preferred because EC2 instances can receive temporary credentials automatically.
Roles also make it easier to change or revoke permissions centrally without logging in to the instance.
```

### 2. Explain the principle of least privilege and how you applied it in this lab.

**Your answer:**
```
Least privilege means granting only the permissions required to complete a task, and nothing else.
S3 policy allowed only ListBucket, GetObject, and GetObjectVersion for one specific bucket instead of all S3 actions.
Also the CloudWatch policy was limited to log-writing actions needed by applications and Lambda.
```

### 3. What is the difference between identity-based and resource-based policies?

**Your answer:**
```
Identity-based policies are attached to IAM identities such as users, groups, or roles and define what that identity can do.
Resource-based policies are attached directly to a resource, such as an S3 bucket, and define who can access that resource.
```

### 4. When would you use an explicit "Deny" in a policy?

**Your answer:**
```
I would use an explicit Deny when an action must be blocked even if another policy allows it.
Explicit Deny is useful for guardrails because it overrides any Allow.
```

### 5. Describe a scenario where you'd use conditions in IAM policies.

**Your answer:**
```
Conditions are useful when access should depend on context, not just the action and resource.
For example, a developer policy could allow EC2 access only during working hours, or allow S3 access only from a trusted office IP range.
```

---

## Summary of Resources Created

**IAM Policies:**
1. S3-ReadOnly-SpecificBucket  (ARN: arn:aws:iam::120822896302:policy/S3-ReadOnly-SpecificBucket)
2. EC2-StartStop-Only  (ARN: arn:aws:iam::120822896302:policy/EC2-StartStop-Only)
3. CloudWatch-Logs-Write-Only  (ARN: arn:aws:iam::120822896302:policy/CloudWatch-Logs-Write-Only)

**IAM Roles:**
1. EC2-S3-ReadOnly-Role  (ARN: arn:aws:iam::120822896302:role/EC2-S3-ReadOnly-Role)
2. Lambda-Basic-Execution-Role  (ARN: arn:aws:iam::120822896302:role/Lambda-Basic-Execution-Role)
3. CrossAccount-ReadOnly-Role  (ARN: arn:aws:iam::120822896302:role/CrossAccount-ReadOnly-Role)

**Users Modified:**
1. test-developer


---

## Cleanup Confirmation

- [x] Detached all custom policies from users
- [x] Deleted custom IAM policies
- [x] Detached policies from roles
- [x] Deleted test IAM roles
- [x] Verified no resources remain

**Cleanup Commands:**
```bash
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

---

## Self-Assessment

**Rate your understanding (1-5):**

| Concept | Before Lab | After Lab | Improvement |
|---------|-----------|-----------|-------------|
| IAM Policy Structure | 4/5 | 5/5 | +1 |
| Custom Policy Creation | 3/5 | 4/5 | +1 |
| IAM Roles | 3/5 | 4/5 | +1 |
| Service Roles | 3/5 | 5/5 | +2 |
| Trust Relationships | 2/5 | 3/5 | +1 |
| Policy Testing | 1/5 | 3/5 | +2 |
| Least Privilege | 3/5 | 4/5 | +1 |
| Troubleshooting IAM | 3/5 | 4/5 | +1 |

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
