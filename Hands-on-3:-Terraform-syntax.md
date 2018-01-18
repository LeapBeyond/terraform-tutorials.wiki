## Why do we use Terraform files?

* Terraform describes the desired state of resources in Terraform files, 
* Keeping them in version control unlocks the real power of IaC

## Why do you need to know about this?

* To understand how to create resources using terraform
* To understand code written by other people
* To unlock one level of understanding in order to be able to get a grasp on more complex terraform topics

## Skip over if:

* You have already got a good grasp of Terraform syntax
* You already have been writing your own Terraform files for some time

## Simplest terraform file example

A terraform file is an expression of desire. What do you want your infrastructure to look like?

Let's look at the most simple file we can imagine that has one resource at aws. This could be very well like what you might see someone do, but a lot simpler than most real world examples.

```hcl
# Express the desire for an instance of the latest Ubuntu 14.04 on an
# t2.micro node with an AWS Tag naming it "HelloWorld"
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "web" {
  ami           = "ami-332422"
  instance_type = "t2.micro"

  tags {
    Name = "HelloWorld"
  }
}
```

It defines a provider, where this will be or is, and then a resource with some properties that we want. If it was saved in a file, we could put it into version control, we could run terraform on it to try and make some infrastructure conforming with what we ask. We can also take a look at the pure syntax, by eliminating all the aws-specific things and instead read this piece-by-piece generically like this:

```hcl
# Express the desire for a resource of something
# on some arbitrary provider
provider "someprovidername" {
  property = "value"
}

resource "resource_type" "resource_name" {
  property = "value"

  property_map {
    property = "value"
  }
}
```

## Variables, references, modules

Like many other languages HCL lets you define [variables](https://www.terraform.io/docs/configuration/variables.html).
The variable values can be assigned by passing them to the CLI commands or by creating variable files. 

Extracting the AMI as a paramter is probably a good idea so lets do that:

```hcl
variable "myami" {
  type = "string"
  default = "ami-332422"
}
```

Variables have similar structure to resources: 

```hcl
variable "variable_name" {
  type = "variable_type"
  default = "variable_default_value" # optional
}
```
variable types are: 
 * string
 * map 
 * list
 * boolean

we can use interpolation in order to reference our variable in our code: 

```hcl
resource "aws_instance" "web" {
  ami           = "${var.ami}"
  instance_type = "t2.micro"

  tags {
    Name = "HelloWorld"
  }
}
```
In order to tell Terraform we are trying to interpolate instead of using the literal values we must enclose our variables in `${}`.

as Terraform definitions grow it's useful to separate them to different files. 
Similar to python, every `.tf` file can be imported as a module, you don't have to do anything to tell Terraform a specific file is a module. 

Assume we have the following directory structure:

```
├── my_tf
│   ├── main.tf
│   └── my_module
│       └── main.tf
```

and the contents of `my_module/main.tf` is the following:

```hcl
resource "aws_iam_role" "test_role" {
  name = "test_role"

  assume_role_policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": "sts:AssumeRole",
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

resource "aws_iam_instance_profile" "test_profile" {
  name  = "${aws_iam_role.role.name}"
  role =  "${aws_iam_role.role.name}"
}

output "test_profile" {
  value = "${aws_iam_instance_profile.test_profile.name}"
}
```

We create a role called "test_role" with an inline policy. we also created and attached an instance profile for this role so it may be assumed by EC2 instances. notice we use the same value for both properties when defining the instance profile. Although we can create a unique name for the profile this will interfere with AWS inner workings, namely instance profile name resolutions across AWS services.
Simply, EMR and other AWS services will not know what is the instance profile to attach to cluster instances if it's different from the role name. 

finally, we can import a module using the following syntax:

```hcl
module "my_module" {
  source = "./my_module"
}
```

and we can even override variables when importing modules: 

```hcl
module "some_module" {
  source = "./some_module"
  my_var = ["my_first_var_value", "my_second_var_value"]
}
```

## Terraform files from other perspectives

Notice above how we combine files, different variables, modules etc., possibly in a complex hierarchy, growing deeper over time. It's a bit confusing, because the module handling of Terraform is quite different to, say, how 'modules' work in C++ or python or Java for example. If you're used to something like that I find it useful to think of a Terraform file as:

* C++/Java perspective: Each file is like a **singleton** class, with all **final**, **immutable** and **private** members, except for a few things explicitly declared mutable (terraform 'variables'), and a few things explicitly declared public (terraform 'outputs')
* Python: well, nothing's really constant in python, but I think it's like having a module with singletons, all having hidden private members drawn direct from a fixed json/yaml file (no caching) on getattr, and some of them are then modified by inputs, like the python configuration module, but set is forbidden. 
* i.e. the resources declared in a file by name are not changed by anything else usually or used by anything else usually, except if steering is needed through variables and information is needed through outputs.

Remember:
- Variables are not determined (dereferenced) until just before making the infrastructure.
- Modules contain concrete declarations of infrastructure pieces that we want to think of as part of a larger infrastructure. There is no inheritance or polymorphism here. We only use it to organize the infrastructure definitions. 
- If you need to know something from a piece of infrastructure, for use elsewhere, like the public/private IPs, it needs to be explicitly outputted from the relevant module
- as always, KISS... otherwise nobody will be able to work out what's really going to happen.

## How to create multiple copies of a resource

Loops are not currently a supported feature of Terraform. Terraform is declarative "I want this in the end" rather than imperative "do things this way to get somewhere". Although it is possible to write wrappers which will create Terraform scripts, there are other ways to create multiples of things.

Many resource types have the "count" attribute, which usually tells Terraform how many of a certain thing are desired.

## Complex terraform file example

This next and more complex Terraform example includes everything that we have talked about above.
* it imports a different module to get some parameters
* it creates resources that exhibit a dependency
* it creates multiple resources dereferencing certain variables
* it reads an existing resource from AWS and uses it's properties 
* it allows other modules to later get access to the public IP of the machine created here
```hcl
variable "aws_access_key" {
}

variable "aws_secret_key" {
}

provider "aws" {
  region = "us-west-2"
  access_key = "${var.aws_access_key}"
  secret_key = "${var.aws_secret_key}"
}


variable "my_instance_type" {
  type = "string"
  default = "t2.micro"
}

data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-trusty-14.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical
}


module "my_module" {
  source = "./my_module"
}


resource "aws_instance" "web" {
  count         = 2
  ami           = "${data.aws_ami.ubuntu.id}"
  instance_type = "${var.my_instance_type}"
  instance_profile          =  "${my_module.test_role_instance_profile.name}"
  tags {
    Name = "HelloWorld"
  }
}

output "ip" {
  value = "${aws_instance.web.public_ip}"
}
```
Notice that bit at the top where we make variables for the secret key? Remember that we set up that in the environment config in the [earlier part of the tutorial](https://github.com/LeapBeyond/terraform-tutorials/wiki/Hands-on-1:-Installing-local-environment#configuration-and-test-run), this is where you needed to remember that ... 

## Write your own file and validate

Now try writing your own file locally where you have a terraform installation, in-keeping with the Terraform syntax. Try and make something that uses some of the above examples including : one resource and one variable.

To check if your file can be understood by Terraform without checking against any of the prerequisites, planning anything or changing anything, then we can run terraform validate:

 * `terraform validate path/to/myscript.tf`

Once you have a .tf file which passes these checks, fantastic. You are ready for the next section.


**Validating using terraform on docker**


In order for the docker container to be able to read the files you are working on in your current directory we have to tell docker to mount a current directory as a volume, and in order to use the keys you configured we need to mount that too. 
```
docker run -it --rm -v $(pwd):/app/ -w /app/ hashicorp/terraform:light validate /app
``` 
where `/app` is the working directory *inside* the docker container.

## Complete syntax guide and possible resource types

- More reading up on the syntax: https://www.terraform.io/docs/configuration/resources.html
- Everything possible in aws: https://www.terraform.io/docs/providers/aws/index.html
- Terraform syntax interpolation: https://www.terraform.io/docs/configuration/interpolation.html
- more on looping and some similar tutorials: https://blog.gruntwork.io/terraform-tips-tricks-loops-if-statements-and-gotchas-f739bbae55f9 

## If I wanted to build something via docker?

Well, then you would need firstly to remember that we set up that in the environment config in the [earlier part of the tutorial](https://github.com/LeapBeyond/terraform-tutorials/wiki/Hands-on-1:-Installing-local-environment#configuration-and-test-run), this is where you needed to remember that ... 

Then you could make terraform actually do things with:

```sh
# Initialize terraform in the project directory
> docker run -it --rm -v $(pwd):/app/ -w /app/ hashicorp/terraform:light init
# validate your files in the app subdirectory
> docker run -it --rm -v $(pwd):/app/ -w /app/ hashicorp/terraform:light validate /app
# plan the changes needed, requiring your secret key ...
> docker run -it --rm -v $(pwd):/app/ -w /app/ -v $HOME/.aws:/app/.aws hashicorp/terraform:light plan /app --tfvars=/app/.aws/aws_creds.tfvars
# Then apply!
> docker run -it --rm -v $(pwd):/app/ -w /app/ -v $HOME/.aws:/app/.aws hashicorp/terraform:light apply /app --tfvars=/app/.aws/aws_creds.tfvars
```
So, maybe better to script this, or put it in jenkins.. DevOps FTW!

# NEXT: **Lesson 1:** [sg, instance, role](https://github.com/LeapBeyond/terraform-tutorials/wiki/Lesson-1:-Security-Group,-Instance-and-Role)