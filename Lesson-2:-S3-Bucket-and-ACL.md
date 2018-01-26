## Why do we use S3 and ACLs?

* S3 is a very flexible and granular way to store large datasets for a long time. The S3 data storage integrates into almost all other services in aws including EC2, EMR. S3 is relatively cheap and considerably cheaper than the EBS equivalent in Amazon.
* ACLs let us control which roles, groups and users, get access to a certain set of data on S3. It is so fine-grained that we can do some pretty complex things here.
* ACLs allow for a modern HBAC (host-based-access-control) approach to data governance. Granting access to a given machine or cluster to a person then would grant them access to data and services implicitly, and removing them from the machine permissions is the only necessary step to remove someone's access rights.

## Why do you need to know about it?

* To teach the complexities and intricacies of Terraform, now we move to a much more real-world example and demonstrate how much Terraform can contain and streamline our infrastructure allocation.

## Skip over if:

* You are already a Terraform expert or this is not a relevent part of Terraform for you.

# Lesson 2: Outside Terraform

We can use the aws console, with iam and s3 to create a bucket, policy, and derived roles specific to that bucket. The role that we create can then be applied temporarily or persistently to a user or a robot/instance then able to work with the data in that bucket.

Let's look at some other related tutorials which tell us how to go about something like this:
* [DataBricks Tutorial](https://docs.databricks.com/user-guide/cloud-configurations/aws/iam-roles.html) that guides you through a very similar use-case where a bucket is created for use by Databricks (spark) on aws.
* [Brandon Rich / LinkedIn tutorial](https://www.linkedin.com/learning/amazon-web-services-storage-and-data-management/s3-bucket-creation) were Brandon talks us through s3 bucket creation in the console
* [AWS tutorial](https://aws.amazon.com/blogs/security/how-to-restrict-amazon-s3-bucket-access-to-a-specific-iam-role/) on how to restrict amazon s3 bucket access to a specific iam role

By creating an S3 bucket, and a role specific to that bucket, we can ensure that a person or robot with that role can access, but nobody else, unless we also grant those permissions elsewhere. This can take several minutes and much testing on aws console, due to the intricacies of s3 buckets and ACLs. Doing this once seems OK, but doing this many times for different buckets would be incredibly frustrating. We need IaC!

# Lesson 2: Inside Terraform

Here is a Terraform file which will create a policy, bucket, and role, all linked together. The policy and role will only grant access to that one bucket.


```hcl
# provider
provider "aws" {
  region = "eu-west-1"
}
variable "bucket_name" {
  description: "name of the bucket to create"
}
# add role for using s3 
resource "aws_iam_role" "test_role" {
  name = "test_role"

  assume_role_policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": "s3:*",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Effect": "Allow",
      "Sid": ""
    }
  ]
}
EOF
}

# Add s3 bucket with a policy referencing the role we created above
resource "aws_s3_bucket" "my_bucket" {
  bucket = "${var.bucket_name}"
 
  policy = <<POLICY
{
  "Id": "Policy1516358421104",
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1516358420000",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Effect": "Allow",
      "Resource": ["arn:aws:s3:::${var.bucket_name}",
        "arn:aws:s3:::${var.bucket_name}/*"],
      "Principal": {
        "AWS": [
          "${aws_iam_role.my_role.arn}"
        ]
      }
    }
  ]
}
POLICY
}

}



```
## Exercise a (5 minutes):

Copy the code above into a .tf file, validate and if possible plan the infrastructure above with Terraform. If you are in a sandbox account, try creating/destroying this infrastructure.

## Exercise b (10 minutes):

Add another bucket (B) and another role (B). Make it so that role (B) gets access permission for both buckets. Get at least to the 'validate' stage with this file.

## What did we learn?

The nature and interplay of an s3 bucket and ACLs within aws. How to create and destroy these with Terraform.

# NEXT: Nothing yet!