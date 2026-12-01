
# Risk-assessment
**NAME : HARSHINI J**

**REG.NO : 212225040120**

**DATE : 1/12/2026**


**EXPERIMENT 5**

**ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE**

**Objective**

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and 
risk level.



**1. Software / Cloud Services Required**

•	AWS Account 

•	Microsoft Azure Account 

•	Web Browser 

•	Internet Connection

Cloud Services Used

Cloud Platform	Storage Service

AWS	Amazon S3

Microsoft Azure	Azure Blob Storage

PART A — AWS S3 STORAGE ASSESSMENT

Step 1: Login to AWS

1.	Open the AWS Management Console. 

2.	Sign in using your AWS account. 

3.	Search for S3. 

4.	Select Amazon S3. 



Step 2: Select the S3 Bucket

1.	Click Buckets. 

2.	Select the S3 bucket created in the previous experiment. 

3.	Record: 

o	Bucket name 

o	AWS Region 

o	Number/type of objects 
<img width="808" height="353" alt="image" src="https://github.com/user-attachments/assets/0839f02e-fec3-4c6e-bb76-a820b6e0724b" />







Step 3: Check Block Public Access

1.	Open the S3 bucket. 

2.	Select Permissions. 

3.	Locate Block public access (bucket settings). 

4.	Check Block all public access. 

Record:

•	ON → Secure configuration 

•	OFF → Potential public-access risk 
<img width="808" height="405" alt="image" src="https://github.com/user-attachments/assets/93c6efbf-6753-4683-be50-b0754f1f7f33" />




Step 4: Check Bucket Versioning

1.	Select the Properties tab. 

2.	Locate Bucket Versioning. 

3.	Record whether it is: 

o	Enabled 

o	Disabled 

Security purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="802" height="407" alt="image" src="https://github.com/user-attachments/assets/2df25534-5f3c-45cb-803f-d881cc9e6529" />



Step 5: Check Default Encryption

1.	Stay in the Properties tab. 

2.	Locate Default encryption. 

3.	Record the encryption type. 

Possible configurations include:

•	SSE-S3 

•	SSE-KMS 

•	DSSE-KMS 

Security purpose

Encryption protects stored data from unauthorized disclosure.

<img width="797" height="351" alt="image" src="https://github.com/user-attachments/assets/9645a0f8-2dc3-46f4-8da5-5053e669fbc9" />





Step 6: Check Bucket Policy

1.	Select Permissions. 

2.	Locate Bucket policy. 

3.	Check whether a bucket policy exists. 

Record:

•	Policy exists 

•	No policy 

Note

A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.
<img width="793" height="402" alt="image" src="https://github.com/user-attachments/assets/3a2178b5-0202-4be0-b337-353123ad46a9" />




Step 7: Check Object Ownership and ACL

1.	In Permissions, locate Object Ownership. 
2.	Record the current configuration. 

A common secure configuration is:

Bucket owner enforced

This means:

•	ACLs are disabled. 

•	Objects are owned by the bucket owner. 

•	Access is controlled using policies. 

<img width="796" height="412" alt="image" src="https://github.com/user-attachments/assets/ca220c96-676d-4deb-839b-3bebaeed2736" />




Step 8: Check Server Access Logging

1.	Go to Properties. 

2.	Locate Server access logging. 

3.	Record whether it is: 

o	Enabled 

o	Disabled 

Security purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

<img width="797" height="405" alt="image" src="https://github.com/user-attachments/assets/05a59bfb-9797-4b8c-a697-c7d748d2eb6d" />







**RESULT**

The storage assets in AWS S3 were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.













