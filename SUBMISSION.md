# Submission

Fork URL: https://github.com/Atishbansod2610/devops-lab-terraform-vpc-module

## Files to commit

- [ ] `terraform/` with your root module and `modules/network/`

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the plan for adding the `qa` environment. How many resources, which addresses? Then paste the plan for removing it again. Why is `for_each` over a map safer than `count` for this?

**Your answer:**

The added the qa = "10.30.0.0/16" in the environment. Then the result was:- Plan: 9 to add, 0 to change, 0 to destroy.
The 9 resource addresses created for QA were:
module.network["qa"].aws_internet_gateway.this
module.network["qa"].aws_route_table.public
module.network["qa"].aws_route_table_association.public["us-east-1a"]
module.network["qa"].aws_route_table_association.public["us-east-1b"]
module.network["qa"].aws_subnet.private["us-east-1a"]
module.network["qa"].aws_subnet.private["us-east-1b"]
module.network["qa"].aws_subnet.public["us-east-1a"]
module.network["qa"].aws_subnet.public["us-east-1b"]
module.network["qa"].aws_vpc.this
After removing the qa line from the map, Terraform showed:
Plan: 0 to add, 0 to change, 9 to destroy.
after removing the the qa line from the map, then the result showed was Terraform Plan: 0 to add, 0 to change, 9 to destroy.
for_each over a map identifies each environment by its key, such as dev, staging, or qa.

### Q2. You first wrote `count` for the subnets and then removed the first availability zone. What did the plan want to do to the other subnets, and why? How does `for_each` avoid it?

**Your answer:**

The original availability-zone list was: zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
After removing the first zone, it became: zones = ["us-east-1b", "us-east-1c"]
With count, Terraform wanted to update two existing resources and destroy one:
terraform_data.by_count[2] will be destroyed (because index [2] is out of range for count)
The resources at indexes [0] and [1] also needed updating because their list positions now referred to different availability zones. With for_each, Terraform only wanted to destroy the resource associated with the removed key:
terraform_data.by_key["us-east-1a"] will be destroyed (because key ["us-east-1a"] is not in for_each map). The resources for us-east-1b and us-east-1c kept their identities.
The plan summary was: Plan: 0 to add, 2 to change, 2 to destroy.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

atish@Administrator:~/devops-lab-terraform-vpc-module$ ./verify.sh
== The module ==
PASS  terraform/modules/network has main.tf, variables.tf and outputs.tf
PASS  variable name has a type and a description
PASS  variable cidr has a type and a description
PASS  variable az_count has a type and a description
PASS  variable enable_nat has a type and a description
PASS  validation blocks on name, cidr and az_count (at least 3)
PASS  enable_nat defaults to false
PASS  subnets use for_each (not count) and cidrsubnet()
PASS  the NAT gateway is conditional (count = var.enable_nat ...)
PASS  outputs: vpc_id, public_subnet_ids and private_subnet_ids
== The root configuration ==
PASS  the module is called once, with for_each over var.environments
PASS  terraform fmt -check is clean
PASS  terraform validate passes
PASS  a CIDR outside /16-/20 is rejected by your validation (try /8)
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The networks in AWS ==
Your handle (from your IAM user name): atish
PASS  exactly two VPCs, for dev and staging (qa was added and removed again)
PASS  dev is 10.10.0.0/16 and staging is 10.20.0.0/16
PASS  dev: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  dev: the public subnets route to the internet gateway, the private ones do not
PASS  staging: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  staging: the public subnets route to the internet gateway, the private ones do not
PASS  no NAT Gateway exists (enable_nat is off)
== Terraform state ==
PASS  the state tracks both environments, and only those
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (25/25)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
atish@Administrator:~/devops-lab-terraform-vpc-module$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1
Your handle: atish
PASS  no VPC tagged lab=terraform-vpc-module and student=atish
PASS  no NAT Gateway tagged lab=terraform-vpc-module and student=atish (they bill every hour)
PASS  no Elastic IP tagged lab=terraform-vpc-module and student=atish
PASS  no internet gateway tagged lab=terraform-vpc-module and student=atish
PASS  no subnet tagged lab=terraform-vpc-module and student=atish
PASS  no state file left in terraform/

TEARDOWN VERIFIED (6/6) in account 686699774218

