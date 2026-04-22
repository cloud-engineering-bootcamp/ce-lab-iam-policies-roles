# Lab Solution: IAM Policies and Roles

**Student Name:** Anderson   
**Date:** 22/04/2026 
**Lab Completion Time:** ___________ minutes

---

## Part 1: Understanding IAM Policy Structure

### Task 1: Policy Components Explanation

**Explain each component in your own words:**

**Version:**
```
The version is the identifier used to indicate the format of the policy and shows thelanguage is eing used.
```

**Statement:**
```
It tells what actions are allowed or denied.
```

**Sid:**
```
Is an optional identifier used in IAM policy used to label individual statements to making easier to identify them.
```

**Effect:**
```
It has two values Allow or Deny. It defines if actions on the resources are permited or blocked.

**Action:**
```
Is the specific action your are blocking or allowing.
```

**Resource:**
```
It defines the specific AWS resource that the permissions aply to. For examplo an action being performed on an s4 or a bucket file or database.

---

## Part 2: Custom IAM Policies Created

### S3 Read-Only Policy

**Policy Name:** S3-ReadOnly-SpecificBucket

**Bucket Name Used:** dieciocho-bucket-1

**Policy JSON:**
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    },
    {
      "Sid": "ReadObjectsInBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion"
      ],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}

**Screenshot 1: S3 Custom Policy**
![S3 Policy](screenshots/01-s3-policy.png)

---

### EC2 Start/Stop Policy

**Policy Name:** ___________________________

**Policy ARN:** ___________________________

**Screenshot 2: EC2 Custom Policy**
![EC2 Policy](screenshots/02-ec2-policy.png)

---

### CloudWatch Logs Write Policy

**Policy Name:** ___________________________

**Policy ARN:** ___________________________

**Screenshot 3: CloudWatch Logs Policy**
![CloudWatch Policy](screenshots/03-cloudwatch-policy.png)

---

## Part 3: Policy Attachments

### Policy Attached to User

**User Name:** ___________________________

**Policy Attached:** ___________________________

**Attachment Method:** ☐ Console ☐ CLI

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

**Role Name:** AmazonS3ReadOnlyAccess


**Role ARN:** ___________________________

**Trusted Entity:** ___________________________

**Attached Policies:**
1. ___________________________
2. ___________________________

**Trust Relationship JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    
    
  ]
}
```

**Screenshot 5: EC2 Service Role**
![EC2 Role](screenshots/05-ec2-role.png)

---

### Lambda Execution Role

**Role Name:** 	
Lambda-Basic-Execution-Role

**Role ARN:** arn:aws:iam::101551113442:role/Lambda-Basic-Execution-Role
**Attached Policies:**
AWSLambdaBasicExecutionRole

**Screenshot 6: Lambda Role**
![Lambda Role](screenshots/06-lambda-role.png)

---

### Cross-Account Access Role

**Role Name:** CrossAccount-ReadOnly-Role

**Role ARN:** arn:aws:iam::101551113442:role/Lambda-Basic-Execution-Role

**External Account ID:** Dieciocho

**External ID:** 101551113442

**Attached Policies:**
1. ReadOnlyAccess

**Screenshot 7: Cross-Account Role**
![Cross-Account Role](screenshots/07-cross-account-role.png)

---

## Part 5: Policy Testing

### Policy Simulator Results

**Policy Tested:** S3-ReadOnly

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
aws s3 ls s3://dieciocho-bucket-1/

# Output:2026-04-21 14:24:33 alicebucketironhack
2026-04-21 14:33:36 bubbucketironhack
2026-04-21 14:40:05 bucketcharlieironhack
2026-04-21 15:27:30 dev-bucketbob
2026-04-21 23:00:43 dieciocho-bucket-1
# Result: ☐ Success 
```

**Test 2: S3 Upload File**
```bash
# Command:
aws s3 cp test.txt s3://dieciocho-bucket-1/

# Output:
upload: ./test.txt to s3://dieciocho-bucket-1/test.txt  
# Result: ☐ Success ☐ Access Denied (Expected)
```

**Test 3: S3 Download File**
```bash
# Command: $ aws s3 cp s3://dieciocho-bucket-1/somefile.txt ./

# Output:fatal error: An error occurred (404) when calling the HeadObject operation: Key "somefile.txt" does not exist
_____________________________________________________________
_____________________________________________________________

# Result: ☐ Success Because i asigned the S3ReadOnly to a person who i deleted after but i understand the assigment and the possible ways to do.
```

---

## Part 6: Least Privilege Implementation

### Custom Policy with Conditions

**Policy Name:** ___________________________

**Condition Type Used:** ☐ Time Window _______

**Policy JSON:**
`{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:*"],
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {
          "aws:CurrentTime": "2026-04-22T00:00:00Z"
        },
        "DateLessThan": {
          "aws:CurrentTime": "2026-04-23T00:00:00Z"
        }
      }
    }
  ]
}
```

**Rationale for this policy:**
```
This policy allows EC2 actions only during a specific time period using IAM conditions.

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
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::101551113442:user/test-developer --action-names s3:GetObject --resource-arns arn:aws:s3:::dieciocho-bucket-1/*
```

**Resolution:**
```
The user had correct read permissions
```

**Screenshot 9: Troubleshooting Output**
![Troubleshooting](screenshots/09-troubleshooting.png)

---

## Reflection Questions

### 1. Why are IAM roles preferred over access keys for EC2 instances?

**Your answer:**
```
because they are more secure and easier to manage. They do not require storing permanent credentials on the instance, and AWS automatically provides temporary permissions when needed.
```

### 2. Explain the principle of least privilege and how you applied it in this lab.

**Your answer:**
```
giving only the minimum permissions needed to do a task. In this lab, it was applied by allowing only read access (s3:GetObject) to a specific S3 bucket, while blocking other actions like uploading or deleting objects
```

### 3. What is the difference between identity-based and resource-based policies?

**Your answer:**
```
Identity-based policies are attached to users, groups, or roles and define what actions they are allowed to perform. Resource-based policies are attached directly to resources and define who can access them.
```

### 4. When would you use an explicit "Deny" in a policy?

**Your answer:**
```
An explicit “Deny” is used to block an action even if other policies allow it. It is used to enforce strict security rules.
```

### 5. Describe a scenario where you'd use conditions in IAM policies.

**Your answer:**
```
A common use of conditions in IAM policies is to allow access only from a specific IP address such as a company network and deny access from anywhere else

```

---

## Summary of Resources Created

**IAM Policies:**
1. S3-ReadOnly-SpecificBucket (ARN:arn:aws:iam::101551113442:policy/S3-ReadOnly-SpecificBucket 
2.AWSLambdaBasicExecutionRole   (ARN:arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole 
3:AmazonS3ReadOnlyAccess.arn
(ARN:aws:iam::aws:policy/AmazonS3ReadOnlyAccess  

**IAM Roles:**
1.EC2-S3-ReadOnly-Role (ARN:arn:aws:iam::101551113442:instance-profile/EC2-S3-ReadOnly-Role
2. Lambda-Basic-Execution-Role (ARN:arn:aws:iam::101551113442:role/Lambda-Basic-Execution-Role 
3.CrossAccount-ReadOnly-Role  (ARN:arn:aws:iam::101551113442:role/CrossAccount-ReadOnly-Role

**Users Modified:**
1. dieciocho 101551113442

---

## Cleanup Confirmation

- [√] Detached all custom policies from users
- [√] Deleted custom IAM policies
- [√] Detached policies from roles
- [√] Deleted test IAM roles
- [√] Verified no resources remain

**Cleanup Commands:**
```bash

Deleted from AWS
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
