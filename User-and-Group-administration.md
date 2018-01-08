One of the corner stones in Amazon AWS is Identity and Access Management (IAM)

## In this lesson you will learn:
1. How to create 2 new groups and attach predefined group policies
2. How to create a new user able to logon the AWS Console 
1. How to create a new command line only user (Programmatic access)



[[https://github.com/LeapBeyond/terraform-tutorials/blob/tutorial/wiki/images/IAM_Diagram.png|alt=IAM_Diagram]]


## Create 2 new groups and attach group policies
1) Logon AWS Console and locate the IAM service. It's found under "Security, Identity & Compliance" services. 
2) In top left corner you find the navigation pane choose "Groups", then choose "Create New Group"
3) Type in the name of your group, I call mine _admin_ then click on the "Next Step" button found in the lower left corner.
4) Attach a group policy to your new group. To make it easier Amazon has made a comprehensive list of predefined policies, in this tutorial we will be creating an admin group for our admin accounts. Find and select the "AdministratorAccess" policy. Tick the box next to the policy and click the "Next Step" button. 
5) On the review page check the name and policy is as shown below and click "Create Group" if it matches. 

---- INSERT PICTURE ---- 

### Create a 2nd group for the Developers ###
Now try create a 2nd group on your own, name it _developers_ and attach the following 2 predefined policies to the group: "AmazonS3FullAccess" and "IAMUserChangePassword". Check your group on the review page against the picture below, and if it matches click "Create Group"

---- INSERT PICTURE ----




