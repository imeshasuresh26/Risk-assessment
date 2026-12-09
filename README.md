# Risk-assessment
# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
# Name: Imesha . S
## AIM
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## OBJECTIVE
- To understand AWS CloudTrail and its purpose.
- To monitor cloud activities using Event History.
- To identify user identity and AWS service activities.
- To analyze recorded AWS events.
- To understand how CloudTrail supports auditing, accountability, and security monitoring.

## REQUIREMENTS
- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

---

# PART A — ACCESS AWS CLOUDTRAIL

### STEP 1: Login to AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type `CloudTrail`.
4. Select **AWS CloudTrail**.

**Screenshot: AWS Management Console – CloudTrail Search**
<img width="1565" height="801" alt="image" src="https://github.com/user-attachments/assets/be1e9c34-2996-400b-b1aa-b666385f454b" />
<img width="1582" height="762" alt="image" src="https://github.com/user-attachments/assets/b7c3ca64-e662-4bff-9095-a076839b76f4" />

### STEP 2: Open Event History

1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activities.
3. Review the available events.

The Event History page displays the following information:

- Event Time
- Username
- Event Name
- Event Source
- Resource Type
- Resource Name

**Screenshot: CloudTrail Event History**

<img width="1562" height="796" alt="image" src="https://github.com/user-attachments/assets/7b50debc-7dc7-4a74-a67d-08775cd815fb" />

---

# PART B — ANALYZE A CLOUDTRAIL EVENT

### STEP 3: Select an Event

1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and event record/JSON.
4. Select the `CreateBucket` event.

### STEP 4: Analyze the CreateBucket Event

The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

**Event Observation Table**

| Parameter | Observation |
|---|---|
| Event Time | December 01, 2026, 21:50:17 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | none |
| Activity | S3 bucket creation |

**Meaning of Important Fields**

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred |
| User Name | User/identity associated with the activity |
| Event Name | AWS operation that was performed |
| Event Source | AWS service that generated the event |
| AWS Region | Region where the activity occurred |
| Read-only | Indicates whether the event was only a read operation or involved a change |
| Error Code | Indicates whether an error occurred |

**Screenshot: CreateBucket Event Details**

<img width="1562" height="796" alt="image" src="https://github.com/user-attachments/assets/39ee66bb-9819-42b9-88c4-b3e362f32e85" />


---

# PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

### STEP 5: Select Another Event

1. Return to **CloudTrail → Event History**.
2. Select another event named `AutomatedDefaultVpcCreation` associated with Amazon EC2.
3. Open its details.
4. Record the important fields.

### STEP 6: Analyze the Second Event

**Event Observation Table**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:19:48 (UTC+05:30) |
| User Name | - |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | Automated default VPC creation |

**Screenshot: Second CloudTrail Event Details**

<img width="1552" height="797" alt="image" src="https://github.com/user-attachments/assets/cc685c55-36a8-48db-aeb6-38472e660673" />

---

# PART D — COMPARE THE EVENTS

### STEP 7: Prepare the Audit Comparison

The two CloudTrail events are compared based on their event time, user identity, event name, service, region, and operation status.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | December 01, 2026, 21:50:17 | October 31, 2026, 10:19:48 |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | none | - |
| Activity | S3 bucket creation | Automated VPC creation |

---

# PART E — SECURITY AUDIT ANALYSIS

### STEP 8: Identify Who, What, When, Where, and Result

#### Event 1 — CreateBucket

- **WHO?** The AWS root user (B MARLIYA BANU).
- **WHAT?** Created an Amazon S3 bucket (`marliya-cloudtrail-lab-2026`) through the `CreateBucket` API call.
- **WHEN?** December 01, 2026, at 21:50:17 (UTC+05:30).
- **WHERE?** Asia Pacific (Mumbai) Region (`ap-south-1`).
- **RESULT?** The operation succeeded with no error code generated.

#### Event 2 — AutomatedDefaultVpcCreation

- **WHO?** An automated AWS service process triggered by Amazon EC2 (`ec2.amazonaws.com`; User Name: `-`).
- **WHAT?** Automatically created the default Virtual Private Cloud (VPC) through `AutomatedDefaultVpcCreation`.
- **WHEN?** October 31, 2026, at 10:19:48 (UTC+05:30).
- **WHERE?** Asia Pacific (Mumbai) Region (`ap-south-1`).
- **RESULT?** The operation succeeded with no error code generated.

### STEP 9: Prepare the Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| December 01, 2026, 21:50:17 | root | CreateBucket | Amazon S3 | ap-south-1 | false | Success | S3 bucket creation |
| October 31, 2026, 10:19:48 | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | Success | Automated VPC creation |

---

# PART F — SCREENSHOTS TO SUBMIT

Capture and submit the following screenshots:


# 1 . AWS CloudTrail Dashboard 
<img width="1567" height="797" alt="image" src="https://github.com/user-attachments/assets/ab079618-c691-4b53-8954-b59a17340b05" />


# 2 . CloudTrail Event History 
<img width="1565" height="802" alt="image" src="https://github.com/user-attachments/assets/a8fb6c7f-1161-40f3-948b-955fd9718a31" />


# 3 . CreateBucket Event Details 
<img width="1562" height="797" alt="image" src="https://github.com/user-attachments/assets/771a67a0-9c6e-43a6-ad7d-cf22cd7f7a6e" />

# 4 . Second CloudTrail Event Details 
<img width="1567" height="800" alt="image" src="https://github.com/user-attachments/assets/0f7ff5fe-741b-44f9-8c25-2a155d0d5ce6" />

# 5 . Final Audit / Observation Table 
<img width="1606" height="567" alt="image" src="https://github.com/user-attachments/assets/846a89eb-4507-4ad0-9b43-ce96020201c4" />


---

# RESULT

The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
