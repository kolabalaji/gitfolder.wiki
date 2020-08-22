Terraform on AWS:

Pre-requisties: 
  1. Create an AWS account for which may require debit/credit card details.Few services are free tier for 12months.
    https://aws.amazon.com 
    Documentation: https://docs.aws.amazon.com/index.html?nc2=h_ql_doc_do#user_guides
  2. Required AWS_ACCESS_KEY_ID,AWS_SECRET_ACCESS_KEY,AWS_DEFAULT_REGION  to work with terraform.

  3. Install Terraform.(https://learn.hashicorp.com/tutorials/terraform/install-cli)

  4. Write Terraform code to create EC2 instance.
  
  5. Hands on.
  

Infrastructure as a code

What is Terraform?

* Command Line Tool
* Declarative Infrastructure as code
* Online Service
{} configuration

Installation

On Oracle Linux 7 version:

$ terraform -v
-bash: terraform: command not found

Installation of terraform on oracle Linux 7

$ sudo yum install terraform
Failed to set locale, defaulting to C
Loaded plugins: langpacks, versionlock
Resolving Dependencies
--> Running transaction check
---> Package terraform.x86_64 0:0.13.0-1.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=======================================================================================================================================
 Package                        Arch                        Version                           Repository                          Size
=======================================================================================================================================
Installing:
 terraform                      x86_64                      0.13.0-1.el7                      ol7_developer                       16 M

Transaction Summary
=======================================================================================================================================
Install  1 Package

Total download size: 16 M
Installed size: 68 M
Is this ok [y/d/N]: y
Downloading packages:
terraform-0.13.0-1.el7.x86_64.rpm                                                                               |  16 MB  00:00:39     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : terraform-0.13.0-1.el7.x86_64                                                                                       1/1 
  Verifying  : terraform-0.13.0-1.el7.x86_64                                                                                       1/1 

Installed:
  terraform.x86_64 0:0.13.0-1.el7                                                                                                    
Complete!
Download from terraform.io site and move the terraform file to /user/local/bin

Testing: terraform --version
terraform --version
Terraform v0.13.0


docker pull hashicorp/terraform
example:

Installation on Docker:

docker pull hashicorp/terraform
Using default tag: latest
latest: Pulling from hashicorp/terraform
df20fa9351a1: Pull complete 
488a02600879: Pull complete 
7813c92e63e1: Pull complete 
Digest: sha256:a017ce0e0c8ba1c80dc2db519aa3aa969bf0e64d98c5a8b262267509a5d21a12
Status: Downloaded newer image for hashicorp/terraform:latest
docker.io/hashicorp/terraform:latest

running:

docker run hashicorp/terraform:0.12.13 --version
Terraform v0.12.13

Regular/mostly used terraform commands:

terraform init [It downloads providers details]
terraform plan 
terraform apply
terraform destroy
terraform fmt  [format the code before checkin git] good practise
terraform graph 
terrafrom validate [its like lint, to see typo's]

Learn the basics: Hello Terraform

Languague: HCL(hasicorp lanuguage)
extension: .tf or .json


Learning HCL
: 
Project layout

main.tf
output.tf
variables.tf


Bascis:

terraform{}
resource{}
provider{}

Favourite example:

main.tf 
#Terraform
# Optional configuration for the Terraform Engine
# Best Practise to include terraform version 
terraform{
    required_version = ">=0.13.0"
}
output "greeting"{
    value = " Hello Terraform"
}

# Optional but its a good Practise
provider "random"{}

output:

terraform apply
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
Outputs:
greeting =  Hello Terraform

Learn output:

data "aws_caller_identitiy" "current"{}

data "aws_availability_zones" "available"{
    state = "available"
}

output "bucket_info"
{
    value="aws_s3_bucket.bucket1
}

output "aws_caller_info" {
    value =  data.aws.caller_identity.current
}


example2: To create a resource bucket and find the available zones

#Terraform
# Optional configuration for the Terraform Engine
# Best Practise to include terraform version 

terraform{
    required_version = ">=0.13.0"
}
#Resource
resource "aws_s3_bucket" "bucket2"{
    
}

# Data sources
# Objects NOT managed by Terraform.

#data "aws_caller_identitiy" "current"{}

data "aws_availability_zones" "available"{
    state = "available"
}


output "greeting"{
    value = " Hello Terraform"
}

# Optional but its a good Practise
provider "aws"{

}
output "bucket_info" {
    value= aws_s3_bucket.bucket2
}

#output "aws_caller_info" {
#    value =  data.aws_caller_identity.current
#}

output "aws_availability_zones" {
    value = data.aws_availability_zones.available
}






