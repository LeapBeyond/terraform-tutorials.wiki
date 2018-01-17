## Why do we use aws accounts?

An aws account is the basis for using aws at all to provision your own stuff or to use most of their paid services.

## Why do you need to know about it?

To follow this tutorial you need access to an aws account with a user ID and a "secret key".

## Skip over if:

You are already able to deploy instances into an aws account somewhere and that account has at least one security group, one VPC, and your administrator has granted you the ability to interface with the AWS api, and you therefore know your unique user ID and your secret key.

# What are we going to do:

- Set up an aws account
- create some basic users
- get a user ID and "secret key" for interacting with aws through its APIs

## Creating a bare aws account to start with

See the video tutorial from Amazon themselves to understand and walk you through what to do. There is a basis level of account which is in the "free tier" implying that you can try out aws for free including deploying some instances. 

[![account](https://img.youtube.com/vi/WviHsoz8yHk/0.jpg)](https://www.youtube.com/watch?v=WviHsoz8yHk)

# What is a ...

## What is a user?

- A human or robot with ability to do things on aws, represented by a unique user ID and some sort of authentication

## What is an instance?

- A virtual machine running on aws

## What is a group policy?

- a set of permissions which are added to a user based upon the groups they are in

## What is a policy:

- a list of permissions

## What is a Role?

- allows a policy (set of permissions) to be added dynamically to a user or an instance or a service, 
- i.e. a robot or a human, who already have some permissions, can maybe also assume a role, which will temporarily grant them other permissions
- concretely: a role can be attached to instances or services to grant these robots permissions to specific atomic small things that they need 'today' or what they need 'right now' for a given task 
- usually people use roles to fine-tune-control atomic access between certain services they are running or do a kind of HBAC (host-based-access-control)
- You can only have one role at a time

## Why is it so complicated?

- Because there are so many different aws services and so many different commands someone or something can call
- Because permissions need to be added differently for humans versus robots
- Because aws wants to support matrix-based authentication as well as host-based-access-control for both humans and robots

A permission, can live assigned to a user via a policy, assigned to a group via a policy, inherited by virtue of being on an instance that already has a role, inherited through using a service which has that role, or assumed by a user through assuming a role (if they are allowed to do that by an "AssumeRole" and "PassRole" permission...).

![The Flow of Permissions](https://github.com/LeapBeyond/terraform-tutorials/raw/tutorial/wiki/images/AWS_Permissions.png)

Yeah, it's pretty messy!

## What is the difference between console and CLI/API access? 

- The web console is an online interface accessed through your browser to talk to aws and see things in a human-readable way.
- The CLI/API access allows scripts, such as terraform, to talk directly to the underlying APIs and do a lot more complex stuff, a lot faster usually, so is potentially a bit more dangerous if compromised.

# Creating a user, able to deploy to aws programmatically through their APIs

## Create 1 new group and attach group policies

In this tutorial we will create a user able to deploy things, create roles for instances, but not able to manage other users. If you're interested in doing that aswell, then you can see our more detailed tutorial on that here:
* https://github.com/LeapBeyond/terraform-tutorials/wiki/User-and-Group-administration

If you already have root administrator access, and if you're using a simple sandbox account, then you can create a user with admin rights if you want. Otherwise here is a list of things to add or request from your administrator.

1) Logon AWS Console and locate the IAM service. It's found under "Security, Identity & Compliance" services. 
2) In top left corner you find the navigation pane choose "Groups", then choose "Create New Group"
3) Type in the name of your group, I call mine _developers_ then click on the "Next Step" button found in the lower left corner.
4) Attach a group policy to your new group. To make it easier Amazon has made a comprehensive list of predefined policies, in this tutorial we will be creating an admin group for our admin accounts. Find and select the following policies: 
* "AmazonS3FullAccess"
* "AmazonEC2FullAccess"
* "IAMUserChangePassword" policy
5) Now, our new group will also need to be able to create Roles, that is quite different, either we need a user with the "AdministratorAccess" policy, or we need to create a custom grouping of some of the policies. We can do that with Terraform itself acutally, but let's do it with the console first. Create a new group policy, with some abilities to connect parts of your infrastructure together with roles : 
*               "iam:CreateRole"
*               "iam:PutRolePolicy"
*               "iam:CreateInstanceProfile"
*               "iam:CreateInstanceProfile"
*               "iam:AddRoleToInstanceProfile",
*               "iam:ListRoles",
*               "iam:ListRolePolicies",
*               "iam:ListEntitiesForPolicy",
*               "iam:GetPolicy",
*               "iam:GetRole",
*               "iam:GetInstanceProfile",
*               "iam:GetPolicyVersion",
*               "iam:AttachRolePolicy",
*               "iam:CreatePolicy",
*               "iam:PassRole",
*               "iam:DetachRolePolicy",
*               "iam:ListPolicyVersions",
*               "iam:UpdateAssumeRolePolicy",
*               "iam:DeleteRole",
*               "iam:DeletePolicyVersion",
*               "iam:CreatePolicyVersion",
*               "iam:ListInstanceProfilesForRole",
*               "iam:ListAttachedRolePolicies",
*               "iam:RemoveRoleFromInstanceProfile" 


## Create a user, with access to the console and command line and add to the developer group ## 

1) Logon AWS Console and locate the IAM service. It's found under "Security, Identity & Compliance" services. 
2) In top left corner you find the navigation pane choose "Users", then choose "Create New User"
3) Type in the name of your user, I call my first user _superdev_. Access type should be "AWS Management Console access" to enable logon the AWS console with a password, and "Programmatic access" to grant permissions on the command line. Leave the "Console password" as "Autogenerated password" and keep the box for "Require password reset" ticked. Last click the "Next: Permissions" button found in the lower right corner.
4) There are 3 options for setting the permissions for the user. In this tutorial we will add our user to one of the groups we created earlier. Tick the box in front of the group "developers" to select it. Last click the "Next:  Review" button in the lower right corner. 
5) On the review page check the username name and permissions and click "Create user" if happy. 
6. Make sure you take note of the username, access key id and most importantly copy your secret key to a secure location this is the first and last time you will be able to see this code. If you loose it you need to create a new access key. 

# NEXT: [Terraform syntax](https://github.com/LeapBeyond/terraform-tutorials/wiki/Hands-on-3:-Terraform-syntax)