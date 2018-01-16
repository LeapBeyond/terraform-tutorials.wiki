# Welcome to the terraform-tutorials wiki!

![Terraform](https://s3.amazonaws.com/hashicorp-marketing-web-assets/brand/Terraform_VerticalLogo_FullColor.B1rgyCrag.svg)

![XKCD: Randall Munroe](https://imgs.xkcd.com/comics/manuals.png)

## Who is it for?

If you know a little about computers, linux command line operation, programming, and cloud computing, then that's a good place to start. If you're intending to work with Terraform to automate cluster deployments, then this is intended for you, or if you need to understand or review someone else's code which uses Terraform this should give you a reasonable intro.

i.e. if you know nothing about distributed computing, do not and do not intend to program, do not use open source, are not able to use the command line at all, are not hands-on, or are not interested in the subject, these are all good reasons not to read any further.

## What will you learn?

* Some general topics around modern cloud computing which is very relevant to how we work with Terraform
* The basics of the aws console
* The basics of the aws services we wil use in this tutorial
* The basics of the Terraform syntax
* How to run Terraform in the simplest way

## What will you need?

* An internet connection where you can get out over most ports including port 22
* Access to an aws account, this tutorial does not come with it's own cloud environment (permission from whoever owns the account to do this, and also certain admin rights, or access to a friendly neighborhood admin)
* A machine to work on (e.g. a laptop) where you have admin rights and/or a docker installation

# Tutorial steps:

1. **The introduction**
  * Getting to know AWS
  * Getting to know IaC
  * Getting the basics of Terraform
2. **Getting hands-on**
  * Installing a local play environment
  * Setting up an aws account for this tutorial
  * Understanding the Terraform syntax and interpreter
3. **Lesson 1:** a security group, an instance and a role
  * Outside Terraform
  * Inside Terraform
4. **Lesson 2:** an S3 bucket and an ACL
  * Outside Terraform
  * Inside Terraform
