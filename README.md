EXPERIMENT 5: Auditing Cloud Activity Using AWS CloudTrail
Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

Requirements
AWS Account
Web Browser
Internet Connection
Amazon S3 Access
AWS CloudTrail
PART A — ACCESS AWS CLOUDTRAIL
Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
In the AWS search bar, type CloudTrail.
Select AWS CloudTrail.
Screenshot 1: AWS CloudTrail Dashboard
<img width="1855" height="895" alt="image" src="https://github.com/user-attachments/assets/ecb28b40-8314-44cb-abda-d62069ec5ded" />



Step 2: Open Event History
In the CloudTrail navigation menu, select Event history.
CloudTrail displays recent AWS activity.
Review the available events.
The Event History page may display the following information:

Event Time
Username
Event Name
Event Source
Resource Type
Resource Name
Screenshot 2: CloudTrail Event History

<img width="1802" height="856" alt="image" src="https://github.com/user-attachments/assets/2b9a78e6-598a-4517-94a6-27a185b0e8f8" />

PART B — ANALYZE A CLOUDTRAIL EVENT
Step 3: Select an Event
From the Event History list, select an S3-related event.
Click the event to open its details.
Examine the event information and event record (JSON).
For this experiment, a CreateBucket event can be used.
Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

Observation Table 1: CreateBucket Event

Parameter	Observation
Event Time	October 31, 2026, 10:19:31 (UTC+05:30)
User Name	root
Event Name	CreateBucket
Event Source	s3.amazonaws.com
AWS Region	ap-south-1
Read-only	false
Error Code	-
Activity	S3 bucket creation
Meaning of Important Fields
Field	Meaning
Event Time	Time at which the activity occurred
User Name	User or identity associated with the activity
Event Name	AWS operation that was performed
Event Source	AWS service that generated the event
AWS Region	Region where the activity occurred
Read-only	Indicates whether the event was only a read operation or involved a change
Error Code	Indicates whether an error occurred
Screenshot 3: CreateBucket Event Details
<img width="1808" height="860" alt="image" src="https://github.com/user-attachments/assets/ba0b523f-3d18-4431-bd7b-ad74b9bfebcf" />

PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT
Step 5: Select Another Event
Return to CloudTrail → Event history.
Select another event.
Open its details.
Record the important fields.
For example, an event such as AuthorizeSecurityGroupIngress may be present.

This event is associated with Amazon EC2.

Step 6: Analyze the Second Event
Observation Table 2: AuthorizeSecurityGroupIngress Event

Parameter	Observation
Event Time	October 31, 2026, 10:36:04 (UTC+05:30)
User Name	root
Event Name	AuthorizeSecurityGroupIngress
Event Source	ec2.amazonaws.com
AWS Region	ap-south-1
Read-only	false
Error Code	-
Activity	Security Group Ingress Authorization
Screenshot 4: Second CloudTrail Event Details

<img width="1788" height="866" alt="image" src="https://github.com/user-attachments/assets/4d113f61-9d3a-4a12-961d-1f357df3a6a1" />

PART D — COMPARE THE EVENTS
Step 7: Prepare the Audit Comparison
Compare the two CloudTrail events based on their audit information.

Parameter	Event 1	Event 2
Event Time	October 31, 2026, 10:19:31 (UTC+05:30)	October 31, 2026, 10:36:04 (UTC+05:30)
User Name	root	root
Event Name	CreateBucket	AuthorizeSecurityGroupIngress
Event Source	s3.amazonaws.com	ec2.amazonaws.com
AWS Region	ap-south-1	ap-south-1
Read-only	false	false
Error Code	-	-
Activity	S3 bucket creation attempt	Security Group Ingress Authorization
PART E — SECURITY AUDIT ANALYSIS
Step 8: Identify Who, What, When and Where
For each event, identify the following:

WHO?

Who or which identity performed or generated the activity?

WHAT?

What AWS operation was performed?

WHEN?

At what date and time did the activity occur?

WHERE?

In which AWS Region did the activity occur?

RESULT?

Was the operation successful or did it generate an error?

Step 9: Prepare the Final Audit Table
Event Time	User	Event Name	Service	Region	Read-only	Result	Activity
October 31, 2026, 10:19:31 (UTC+05:30)	root	CreateBucket	Amazon S3	ap-south-1	false	Success (no error code recorded)	S3 bucket creation attempt
October 31, 2026, 10:36:04 (UTC+05:30)	root	AuthorizeSecurityGroupIngress	Amazon EC2	ap-south-1	false	Success (no error code recorded)	Security Group Ingress Authorization
PART F — SCREENSHOTS TO SUBMIT
Students should capture and submit the following screenshots:

 AWS CloudTrail Dashboard
 CloudTrail Event History
 CreateBucket Event Details
 Second CloudTrail Event Details
 Final Audit/Observation Table
RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
