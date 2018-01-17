## Why do we use Terraform?

* We need something for implementation of IaC and Terraform is as good a choice as we could find
* Easy to use
* Easy to read the syntax
* Backed by trusted source (Hashicorp)
* Open source
* Interfaces 60 possible cloud providers
* State files can be distributed amongst a team, or centralized, to enable a common workflow on a shared infrastructure
* Helper CLI functions are extremely useful
* Can test and validate before provisioning
* Fast: determines it's own dependency graphs to deploy resources maximally in parallel

## Why do you need to know about it?

This tutorial is teaching you how to get started with IaC, if you want to do this yourself then you need to know some stuff before randomly hacking around in other people's infrastructure.

## Skip over if:

You are already familiar with IaC and Terraform syntax in principle and all you need is some other kind of example or hands-on with it to get further.

![Terraform](https://www.datocms-assets.com/2885/1506457071-blog-terraform-list.svg)

## What is Terraform:

Nobody can explain Terraform to you better than Hashicorp themselves in this simple introduction they give:
https://www.terraform.io/intro/index.html

* a small piece of software that reads 'desired state' files and can eventually create the infrastructure in the state requested by those files
* a tool for working in an IaC paradigm
* an open-source software application for provisioning cloud infrastructure

Terraform is not a configuration management tool.

## How do we work with terraform?

* An automated system reads .tf files and uses Terraform to validate them and deploy the infrastructure as requested
* A developer works on these .tf files through git to iterate on the infrastructure before final deployment into the correct environment
* Tests can be run automated and on the command line
* We keep the output state files together in a centralized place meaning a team can interact coherently with the same cluster

## Video introduction

[![iam](https://img.youtube.com/vi/e2oIA2KGpTw/0.jpg)](https://www.youtube.com/watch?v=e2oIA2KGpTw)

## Related posts and online course introductions

* Udemy course: https://www.udemy.com/learn-devops-infrastructure-automation-with-terraform/

# NEXT: [Installing local environment](https://github.com/LeapBeyond/terraform-tutorials/wiki/Hands-on-1:-Installing-local-environment)