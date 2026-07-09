# Lab Solution: IAM Policies and Roles

**Student Name:** Adnan Nooruddin  
**Date:** 09.07.2026  
**Lab Completion Time:** 2 hours

---

## Part 1: Understanding IAM Policy Structure

### Task 1: Policy Components Explanation

**Explain each component in your own words:**

**Version:**
it is policy language version. it is not the creation date of the policy. it tell AWS which policy syntax to use

**Statement:**
it is the main part of the policy. it contains one or more permission rules

**Sid:**
it is a Statement ID. it is optional. it helps to identity the rule

**Effect:**
this tell AWS whether to allow or deny the action

**Action:**
this specifies what the user can do

**Resource:**
This specifies which AWS resource the policy applies to.
---

## Part 2: Custom IAM Policies Created

### S3 Read-Only Policy

**Policy Name:** S3-ReadOnly-SpecificBucket

**Bucket Name Used:** dev-bucket-128

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    
    
    
  ]
}
```

**Screenshot 1: S3 Custom Policy**
![S3 Policy](screenshots/01-s3-policy.png)

---

### EC2 Start/Stop Policy

**Policy Name:** 
EC2-StartStop-Only 

**Policy ARN:** *

**Screenshot 2: EC2 Custom Policy**
![EC2 Policy](screenshots/02-ec2-policy.png)

---

### CloudWatch Logs Write Policy

**Policy Name:** CloudWatch-Logs-Write-Only
**Policy ARN:** arn:aws:iam::128529977749:policy/CloudWatch-Logs-Write-Only

**Screenshot 3: CloudWatch Logs Policy**
![CloudWatch Policy](screenshots/03-cloudwatch-policy.png)

---

## Part 3: Policy Attachments

### Policy Attached to User

**User Name:** test-developer

**Policy Attached:** S3-ReadOnly-SpecificBucket

**Attachment Method:** ☐ Console ☐ CLI

**CLI Command (if used):**
```bash
aws iam list-policies --scope Local --query 'Policies[?PolicyName==`S3-ReadOnly-SpecificBucket`].Arn' --output text

aws iam attach-user-policy --user-name test-developer --policy-arn arn:aws:iam::128529977749:policy/S3-ReadOnly-SpecificBucket
```

**Screenshot 4: Policy Attached**
![Policy Attachment](screenshots/04-policy-attached.png)

---

## Part 4: IAM Roles Created

### EC2 Service Role

**Role Name:** EC2-S3-ReadOnly-Role 

**Role ARN:** arn:aws:iam::128529977749:role/EC2-S3-ReadOnly-Role 

**Trusted Entity:** ___________________________

**Attached Policies:**
1. AmazonS3ReadOnlyAccess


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

**Role ARN:** arn:aws:iam::128529977749:role/Lambda-Basic-Execution-Role

**Attached Policies:**
1. AWSLambdaBasicExecutionRole
2. CloudWatch-Logs-Write-Only

**Screenshot 6: Lambda Role**
![Lambda Role](screenshots/06-lambda-role.png)

---

### Cross-Account Access Role

**Role Name:** CrossAccount-ReadOnly-Role

**Role ARN:** arn:aws:iam::128529977749:role/CrossAccount-ReadOnly-Role

**External Account ID:** unique-external-id-128

**External ID:** 128529977749

**Attached Policies:**

1. AmazonEC2ReadOnlyAccess
2. AmazonS3ReadOnlyAccess

**Screenshot 7: Cross-Account Role**
![Cross-Account Role](screenshots/07-cross-account-role.png)

---

## Part 5: Policy Testing

### Policy Simulator Results

**Policy Tested:** S3-ReadOnly-SpecificBucket

**Test Results:**

| Action           | Expected Result | Actual Result | Pass/Fail |
|------------------|---------------- |---------------|-----------|
| s3:GetObject     | Allowed         | Allowed       |  ✅ Pass  |
| s3:PutObject     | Denied          | Denied        |  ✅ Pass  |
| s3:DeleteObject  | Denied          | Denied        |✅ Pass    |

**Screenshot 8: Policy Simulator**
![Policy Simulator](screenshots/08-policy-simulator.png)

---

### AWS CLI Testing

**Test 1: S3 List Bucket**
```bash
# Command:
aws s3 ls s3://dev-bucket-128/

# Output:
NA

# Result: ✅ Success 
```

**Test 2: S3 Upload File**
```bash
# Command:
echo "test" > test.txt
aws s3 cp test.txt s3://dev-bucket-128/
# Output:
upload failed: ./test.txt to s3://dev-bucket-128/test.txt An error occurred (AccessDenied) when calling the PutObject operation: User: arn:aws:iam::128529977749:user/test-developer is not authorized to perform: s3:PutObject on resource: "arn:aws:s3:::dev-bucket-128/test.txt" because no identity-based policy allows the s3:PutObject action
# Result:  ❌  Access Denied
```

**Test 3: S3 Download File**
```bash
# Command:
aws s3 cp s3://dev-bucket-128/test.txt ~/Downloads/

# Output:
download: s3://dev-bucket-128/test.txt to Downloads/test.txt  
# Result: ✅ Success ☐ Access Denied
```

---

## Part 6: Least Privilege Implementation

### Custom Policy with Conditions

**Policy Name:** 
S3-ReadOnly-SpecificBucket 

**Condition Type Used:**  ✅ Time Window 

**Policy JSON:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::dev-bucket-128",
            "Condition": {
                "DateGreaterThan": {
                    "aws:CurrentTime": "2026-01-14T00:00:00Z"
                },
                "DateLessThan": {
                    "aws:CurrentTime": "2026-01-15T00:00:00Z"
                }
            }
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::dev-bucket-128/*"
        }
    ]
}
```

**Rationale for this policy:**
```
This policy allows users to securely download files from the S3 bucket while limiting bucket listing to a specific time period, following the principle of least privilege to improve security and reduce unnecessary access
```

---

## Part 7: Troubleshooting

### Issue Encountered (if any)

**Issue Description:**
```
aws: [ERROR]: An error occurred (AccessDenied) when calling the GetUserPolicy operation: User: arn:aws:iam::128529977749:user/test-developer is not authorized to perform: iam:GetUserPolicy on resource: user test-developer because no identity-based policy allows the iam:GetUserPolicy action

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
IAM roles are preferred for EC2 because they provide temporary, automatically rotated credentials, improve security, eliminate the need to store access keys, and make permission management easier.
```

### 2. Explain the principle of least privilege and how you applied it in this lab.

**Your answer:**
```
The principle of least privilege means granting only the minimum permissions needed to perform a task. In this lab, I applied it by creating an IAM user with only S3 read-only permissions for a specific bucket instead of giving full administrator access, ensuring the user could access only the required resources.
```

### 3. What is the difference between identity-based and resource-based policies?

**Your answer:**
```
Identity-based policies are attached to IAM identities and define what actions they can perform. Resource-based policies are attached to AWS resources and define who can access those resources.
```

### 4. When would you use an explicit "Deny" in a policy?

**Your answer:**
```
An explicit Deny is used to override any Allow permissions and block specific actions or resources. It is useful for enforcing security restrictions, protecting critical resources, and preventing accidental or unauthorized changes
```

### 5. Describe a scenario where you'd use conditions in IAM policies.

**Your answer:**
```
IAM policy conditions are used to add extra security rules by controlling when, where, or how permissions can be used. For example, allowing access to an S3 bucket only from a company IP address or only when MFA is enabled.
```

---

## Summary of Resources Created

**IAM Policies:**
1. CloudWatch-Logs-Write-Only  (ARN: arn:aws:iam::128529977749:policy/CloudWatch-Logs-Write-Only)
2. DevBucketAccessPolicy  (ARN: arn:aws:iam::128529977749:policy/DevBucketAccessPolicy)
3. EC2-StartStop-Only  (ARN: arn:aws:iam::128529977749:policy/EC2-StartStop-Only)

**IAM Roles:**
1. EC2-S3-ReadOnly-Role    (ARN: arn:aws:iam::128529977749:instance-profile/EC2-S3-ReadOnly-Role)
2. Lambda-Basic-Execution-Role  (ARN: arn:aws:iam::128529977749:role/Lambda-Basic-Execution-Role)
3. CrossAccount-ReadOnly-Role  (ARN: arn:aws:iam::128529977749:role/CrossAccount-ReadOnly-Role)

**Users Modified:**
1. ___________________________

---

## Cleanup Confirmation

- ✅ Detached all custom policies from users
- ✅ Deleted custom IAM policies
- ✅ Detached policies from roles
- [ ] Deleted test IAM roles
- ✅ Verified no resources remain

**Cleanup Commands:**
```bash
I did the cleanup from AWS ClI
```

---

## Self-Assessment

**Rate your understanding (1-5):**

| Concept | Before Lab | After Lab | Improvement |
|---------|-----------|-----------|-------------|
| IAM Policy Structure | 0/5 | 3/5 | +3 |
| Custom Policy Creation | 0/5 | 2/5 | +2 |
| IAM Roles | 0/5 | 3/5 | +3 |
| Service Roles | 0/5 | 3/5 | +3 |
| Trust Relationships | 0/5 | 2/5 | +2 |
| Policy Testing | 0/5 | 2/5 | +2 |
| Least Privilege | 0/5 | 3/5 | +3 |
| Troubleshooting IAM | 0/5 | 1/5 | +1 |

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
