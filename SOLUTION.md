# Lab Solution: IAM Policies and Roles

**Student Name:** ___Ahmet Erdogan________________________  
**Date:** ______03.02.2026_____________________  
**Lab Completion Time:** ____80_______ minutes

---

## Part 1: Understanding IAM Policy Structure

### Task 1: Policy Components Explanation

**Explain each component in your own words:**

**Version:**
```
_____________________________________________________________
_____________________________________________________________
```

**Statement:**
```
_____________________________________________________________
_____________________________________________________________
```

**Sid:**
```
_____________________________________________________________
_____________________________________________________________
```

**Effect:**
```
_____________________________________________________________
_____________________________________________________________
```

**Action:**
```
_____________________________________________________________
_____________________________________________________________
```

**Resource:**
```
_____________________________________________________________
_____________________________________________________________
```

---

## Part 2: Custom IAM Policies Created

### S3 Read-Only Policy

**Policy Name:** ___________________________

**Bucket Name Used:** ___________________________

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    
    
    
  ]
}
```

**Screenshot 1: S3 Custom Policy**
![S3 Policy](<img width="1600" height="675" alt="image" src="https://github.com/user-attachments/assets/bd6f32fb-b2da-4972-9caf-fa755b6de61f" />
)

---

### EC2 Start/Stop Policy

**Policy Name:** ___________________________

**Policy ARN:** ___________________________

**Screenshot 2: EC2 Custom Policy**
![EC2 Policy](<img width="1600" height="606" alt="image" src="https://github.com/user-attachments/assets/8bc2bab4-73b0-4a2f-a9b5-0c5bd8311716" />
)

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

**Role Name:** ___________________________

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
![EC2 Role](<img width="1600" height="667" alt="image" src="https://github.com/user-attachments/assets/1defe74c-1bdd-4b8c-a7d4-47d5575c0b32" />
)

---

### Lambda Execution Role

**Role Name:** ___________________________

**Role ARN:** ___________________________

**Attached Policies:**
1. ___________________________
2. ___________________________

**Screenshot 6: Lambda Role**
![Lambda Role](<img width="1600" height="627" alt="image" src="https://github.com/user-attachments/assets/ae0131b9-09c6-4c6d-b367-5de446f1d453" />
)

---

### Cross-Account Access Role

**Role Name:** ___________________________

**Role ARN:** ___________________________

**External Account ID:** ___________________________

**External ID:** ___________________________

**Attached Policies:**
1. ___________________________

**Screenshot 7: Cross-Account Role**
![Cross-Account Role](<img width="1600" height="643" alt="image" src="https://github.com/user-attachments/assets/50744616-ed4c-48b7-b707-7837c0400476" />
)

---

## Part 5: Policy Testing

### Policy Simulator Results

**Policy Tested:** ___________________________

**Test Results:**

| Action | Expected Result | Actual Result | Pass/Fail |
|--------|----------------|---------------|-----------|
| s3:GetObject | Allowed | | ☐ Pass ☐ Fail |
| s3:PutObject | Denied | | ☐ Pass ☐ Fail |
| s3:DeleteObject | Denied | | ☐ Pass ☐ Fail |
| ec2:StartInstances | | | ☐ Pass ☐ Fail |
| ec2:TerminateInstances | | | ☐ Pass ☐ Fail |

**Screenshot 8: Policy Simulator**
![Policy Simulator](<img width="1600" height="676" alt="image" src="https://github.com/user-attachments/assets/f433b0cc-ee94-491c-ae0f-6e60c57ebff2" />
 <img width="1600" height="677" alt="image" src="https://github.com/user-attachments/assets/9837e157-4a0f-4b38-ac08-c89609fa6394" />
 <img width="1600" height="694" alt="image" src="https://github.com/user-attachments/assets/0e39d2c4-b2f4-4949-89b1-0409990475b5" />
)

---

### AWS CLI Testing

**Test 1: S3 List Bucket**
```bash
# Command:

# Output:
_____________________________________________________________
_____________________________________________________________

# Result: ☐ Success ☐ Access Denied
```

**Test 2: S3 Upload File**
```bash
# Command:

# Output:
_____________________________________________________________
_____________________________________________________________

# Result: ☐ Success ☐ Access Denied (Expected)
```

**Test 3: S3 Download File**
```bash
# Command:

# Output:
_____________________________________________________________
_____________________________________________________________

# Result: ☐ Success ☐ Access Denied
```

---

## Part 6: Least Privilege Implementation

### Custom Policy with Conditions

**Policy Name:** ___________________________

**Condition Type Used:** ☐ IP Address ☐ Time Window ☐ MFA ☐ Other: _______

**Policy JSON:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        
      ],
      "Resource": "",
      "Condition": {
        
      }
    }
  ]
}
```

**Rationale for this policy:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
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
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

### 2. Explain the principle of least privilege and how you applied it in this lab.

**Your answer:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

### 3. What is the difference between identity-based and resource-based policies?

**Your answer:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

### 4. When would you use an explicit "Deny" in a policy?

**Your answer:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

### 5. Describe a scenario where you'd use conditions in IAM policies.

**Your answer:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

---

## Summary of Resources Created

**IAM Policies:**
1. ___________________________  (ARN: ___________________________)
2. ___________________________  (ARN: ___________________________)
3. ___________________________  (ARN: ___________________________)

**IAM Roles:**
1. ___________________________  (ARN: ___________________________)
2. ___________________________  (ARN: ___________________________)
3. ___________________________  (ARN: ___________________________)

**Users Modified:**
1. ___________________________

---

## Cleanup Confirmation

- [ ] Detached all custom policies from users
- [ ] Deleted custom IAM policies
- [ ] Detached policies from roles
- [ ] Deleted test IAM roles
- [ ] Verified no resources remain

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
