## Why do we use AWS?

AWS is one of many cloud providers, for this tutorial it helps to understand a bit more of what TErraform will be helping us with, and for that AWS is the most appropriate learning space at the moment.

In general AWS gives you more handles on the guts of a thing and a closer feel to interacting with physical machines, even if they are virtualized and on the cloud.

## Why do you need to know about it?

If you're going to be working with us, and or with terraform, you cannot possibly understand what you are doing unless you know the basics of cloud computing and something like amazon. Furthermore it is very dangerous for your to attempt anything with Terraform without understanding what the heck it is you are doing, it's a very powerful tool, and you need to wield it carefully, wisely, and with your eyes open. Especially for good security!

## Skip over this if:

* you are already a power-user of the aws console, creating, and destroying your own infrastructure 'by hand' with a single click

## Cloud in general
![There is no cloud](https://i.pinimg.com/originals/10/61/89/10618969eab0a787801524d3f0803a3a.png)

In the 90s, some large companies realized they could resell excess computing power to other people and basically become huge hosting providers as well as doing their core business. Microsoft, google, and amazon are now all in that mix, and are the top tier cloud providers today.

## Service categories
![Clouds](https://www.cambridgesemantics.com/wp-content/uploads/2017/11/clouds-2937158_640.jpg)

* IaaS: Infrastructure as a service, where blank machines or machines installed to the OS level are provided, network elements and other such building blocks of distributed computing fall into this category
* PaaS: Platform as a service, where some distributed system of machines provides a common component or basis for other computing systems or elements, e.g. a generalized storage solution, or a managed hadoop environment
* SaaS: Software as a service, where an application is completely provided to you from someone else, for example web hosting with WordPress, GMail, office 365, wikipedia

## AWS
![AWS](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1d/AmazonWebservices_Logo.svg/2000px-AmazonWebservices_Logo.svg.png)

Aws is only one possible cloud provider, but it exposes much more of the guts of infrastructure compared to the rest. AWS offers over 30 services of which we will basically only be using 10 at any one time. They bring out new things all the time in one of the three general categories mentioned above.

You may be interacting with AWS in multiple possible ways:
* Perhaps someone has set up something for you on aws and you just use the output. Perhaps your company already does this and you don't even know!
* Perhaps you are talking to or using a specific service (PaaS or SaaS) from Amazon, without needing to configure or manage it yourself
* Perhaps you are setting up machines and networks and applications yourself on aws, this is what we are talking about and how we mostly use AWS in our organization.

For more see:
* https://aws.amazon.com/what-is-cloud-computing/
* https://aws.amazon.com/types-of-cloud-computing/
* https://aws.amazon.com/what-is-aws/
* https://aws.amazon.com/about-aws/

## Products on AWS

For a full intro, see: https://aws.amazon.com/products/. We will mostly be accessing aws through the web 'console' which presents services and products as shown below.

![Service_Categories](https://github.com/LeapBeyond/terraform-tutorials/raw/tutorial/wiki/images/Aws_Service_Explorer.png)

We will mostly be using three of the services highlighted above:

| Service | Link | Description | Pricing | 
|---|---|---|---|
| EC2 | [aws/ec2](https://aws.amazon.com/ec2/) | IaaS, create and instantiate specific instances of machines, place them into networks and control their internet access and network firewall | Priced by CPU/RAM/Disk and time used. [prices](https://aws.amazon.com/ec2/pricing/) |
| S3 | [aws/s3](https://aws.amazon.com/s3/) | PaaS, Distributed storage managed and backed up by AWS, files placed here can in principal be given a URL for world-wide access or a set of ACLs for access by only specific people | Priced by total stored and bandwidth used. [prices](https://aws.amazon.com/s3/pricing/) |
| IAM | [aws/iam](https://aws.amazon.com/iam/) | Admin, create users, groups, policies and roles for people or automated systems interfacing with what you are doing on AWS | Free, part of the standard AWS offering. |

## What does EC2 look like?

Watch this video to get an idea about EC2:
[![ec2](https://img.youtube.com/vi/OLfmqcYnhUM/0.jpg)](https://www.youtube.com/watch?v=OLfmqcYnhUM)

## What does s3 look like?

Watch this video to get an idea about S3:
[![s3](https://img.youtube.com/vi/U7e97oK_Elg/0.jpg)](https://www.youtube.com/watch?v=U7e97oK_Elg)

## What does IAM look like?

Watch this video to get an idea about IAM:
[![iam](https://img.youtube.com/vi/ySl1gdH_7bY/0.jpg)](https://www.youtube.com/watch?v=ySl1gdH_7bY)

And now watch this to get a good idea on how to use it effectively:
[![iam](https://img.youtube.com/vi/OK7ARLytq-Q/0.jpg)](https://www.youtube.com/watch?v=OK7ARLytq-Q)


# NEXT: [Getting to know IaC](https://github.com/LeapBeyond/terraform-tutorials/wiki/Intro-2:-Getting-to-know-IaC)