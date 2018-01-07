One of the corner stones in Amazon AWS is Identity and Access Management (IAM)

## In this lesson you will learn:
1. How to create 2 new groups and attach predefined group policies
2. How to create a new user able to logon the AWS Console 
1. How to create a new command line only user (Programmatic access)

## 1) Create 2 new groups and attach group policies
Logon AWS Console and locate the IAM service. It's found under "Security, Identity & Compliance" services. In top left corner you find "Groups" click on the link, then click "Create New Group"
On the first page you need to name your group, I call it _admin_ then click on the "Next Step" button found in the lower left corner.
On the second page you need to attach a group policy. Amazon has made a lot of predefined policies and to get started creating an admin group for our admin accounts we will use the "AdministratorAccess" policy. Tick the box next to the policy and click the "Next Step" button. 
On the review page check the name and policy is as shown below and click "Create Group" if it matches. 

---- INSERT PICTURE ---- 

Now try create a 2nd group on your own, name it _developers_ and attach the following 2 policies to the group "AmazonS3FullAccess" and "IAMUserChangePassword". Check your group on the review page against the picture below, and if it matches click "Create Group"

---- INSERT PICTURE ----




