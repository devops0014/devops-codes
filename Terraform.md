
Terraform –  Practice Notes


Table of contents
Lab setup
What is IaC and Terraform
Terraform file basics
Core commands: init, plan, apply, destroy
Meta-arguments: count, for_each, depends_on, lifecycle
Target and replace (taint)
Import existing resources
State file
Backends and state locking
Providers and the terraform block
Locals and comments
Variables, tfvars and outputs
Workspaces
Dynamic blocks
Modules
Functions and terraform console
Terraform graph
Debugging
Keeping secrets safe
Provisioners and user_data
TLS provider and uploading files to S3
HCP Terraform (Terraform Cloud)
HashiCorp Vault with Terraform
OpenTofu
Terraformer
Terrascan and security scanning
Azure with Terraform
GCP with Terraform
Certification exam guide
Interview cheat sheet
Corrections made to the original notes
1. Lab setup
What it is: One EC2 server where we install Terraform and practise.

Practice:

Step 1 – Create an EC2 instance (Amazon Linux, t2.micro or t3.micro).

Step 2 – Install Terraform For Linux

UBUNTU:
bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform


AMAZON LINUX:
bash
sudo yum install -y yum-utils shadow-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo yum -y install terraform
terraform -version

Step 2 – Install Terraform For Windows
https://releases.hashicorp.com/terraform/1.17.2/terraform_1.17.2_windows_amd64.zip
Note: Version changes for every few weeks

Step 3 – Give Terraform permission to use AWS (IAM role)

Terraform is a separate tool. AWS will not let it create anything until it has permission.

IAM → user → Create user and generate keys


Watch out:

A role is safer than aws configure, because no access keys are saved on the server.
If you use aws configure instead, the keys are saved in ~/.aws/credentials. With a role, that folder may not exist, and that's fine.
Full-access policies are fine for practice. In real projects, give only the permissions needed (least privilege).
2. What is IaC and Terraform
2.1 Infrastructure
What it is: The resources needed to run an application in the cloud, for example EC2, S3, VPC, Load Balancer and Auto Scaling Group.

Manual way (clicking in the console) problems:

Takes a lot of time
Repeated manual work
Easy to make mistakes
Hard to create the same setup again (Dev = Test = Prod)
Solution: Write the infrastructure as code and let a tool create it. This is IaC: Infrastructure as Code.

Code  --->  terraform apply  --->  Real infrastructure
2.2 Terraform facts
Point	Detail
What	An IaC tool that creates, changes and deletes infrastructure using code
Language	HCL (HashiCorp Configuration Language), files end with .tf
Written in	Go
Released	2014
Created by	Mitchell Hashimoto (co-founder of HashiCorp)
Owned by	HashiCorp, which is now an IBM company
License	Free to use, but not open source since August 2023 (Business Source License)
Platform	Runs on Linux, Windows and macOS
Cloud agnostic	Works with AWS, Azure, GCP, Kubernetes, GitHub, on-premises (VMware) and many more
2.3 Advantages
Reusable: write once, use for Dev, Test and Prod
Saves time: create 50 servers in minutes
Automation: runs from CI/CD pipelines
Fewer mistakes: same code gives the same result every time
Preview before change: terraform plan shows what will happen before anything is created. This is a "dry run".
Version control: code lives in Git, so every change is reviewed and tracked
Note: DRY means "Don't Repeat Yourself", a coding principle (use modules and variables instead of copy-paste). A dry run is a preview (terraform plan). They are two different things.

2.4 Alternatives
Tool	Works with
CloudFormation (CFT)	AWS only
ARM templates / Bicep	Azure only
Google Cloud Deployment Manager (now Infrastructure Manager)	GCP only
Terraform	All clouds
OpenTofu	All clouds (open-source fork of Terraform)
Pulumi	All clouds, written in Python/TypeScript/Go
Ansible, Chef, Puppet	Mainly configuration management (installing and configuring software)
2.5 Terraform vs Ansible
Terraform creates the infrastructure: servers, networks, databases. This is called provisioning.
Ansible configures what is inside the servers: install packages, copy files, start services. This is called configuration management.
In real projects they are used together: Terraform creates the server, then Ansible configures it.
Interview answer:

"Terraform is an Infrastructure as Code tool from HashiCorp. We write the infrastructure in HCL files, and Terraform creates it on any cloud like AWS or Azure. It gives repeatable environments, a preview with terraform plan, and everything is version-controlled in Git. In my projects, Terraform creates the infrastructure and Ansible configures the servers."

3. Terraform file basics
What it is: A configuration file (.tf) describes the resources you want. Terraform reads it and creates real resources.

Every file is made of three things:

hcl
resource "aws_instance" "one" {      # block type = resource
                                      # labels = "aws_instance" (resource type) and "one" (local name)
  instance_type = "t2.micro"          # argument = key = value
}
Block: a section like provider, resource, variable, output
Labels: names after the block type
Arguments: the settings inside the block
Practice: your first server

bash
mkdir terraform && cd terraform
vim main.tf
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"   # valid AMI for your region
  instance_type = "t2.micro"
}
Tip 3.3: let Terraform find the latest AMI (no more expired AMI IDs)

hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

resource "aws_instance" "one" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
}
A data source (data block) reads information that already exists. It does not create anything.

4. Core commands
Remember the order: I – P – A – D (Init, Plan, Apply, Destroy)

Command	What it does
terraform init	Prepares the folder: downloads provider plugins and modules, and sets up the backend (where the state file is saved)
terraform fmt	Fixes spacing and alignment of .tf files
terraform validate	Checks the code for syntax errors and wrong references
terraform plan	Shows what Terraform will create, change or delete. Changes nothing.
terraform apply	Creates or updates the real resources
terraform destroy	Deletes all resources managed by this code
4.1 terraform init
Downloads provider plugins into the .terraform folder. Plugins are the part that actually talks to AWS, Azure, etc.
Creates .terraform.lock.hcl, which records the exact provider versions so everyone in the team uses the same ones. Commit this file to Git.
Providers come from the Terraform Registry: https://registry.terraform.io
You don't run init every time. Run it again only when you add a provider, add or change a module, or change the backend.
4.2 terraform plan
Compares your code with what already exists and prints + create, ~ change, - destroy.
Optional arguments you didn't write get the provider's default value.
Save a plan and apply exactly that plan:
bash
terraform plan -out=myplan
terraform apply myplan
Preview what destroy will delete: terraform plan -destroy (this only shows the plan; it deletes nothing).
4.3 apply and destroy without the "yes" prompt
bash
terraform apply -auto-approve
terraform destroy -auto-approve
4.4 terraform validate
Checks syntax, wrong attribute names and wrong references.
It does not need variable values and does not connect to the cloud. Missing variable values are reported later by plan.
4.5 terraform fmt
bash
terraform fmt          # format files in this folder
terraform fmt -check   # used in CI pipelines: fails if files are not formatted
Interview answer:

"The workflow is init, plan, apply. init downloads providers and sets up the backend, plan shows the changes without touching anything, and apply makes the changes. In pipelines, we run fmt -check, validate and plan on every pull request, and apply only after approval."

5. Meta-arguments
What it is: Special arguments that work on any resource and change how Terraform creates it.

5.1 count – create many copies of the same thing
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  count         = 3
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "dev-server-${count.index + 1}"   # dev-server-1, dev-server-2, dev-server-3
  }
}
count.index starts at 0.
Use case: 3 identical web servers.
Watch out: if you remove the middle item from a list used with count, Terraform shifts the index numbers and may recreate servers. Use for_each when items have names.
5.2 for_each – create resources with different values
hcl
resource "aws_instance" "one" {
  for_each      = toset(["dev-server", "test-server", "prod-server"])
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = each.key
  }
}
With a map you can give each item its own settings:

hcl
resource "aws_instance" "one" {
  for_each = {
    dev  = "t2.micro"
    prod = "t2.medium"
  }
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = each.value
  tags = {
    Name = "${each.key}-server"
  }
}
count vs for_each

count	for_each
Input	A number	A set or map
Resource address	aws_instance.one[0]	aws_instance.one["dev"]
Remove one item	Others may be recreated	Only that item is removed
Use for	Identical copies	Named items with different values
5.3 depends_on – control the order
Terraform usually works out the order by itself. If resource B uses aws_vpc.one.id, Terraform knows the VPC must be created first. This is an implicit dependency.

When there is no reference but the order still matters, use depends_on. This is an explicit dependency.

hcl
resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "raham-server"
  }
}

resource "aws_s3_bucket" "two" {
  bucket     = "terraformbucketabcd123"   # bucket names must be globally unique
  depends_on = [aws_instance.one]
}
5.4 lifecycle – change the default create/delete behaviour
Setting	What it does	Use case
prevent_destroy = true	Terraform refuses any plan that would delete this resource	Production databases
ignore_changes = [tags] or = all	Terraform ignores changes made outside the code for these attributes	Tags changed by another team or tool
create_before_destroy = true	New resource is created first, then the old one is deleted	Avoid downtime when replacing a server
hcl
resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "raham-server"
  }

  lifecycle {
    prevent_destroy = true
    # ignore_changes        = all
    # create_before_destroy = true
  }
}
How to test each one:

prevent_destroy: run terraform destroy → you get an error.
ignore_changes: change the Name tag in the console → terraform apply shows no changes.
create_before_destroy: change the AMI ID → apply creates the new server before deleting the old one.
5.5 Parallelism
Terraform creates independent resources at the same time.
By default it runs 10 operations at once. You can change this number.
bash
terraform apply -auto-approve -parallelism=1    # one at a time
terraform apply -auto-approve -parallelism=20   # faster for big setups
Works for plan, apply and destroy.

Interview answer:

"Meta-arguments change how a resource is created. count makes identical copies, for_each makes named copies with different values, depends_on sets the order when there's no direct reference, and lifecycle controls deletion, for example prevent_destroy on production databases and create_before_destroy to avoid downtime."

6. Target and replace
6.1 -target
What it is: An option to run plan, apply or destroy on only one resource.

bash
terraform state list
terraform destroy -auto-approve -target='aws_instance.one[3]'
terraform destroy -auto-approve -target='aws_instance.one[1]' -target='aws_instance.one[2]'
terraform apply   -auto-approve -target='aws_instance.one[0]'
Use case: emergency fix for one resource.
Watch out: -target is for exceptional cases. Using it regularly makes your code and real infrastructure go out of sync.
6.2 Replace (old name: taint)
What it is: Force Terraform to delete and recreate a resource, even if the code didn't change.

Use case: a server is broken or half-created and you want a fresh one.

bash
# Modern way (recommended)
terraform apply -auto-approve -replace='aws_instance.one[0]'

# Old way (deprecated, still works)
terraform taint aws_instance.one[0]
terraform untaint aws_instance.one[0]
terraform apply -auto-approve
Interview answer:

"-target limits a run to specific resources and is used only in emergencies. To recreate a resource, I use terraform apply -replace, which replaced the older terraform taint command."

7. Import
What it is: Bringing a resource that was created manually (in the console) under Terraform's control.

Use case: the team created servers by hand in the past, and now you want Terraform to manage them.

Method 1 – Import block + auto-generate the code (recommended, Terraform 1.5+)
Create a server manually and copy its instance ID.
Write main.tf:
hcl
provider "aws" {
  region = "us-east-1"
}

import {
  to = aws_instance.one
  id = "i-0c23bdc1b7b73d61c"   # your instance ID
}
Generate the resource code and import:
bash
terraform plan -generate-config-out=ec2.tf   # Terraform writes the resource block into ec2.tf
terraform apply -auto-approve                 # resource is now in the state file
terraform state list
Watch out: sometimes the generated file has arguments that conflict with each other (for example both ipv6_address_count and ipv6_addresses). If plan shows an error, delete the argument it complains about and run plan again.
Import blocks can import many resources at once.
Method 2 – CLI command (older)
bash
# You must write the resource block in main.tf first
terraform import aws_instance.one i-0c23bdc1b7b73d61c
Imports only into the state file and one resource at a time. You still write the code yourself.
Interview answer:

"For manually created resources, I write an import block with the resource ID and run terraform plan -generate-config-out so Terraform writes the code for me, then apply. After that, plan should show no changes, which means code and real infrastructure match."

8. State file
What it is: terraform.tfstate is a JSON file where Terraform records every resource it manages: IDs, IPs and all attributes. It is Terraform's memory.

Why it matters:

Terraform compares code (desired state) with the state file and real cloud (current state) to know what to change.
If you lose the state file, Terraform no longer knows which resources it created.
The state file can contain passwords and keys in plain text. Never commit it to Git.
Files you will see:

File	Purpose
terraform.tfstate	Current state
terraform.tfstate.backup	The previous version, saved automatically every time state changes
8.1 State commands
Never edit the state file by hand. Use these commands:

Command	Use
terraform state list	List all resources in state
terraform state show aws_subnet.two	Show details of one resource
terraform state mv aws_subnet.two aws_subnet.three	Rename a resource in state (no recreation)
terraform state rm aws_subnet.three	Stop managing a resource (it is not deleted from the cloud)
terraform state pull	Print the state from the backend
terraform show	Human-readable view of the whole state
Modern alternative to state mv: a moved block in code, so the rename is reviewed in Git.

hcl
moved {
  from = aws_subnet.two
  to   = aws_subnet.three
}
8.2 Refresh
What it is: Updating the state file with the latest real values from the cloud.

plan, apply and destroy refresh automatically.
terraform refresh is deprecated. Use:
bash
terraform apply -refresh-only    # update state with real values, change no infrastructure
terraform plan  -refresh=false   # skip refresh (faster, for big setups)
Example: someone manually changes a tag on a server that Terraform manages. apply -refresh-only records the new tag in state without touching the server.
Watch out: refresh only updates resources already in state. A brand-new server created by hand is not added. For that, use import (section 7).
Interview answer:

"The state file is Terraform's record of everything it manages. It maps code to real resource IDs, so Terraform knows what to create, change or delete. It can contain secrets, so we keep it in a remote, encrypted, versioned backend with locking, never in Git."

9. Backends and state locking
9.1 Backend
What it is: The backend decides where the state file is stored.

Default backend: local (terraform.tfstate in your folder).
Problem with local: only you can use it. If your laptop is lost, the state is lost.
Real projects use a remote backend: S3 (AWS), Azure Storage (Azure), GCS (GCP) or HCP Terraform.
Advantages of a remote backend: team collaboration, central storage, versioning, encryption, disaster recovery, and locking.

9.2 State locking
What it is: While one person runs apply, the state file is locked so nobody else can change it at the same time.

Locking happens automatically on every operation that can write state (plan, apply, destroy), and the lock is released when the operation finishes. You don't lock it manually.
Why: if two people run apply together, the state can get corrupted, or resources can be duplicated or deleted by mistake.
If the state is locked, the second person gets an "Error acquiring the state lock" message. Use -lock-timeout=5m to make Terraform wait instead of failing.
The local backend also locks (using a .terraform.tfstate.lock.info file), but it only protects one machine.
If a lock gets stuck (for example, a crash), remove it only after confirming nobody else is running:
bash
terraform force-unlock <LOCK_ID>
9.3 S3 backend with locking (practice)
Step 1: Create an S3 bucket and enable versioning (so you can recover an old state).

Step 2: Add the backend block:

hcl
provider "aws" {
  region = "us-east-1"
}

terraform {
  backend "s3" {
    bucket       = "my-tfstate-bucket-12345"   # your bucket name
    key          = "dev/terraform.tfstate"      # path of the state file inside the bucket
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true                         # S3 native locking (Terraform 1.10+)
  }
}

resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "dev-server"
  }
}
Step 3: Run terraform init. If you already had a local state, Terraform asks to copy it to S3. Type yes (or run terraform init -migrate-state).

Test locking: open two terminals. Run terraform apply in the first, and while it waits for "yes", run terraform apply in the second → you'll see the lock error. While locked, you can see a .tflock file next to the state in the bucket.

Older method: locking with a DynamoDB table (dynamodb_table = "terraform-locks", partition key LockID). It is deprecated since Terraform 1.11 in favour of use_lockfile. You may still see it in old projects and interview questions.

9.4 Moving state back from S3 to local
Remove the backend "s3" block from your code.
Run terraform init -migrate-state → type yes.
9.5 Local backend with a custom path, and partial configuration
hcl
terraform {
  backend "local" {
    path = "/tmp/abc.tfstate"
  }
}
Partial configuration: leave values out of the code and pass them during init. Useful for using the same code with different state files.

hcl
terraform {
  backend "local" {}
}
bash
terraform init -backend-config="path=state_data/terraform.dev.tfstate"
terraform init -backend-config="path=state_data/terraform.prod.tfstate" -migrate-state
Command	When to use
terraform init -migrate-state	Backend changed and you want to copy the existing state to the new backend
terraform init -reconfigure	Backend changed and you want to start fresh, without copying state
9.6 Quick Q&A
Question	Answer
Default backend?	local
Command to move state to a new backend?	terraform init -migrate-state
Why lock the state file?	To stop two runs from changing it at the same time and corrupting it
When is the state locked?	Automatically during every operation that can write state (plan, apply, destroy)
Does the local backend lock?	Yes, but only on that one machine. It can't be shared by a team.
Why use S3?	Central, shared, versioned, encrypted storage with locking via use_lockfile
Interview answer:

"We store state in a remote backend, an S3 bucket with versioning and encryption, or an Azure Storage container. Locking is automatic: on S3 we use use_lockfile = true, which replaced DynamoDB locking. If a lock gets stuck after a crash, we use terraform force-unlock only after confirming no one else is running."

10. Providers and the terraform block
10.1 Provider
What it is: A plugin that lets Terraform talk to a platform's API (AWS, Azure, GCP, Kubernetes, GitHub…).

Provider tiers:

Tier	Maintained by	Example
Official	HashiCorp	hashicorp/aws, hashicorp/azurerm
Partner	The technology company	Datadog, MongoDB Atlas
Community	Individuals	Many small providers
10.2 Locking provider versions
The first init downloads the newest version allowed by your version constraint and writes it into .terraform.lock.hcl.
Next time, init uses the version in the lock file, not the latest one. This keeps everyone on the same version.
To upgrade providers on purpose: terraform init -upgrade.
After adding a new provider, terraform init is required.
terraform providers lists the providers your code needs.
10.3 The terraform block
What it is: Global settings: required Terraform version, required providers and backend.

hcl
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"      # 5.70 or newer, but below 6.0
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
Version constraint symbols:

Symbol	Meaning
= 5.70.0	Exactly this version
>= 5.70.0	This version or newer
~> 5.70	Newer minor versions only (5.71, 5.80), never 6.0
~> 5.70.0	Only patch updates (5.70.1, 5.70.2)
~> is the most used in real projects: you get fixes, but no surprise breaking changes.

10.4 Multiple providers
hcl
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.9"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 6.10"
    }
  }
}
Check the Terraform version: terraform -version (also terraform -v or terraform --version).

Interview answer:

"A provider is the plugin that talks to a cloud's API. We pin versions with ~> in required_providers, and the .terraform.lock.hcl file locks the exact version, so the whole team and the pipeline use the same one. We upgrade deliberately with terraform init -upgrade."

11. Locals and comments
11.1 locals
What it is: Named values you define once and reuse. Like a constant in programming.

Use case: the environment name appears in 20 places. Define it once.

hcl
provider "aws" {
  region = "us-east-1"
}

locals {
  env = "test"
}

resource "aws_vpc" "one" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "${local.env}-vpc"
  }
}

resource "aws_subnet" "two" {
  vpc_id     = aws_vpc.one.id
  cidr_block = "10.0.1.0/24"
  tags = {
    Name = "${local.env}-subnet"
  }
}

resource "aws_instance" "three" {
  subnet_id     = aws_subnet.two.id
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "${local.env}-server"
  }
}
locals vs variables: a variable can be changed from outside (tfvars, CLI). A local is fixed inside the code.

11.2 Comments
hcl
# single-line comment
// single-line comment
/* multi-line
   comment */
Watch out: if you comment out a whole resource block and run apply, Terraform thinks you removed it and deletes the real resource.

12. Variables, tfvars and outputs
What it is: Variables let you change values without editing the code.

Why:

Reusable: same code for Dev, Test, Prod
Clean: no hard-coded values
Flexible: pass values at run time
Kind	Who gives the value	Block
Input variable	The user	variable
Output value	Terraform, after apply	output
Local value	Calculated inside the code	locals
12.1 Data types
Type	Meaning	Example
string	Text	"dev", "us-east-1"
number	Number	2, 300
bool	True or false	true, false
list	Ordered values	["t2.micro", "t3.micro"]
map	Key-value pairs	{ env = "dev", tier = "1" }
object	Named attributes with their own types	{ name = "app", size = 2 }
tuple	Ordered values of different types	["app", 2, true]
12.2 String and number
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "raham" {
  count         = var.instance_count
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = var.instance_type
  tags = {
    Name = "Raham"
  }
}

variable "instance_count" {
  type        = number
  description = "How many servers to create"
  default     = 3
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}
12.3 List
main.tf

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  count         = length(var.instance_type)
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = var.instance_type[count.index]
  tags = {
    Name = var.instance_name[count.index]
  }
}
variables.tf

hcl
variable "instance_type" {
  type    = list(string)
  default = ["t2.micro", "t2.small", "t2.medium", "t2.large"]
}

variable "instance_name" {
  type    = list(string)
  default = ["dev-server", "test-server", "uat-server", "prod-server"]
}
12.4 Map
main.tf

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags          = var.tags
}
variables.tf

hcl
variable "tags" {
  type = map(string)
  default = {
    Name        = "MyInstance"
    Environment = "Development"
    Client      = "TCS"
  }
}
12.5 tfvars files – one file per environment
What it is: A file that holds values for your variables.

Terraform automatically loads terraform.tfvars, terraform.tfvars.json and any *.auto.tfvars files.
Other files (like dev.tfvars) are loaded only when you pass -var-file.
main.tf

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  count         = var.instance_count
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = var.instance_type
  tags = {
    Name = var.instance_name
  }
}
variables.tf (no defaults, so values must come from tfvars)

hcl
variable "instance_count" {
  type = number
}

variable "instance_type" {
  type = string
}

variable "instance_name" {
  type = string
}
dev.tfvars

hcl
instance_count = 1
instance_type  = "t2.micro"
instance_name  = "dev-server"
test.tfvars

hcl
instance_count = 2
instance_type  = "t2.medium"
instance_name  = "test-server"
bash
terraform apply -auto-approve -var-file="dev.tfvars"
terraform apply -auto-approve -var-file="test.tfvars"
Watch out: in one folder with one state file, applying test.tfvars after dev.tfvars changes the dev servers into test servers. To keep both, use workspaces (section 13) or separate state files.

12.6 Passing variables from the CLI
bash
terraform apply -auto-approve -var="instance_type=t2.micro"
terraform apply -auto-approve -var="instance_type=t2.micro" -var="instance_count=2"
One or two values → -var
Many values → a tfvars file with -var-file
If a variable has no value anywhere, Terraform asks you to type it.
12.7 Environment variables
Any environment variable named TF_VAR_<variable_name> sets that variable.

Linux / Mac

bash
export TF_VAR_instance_type="t2.micro"
export TF_VAR_instance_count=1
export TF_VAR_instance_types='["t2.micro", "t2.medium"]'                 # list
export TF_VAR_tagmap='{ Environment = "dev", Project = "demo" }'         # map
Windows PowerShell

powershell
$env:TF_VAR_instance_type  = "t2.micro"
$env:TF_VAR_instance_count = 1
$env:TF_VAR_instance_name  = "abcd"
Other useful environment variables: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION (credentials and region for the AWS provider), TF_LOG (debugging).

12.8 Variable precedence (who wins)
If the same variable is set in many places, the higher one in this list wins:

-var and -var-file on the command line (if you pass several, the last one wins)
*.auto.tfvars files (alphabetical order)
terraform.tfvars.json
terraform.tfvars
TF_VAR_ environment variables
default in the variable block
If none of these exist, Terraform asks you to type the value
Memory trick: "the closer to the command, the stronger."

12.9 Outputs
What it is: Values Terraform prints after apply, like a server's public IP.

hcl
output "public_ip" {
  value = aws_instance.one[0].public_ip
}

output "db_password" {
  value     = var.db_password
  sensitive = true      # hidden in the terminal (but still saved in the state file)
}
bash
terraform output
terraform output public_ip
Interview answer:

"Variables make the same code work for every environment. We keep values in tfvars files, one per environment, and pass them with -var-file. Precedence goes CLI first, then auto.tfvars, terraform.tfvars, environment variables, and finally the default. Outputs expose values like IPs to the user or to other modules."

13. Workspaces
What it is: Several state files for the same code. Each workspace is a separate, isolated copy of the infrastructure.

Default workspace: default (it can't be deleted).
With the local backend, workspace states are saved in the terraform.tfstate.d/ folder.
Use ${terraform.workspace} in code to get the current workspace name.
Command	Use
terraform workspace list	List workspaces (* = current)
terraform workspace new dev	Create and switch to dev
terraform workspace show	Show current workspace
terraform workspace select dev	Switch to dev
terraform workspace delete dev	Delete dev
Delete rules:

Destroy the resources first (Terraform refuses to delete a workspace that still manages resources, unless you use -force).
You can't delete the workspace you're in. Switch first.
You can't delete default.
Practice (use the tfvars code from section 12.5):

bash
terraform workspace new dev
terraform apply -auto-approve -var-file="dev.tfvars"

terraform workspace new test
terraform apply -auto-approve -var-file="test.tfvars"

terraform workspace new prod
terraform apply -auto-approve -var-file="prod.tfvars"
Clean up:

bash
terraform destroy -auto-approve -var-file="prod.tfvars"
terraform workspace select test
terraform workspace delete prod

terraform destroy -auto-approve -var-file="test.tfvars"
terraform workspace select dev
terraform workspace delete test

terraform destroy -auto-approve -var-file="dev.tfvars"
terraform workspace select default
terraform workspace delete dev
Watch out: all workspaces share the same backend and credentials. Many companies prefer separate folders and backends per environment for production, so a mistake in Dev can never touch Prod.

Interview answer:

"Workspaces let one configuration have several state files, for example dev, test and prod. It's quick for similar environments. For production, many teams use separate folders or backends instead, for stronger isolation and different credentials."

14. Dynamic blocks
What it is: A loop that creates repeated nested blocks inside a resource (like many ingress rules in a security group).

Use case: a security group with 10 ports. Without a dynamic block, you'd write 10 ingress blocks.

hcl
provider "aws" {
  region = "us-east-1"
}

locals {
  ingress_rules = [
    { port = 443 },
    { port = 80 },
    { port = 22 }
  ]
}

resource "aws_security_group" "allow_tls" {
  name        = "terra-sg"
  description = "Allow web and SSH inbound traffic"

  dynamic "ingress" {
    for_each = local.ingress_rules
    content {
      description = "Port ${ingress.value.port}"
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }

  tags = {
    Name = "terra-sg"
  }
}
Watch out: opening port 22 to 0.0.0.0/0 is fine for a lab, but in real projects allow SSH only from your own IP.

Interview answer:

"A dynamic block generates repeated nested blocks from a list or map, like security group rules. It keeps the code short and lets us control the rules through a variable."

15. Modules
What it is: A folder of Terraform files that you can reuse. Like a function in programming.

Root module: the main folder where you run Terraform commands.
Child module: a module called by another module.
Modules downloaded or linked by terraform init are recorded in .terraform/modules/.
All modules share the providers set up in the root module. Modules don't get their own plugins.
Use case: the company writes one VPC module with security rules built in. 20 teams reuse it instead of writing their own.

15.1 Simple modules
bash
yum install tree -y
mkdir -p modules/my_instance modules/s3_module modules/vpc_module
.
├── main.tf
└── modules
    ├── my_instance
    │   └── main.tf
    ├── s3_module
    │   └── main.tf
    └── vpc_module
        └── main.tf
main.tf (root)

hcl
provider "aws" {
  region = "us-east-1"
}

module "vpc" {
  source = "./modules/vpc_module"
}

module "ec2" {
  source = "./modules/my_instance"
}

module "s3" {
  source = "./modules/s3_module"
}
modules/my_instance/main.tf

hcl
resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "module-server"
  }
}
modules/s3_module/main.tf

hcl
resource "aws_s3_bucket" "example" {
  bucket = "rahamdemo-tf-test-bucket"   # must be globally unique
}
modules/vpc_module/main.tf

hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "module-vpc"
  }
}
Run terraform init (it registers the modules), then plan and apply.

15.2 Module inputs and outputs
How data moves:

Root → child: the root passes values into the child's variable blocks.
Child → root: the child shares values through output blocks. The root reads them as module.<name>.<output>.
A child module can't see the root's variables or another module's resources directly. Everything goes through variables and outputs.
.
├── main.tf
└── modules
    └── myec2
        ├── main.tf
        ├── outputs.tf
        └── variables.tf
main.tf (root)

hcl
provider "aws" {
  region = "us-east-1"
}

module "server" {
  source        = "./modules/myec2"
  instance_type = "t2.micro"        # value passed into the child module
  instance_name = "module-server"
}

output "module_output" {
  value = module.server.public_ip   # value read from the child module
}
modules/myec2/main.tf

hcl
resource "aws_instance" "one" {
  ami           = var.ami
  instance_type = var.instance_type
  tags = {
    Name = var.instance_name
  }
}
modules/myec2/variables.tf

hcl
variable "ami" {
  type    = string
  default = "ami-xxxxxxxxxxxxxxxxx"
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "instance_name" {
  type    = string
  default = "module-server"
}
modules/myec2/outputs.tf

hcl
output "public_ip" {
  value = aws_instance.one.public_ip
}
15.3 Module sources
hcl
module "local"    { source = "./modules/vpc" }                                   # local folder
module "registry" { source = "terraform-aws-modules/vpc/aws"  version = "~> 5.0" }  # public registry
module "git"      { source = "git::https://github.com/org/repo.git//vpc?ref=v1.2.0" } # Git with a tag
15.4 Publishing a public module (Terraform Registry rules)
Code on GitHub in a public repo
Repo name format: terraform-<PROVIDER>-<NAME> (example: terraform-aws-ec2-instance)
Repo has a description
Standard structure: main.tf, variables.tf, outputs.tf, plus a README.md
Release tags in semantic version format: v1.0.0 or 1.0.0
Interview answer:

"A module is a reusable folder of Terraform code with inputs as variables and outputs. We built modules for VNet, AKS and storage with our security defaults, versioned them with Git tags, and app teams call them with a few variables. It keeps code DRY and consistent across teams."

16. Functions
What it is: Built-in helpers to change or combine values. Written as name(arg1, arg2). You can't write your own functions; only built-in ones exist.

Practise in the console:

bash
terraform console
hcl
> upper("dev")                              # "DEV"
> lower("PROD")                             # "prod"
> join("-", ["dev", "web", "01"])           # "dev-web-01"
> split(",", "a,b,c")                       # ["a", "b", "c"]
> length(["t2.micro", "t3.micro"])          # 2
> max(3, 7, 2)                              # 7
> lookup({ dev = "t2.micro" }, "prod", "t2.small")   # "t2.small" (default used)
> merge({ a = 1 }, { b = 2 })               # { a = 1, b = 2 }
> toset(["a", "a", "b"])                    # ["a", "b"]
> cidrsubnet("10.0.0.0/16", 8, 1)           # "10.0.1.0/24"
> base64encode("hello")                     # "aGVsbG8="
> file("apache.sh")                         # contents of the file
> timestamp()                               # current time
Function categories: String, Numeric, Collection, Encoding, Filesystem, Date and Time, Hash and Crypto, IP Network, Type Conversion.

Type exit to leave the console.

17. Terraform graph
What it is: Shows the dependency relationships between resources, in DOT format.

bash
terraform graph                                  # prints DOT text
terraform graph | dot -Tsvg > graph.svg          # if Graphviz is installed
No Graphviz? Copy the output and paste it into an online Graphviz viewer (search "Graphviz online").

Practice code (VPC → subnet → server shows a clear chain):

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "one" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "dev-vpc"
  }
}

resource "aws_subnet" "two" {
  vpc_id     = aws_vpc.one.id
  cidr_block = "10.0.1.0/24"
  tags = {
    Name = "dev-subnet"
  }
}

resource "aws_instance" "three" {
  subnet_id     = aws_subnet.two.id
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "dev-server"
  }
}
You don't need to apply first. The graph is built from the code.

18. Debugging
What it is: Turning on detailed logs to find out why something fails.

Log level	Detail
TRACE	Everything (most detail)
DEBUG	Detailed
INFO	General info
WARN	Warnings
ERROR	Errors only
bash
export TF_LOG=TRACE
export TF_LOG_PATH="logs.txt"     # save logs to a file
terraform init
terraform plan

unset TF_LOG TF_LOG_PATH          # turn logging off
Windows PowerShell: $env:TF_LOG = "TRACE"

Common errors and fixes:

Error	Usual fix
No valid credential sources found	IAM role not attached or aws configure not done
InvalidAMIID.NotFound	AMI is from another region or deprecated
BucketAlreadyExists	S3 bucket names are global; choose a unique name
Error acquiring the state lock	Someone else is running; wait, or force-unlock if stuck
Inconsistent dependency lock file	Run terraform init (or init -upgrade)
19. Keeping secrets safe
Never write passwords or access keys in .tf files or commit them to Git.
Mark sensitive variables: sensitive = true hides them in the terminal.
Pass secrets with environment variables (TF_VAR_db_password) or from a pipeline secret store.
Read secrets from a secret manager: HashiCorp Vault, AWS Secrets Manager, Azure Key Vault.
Protect the state file: remote backend, encryption, restricted access.
Use IAM roles, managed identities or OIDC instead of long-lived access keys.
hcl
variable "db_password" {
  type      = string
  sensitive = true
}
Watch out: sensitive = true only hides the value on screen. The value is still saved in plain text in the state file. That's why the state file must be protected.

Newer Terraform versions (1.10+) add ephemeral values and write-only arguments, which let some secrets be used without being saved in state. Good to know for interviews.

Add a .gitignore to every Terraform repo:

.terraform/
*.tfstate
*.tfstate.*
*.tfvars        # only if your tfvars contain secrets
crash.log
20. Provisioners and user_data
What it is: Provisioners run commands or scripts during resource creation.

Important: HashiCorp recommends provisioners only as a last resort. Prefer user_data / cloud-init, a pre-built image (Packer), or a configuration tool like Ansible. Provisioners are still in the exam, so learn them.

20.1 local-exec – runs on your machine (where Terraform is installed)
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "three" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "abc-server"
  }

  provisioner "local-exec" {
    command = "echo ${self.public_ip} >> server_ips.txt"
  }
}
Use case: save the new server's IP into a file, or trigger a local script.

20.2 remote-exec – runs on the new server over SSH
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami                    = "ami-xxxxxxxxxxxxxxxxx"   # Amazon Linux
  instance_type          = "t2.micro"
  key_name               = "Rkeypair"                # existing key pair in AWS
  vpc_security_group_ids = ["sg-xxxxxxxxxxxxxxxxx"]  # must allow port 22 and 80
  tags = {
    Name = "rahaminstance"
  }

  connection {
    type        = "ssh"
    user        = "ec2-user"
    private_key = file("~/.ssh/Rkeypair.pem")        # private key of the same key pair
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo yum install -y httpd git",
      "sudo systemctl enable --now httpd",
      "sudo git clone https://github.com/karishma1521success/swiggy-clone.git /tmp/site",
      "sudo cp -r /tmp/site/* /var/www/html/"
    ]
  }
}
Watch out: each line in inline runs separately, so cd on one line does not carry to the next line. Use full paths, like above.

20.3 file provisioner – copy a file to the server
hcl
resource "aws_instance" "one" {
  ami                    = "ami-xxxxxxxxxxxxxxxxx"
  instance_type          = "t2.micro"
  key_name               = "Rkeypair"
  vpc_security_group_ids = ["sg-xxxxxxxxxxxxxxxxx"]

  connection {
    type        = "ssh"
    user        = "ec2-user"
    private_key = file("~/.ssh/Rkeypair.pem")
    host        = self.public_ip
  }

  provisioner "file" {
    source      = "apache.sh"
    destination = "/tmp/apache.sh"
  }

  provisioner "remote-exec" {
    inline = [
      "chmod +x /tmp/apache.sh",
      "sudo /tmp/apache.sh"
    ]
  }
}
20.4 user_data – the recommended way to set up a server at first boot
Not a provisioner. AWS runs the script as root when the server starts. No SSH needed.

hcl
resource "aws_instance" "one" {
  ami                    = "ami-xxxxxxxxxxxxxxxxx"
  instance_type          = "t2.micro"
  vpc_security_group_ids = ["sg-xxxxxxxxxxxxxxxxx"]   # allow port 80
  user_data              = file("apache.sh")

  tags = {
    Name = "rahaminstance"
  }
}
apache.sh

bash
#!/bin/bash
yum install -y httpd git
systemctl enable --now httpd
git clone https://github.com/Ironhack-Archive/online-clone-amazon.git /tmp/site
cp -r /tmp/site/* /var/www/html/
Open http://<public-ip> in the browser after 1–2 minutes.

Interview answer:

"Provisioners run scripts during resource creation: local-exec on the Terraform machine, remote-exec and file on the new server over SSH. HashiCorp recommends them only as a last resort. For server setup we prefer user_data or cloud-init, golden images with Packer, or Ansible."

21. TLS provider and S3 upload
21.1 TLS provider – generate a private key
Use case: create an SSH key pair in code for a lab.

hcl
resource "tls_private_key" "rsa_4096" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "local_file" "private_key_pem" {
  content         = tls_private_key.rsa_4096.private_key_pem
  filename        = "devops.pem"
  file_permission = "0400"
}
Watch out: the private key is also saved in the state file. Fine for practice, not for production keys.

21.2 Upload a file to S3
hcl
provider "aws" {
  region = "us-east-1"
}

resource "tls_private_key" "name" {
  algorithm = "RSA"
  rsa_bits  = 2048
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "demo-bucket-1234567890-for-tfkeypair"   # globally unique
}

resource "aws_s3_object" "file_upload" {
  bucket  = aws_s3_bucket.my_bucket.id
  key     = "demo.pem"
  content = tls_private_key.name.private_key_pem
}
aws_s3_object replaced the older, deprecated aws_s3_bucket_object.
To upload a file that already exists on disk, use source = "myfile.txt" instead of content.
Lab only: never store real private keys in S3.
22. HCP Terraform
What it is: HashiCorp's managed platform for running Terraform as a team. It was called Terraform Cloud and is now HCP Terraform (HCP = HashiCorp Cloud Platform). The self-hosted version is Terraform Enterprise.

What it gives you:

Remote runs (plan and apply run on HashiCorp's servers, not your laptop)
Remote state storage with locking
GitHub/GitLab integration (auto plan on every commit)
Variables and variable sets (same variables for many workspaces)
Policy as code (Sentinel or OPA), cost estimation
Private module registry, SSO, role-based access control, audit logs
HCP also hosts other HashiCorp products like Vault and Consul. Like Terraform, these are now under the Business Source License, not open source.

22.1 Setup (practice)
Account 1 – GitHub (stores the code)

Sign up at https://github.com
Create a repo → add a file main.tf with Terraform code → Commit
Account 2 – HCP Terraform

Go to https://app.terraform.io → Continue with GitHub → Authorize
Create an organization (example name: swiggy)
Create a workspace → Version Control Workflow → GitHub → select your repo → Create
Workspace → Variables → Add variable:
AWS_ACCESS_KEY_ID → category Environment variable → tick Sensitive → Save
AWS_SECRET_ACCESS_KEY → Environment variable → Sensitive → Save
No spaces before or after the key or value
New run → Start → it plans automatically → Confirm & apply
Next time you push code to GitHub, a plan starts automatically.
Real projects: instead of static access keys, use dynamic provider credentials (OIDC). HCP Terraform gets short-lived credentials for each run, so no keys are stored.

Delete resources: Workspace → Settings → Destruction and Deletion → Queue destroy plan.

22.2 Cost estimation
Shows the estimated monthly cost of the infrastructure before you apply.

Organization → Settings → Cost Estimation → Enable.

22.3 Sentinel – policy as code
What it is: Rules that are checked after plan and before apply. If a rule fails, the apply is blocked.

Use cases: every resource must have tags; only approved instance types; no security group open to the world.

Enforcement levels:

Level	What happens on failure
advisory	Warning only, apply continues
soft-mandatory	Blocked, but an authorised user can override
hard-mandatory	Blocked, no override
Example policy: every resource that supports tags must have Env = "Prod"

python
import "tfplan/v2" as tfplan

# Resources being created or updated
resources = filter tfplan.resource_changes as _, rc {
    rc.mode is "managed" and
    (rc.change.actions contains "create" or rc.change.actions contains "update")
}

validate_tags = func(rc) {
    after = rc.change.after else {}

    # Resource type has no tags argument, so skip it
    if not ("tags" in keys(after)) {
        return true
    }

    tags = after.tags
    if tags is null {
        return false
    }
    return (tags["Env"] else "") is "Prod"
}

main = rule {
    all resources as _, rc {
        validate_tags(rc)
    }
}
Steps:

Organization → Settings → Policies → Create policy → name it, choose Sentinel, paste the code, choose enforcement level (for example hard-mandatory) → Create.
Settings → Policy sets → Connect a new policy set → choose the policy → choose the workspaces → Save.
Run a plan with a resource that has no Env = "Prod" tag → the run is blocked.
Policy features may need a paid HCP Terraform plan. Check your plan's features.

Sentinel vs OPA:

Sentinel: made by HashiCorp, works only with HashiCorp products.
OPA (Open Policy Agent): open source, works with Terraform, Kubernetes, APIs and more. Policies are written in Rego. HCP Terraform supports both.
22.4 Run local CLI with HCP Terraform (cloud block)
hcl
terraform {
  cloud {
    organization = "my-terraform-batch-001"

    workspaces {
      name = "muthurepo"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "three" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "dev-server"
  }
}
bash
terraform login      # opens a browser, create a token, paste it
terraform init
terraform plan       # plan runs remotely, output streams to your terminal
The older way was backend "remote" { hostname = "app.terraform.io" ... }. It still works, but the cloud block is the recommended way now.

Watch out: a workspace connected to GitHub (VCS workflow) does not allow terraform apply from your terminal. Use a CLI-driven workflow workspace for this practice.

Interview answer:

"HCP Terraform, formerly Terraform Cloud, is HashiCorp's managed service for team Terraform: remote state with locking, remote runs triggered from Git, variable sets, a private module registry, and policy as code with Sentinel or OPA that blocks non-compliant plans before apply."

23. Vault
What it is: HashiCorp Vault is a tool to store and control access to secrets: passwords, tokens, certificates and keys. It can also create short-lived credentials on demand (dynamic secrets).

Real-world problems it solves:

AWS access keys written directly in .tf files
Database passwords committed to GitHub by mistake
Long-lived credentials that attackers can use for months if leaked
How it helps Terraform: Terraform asks Vault for credentials at run time, uses them, and they expire automatically. Nothing is hard-coded.

23.1 Install Vault (Ubuntu EC2, t2.medium)
bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y vault
vault -version
23.2 Start Vault in dev mode
bash
vault server -dev
This keeps running in the terminal. Open a second terminal for the next commands.
It prints a Root Token. Copy it.
Dev mode keeps everything in memory (all data is lost on restart) and listens only on 127.0.0.1:8200. Never use dev mode in production.
To open the web UI from your browser, start it with vault server -dev -dev-listen-address=0.0.0.0:8200 and allow port 8200 only from your IP in the security group.
Second terminal:

bash
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN="<root-token>"
vault status
23.3 Use case 1 – Dynamic AWS credentials
bash
vault secrets enable -path=aws aws
vault secrets list

vault write aws/config/root \
    access_key=<YOUR_ACCESS_KEY> \
    secret_key=<YOUR_SECRET_KEY> \
    region=us-east-1

vault write aws/roles/terraform-role \
    credential_type=iam_user \
    policy_document=-<<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:*"],
      "Resource": "*"
    }
  ]
}
EOF

vault read aws/creds/terraform-role     # creates a NEW IAM user with temporary keys
Use these credentials in Terraform:

hcl
provider "vault" {}      # reads VAULT_ADDR and VAULT_TOKEN from the environment

data "vault_aws_access_credentials" "creds" {
  backend = "aws"
  role    = "terraform-role"
}

provider "aws" {
  region     = "us-east-1"
  access_key = data.vault_aws_access_credentials.creds.access_key
  secret_key = data.vault_aws_access_credentials.creds.secret_key
}

resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
}
New IAM keys can take a few seconds to start working. If the first plan fails with an auth error, run it again.

23.4 Use case 2 – Store and read app secrets (KV v2)
bash
vault secrets enable -path=secret kv-v2
vault secrets list

vault kv put secret/myapp username="appuser" password="Demo-Password-123!"
vault kv get secret/myapp
vault kv get -field=password secret/myapp

# rotate (KV v2 keeps old versions)
vault kv put secret/myapp username="appuser" password="Demo-Password-Rotated-456!"
vault kv get secret/myapp
vault kv get -version=1 secret/myapp     # read the old version
In dev mode, secret/ is already enabled as KV v2. If vault secrets enable -path=secret says "path is already in use", skip that step.

KV v1 (no versions) practice:

bash
vault secrets enable -path=my kv
vault kv put my/path user=raham
vault kv get -format=json my/path
vault kv delete my/path
23.5 Use case 3 – Dynamic database credentials (PostgreSQL)
Step 1 – Start PostgreSQL (lab only)

bash
docker run -d \
  --name vault-postgres \
  --network host \
  -e POSTGRES_USER=vaultadmin \
  -e POSTGRES_PASSWORD=Lab-Only-Password-123 \
  -e POSTGRES_DB=appdb \
  postgres:16
--network host works on Linux. On Docker Desktop (Windows/Mac), use a Docker network and the container name instead.

Step 2 – Create a read-only group role in PostgreSQL

bash
docker exec -it vault-postgres psql -U vaultadmin -d appdb
sql
CREATE ROLE app_readonly NOLOGIN;
GRANT CONNECT ON DATABASE appdb TO app_readonly;
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;
\du
\q
Step 3 – Enable and configure the database secrets engine

bash
vault secrets enable database

vault write database/config/postgres \
  plugin_name=postgresql-database-plugin \
  connection_url="postgresql://{{username}}:{{password}}@127.0.0.1:5432/appdb?sslmode=disable" \
  allowed_roles="app-readonly" \
  username="vaultadmin" \
  password="Lab-Only-Password-123"
The database address must be reachable from the Vault server.

Step 4 – Create a Vault role that creates temporary DB users

bash
vault write database/roles/app-readonly \
  db_name=postgres \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT app_readonly TO \"{{name}}\";" \
  revocation_statements="REVOKE app_readonly FROM \"{{name}}\"; DROP ROLE IF EXISTS \"{{name}}\";" \
  default_ttl="1h" \
  max_ttl="24h"
Step 5 – Get credentials

bash
vault read database/creds/app-readonly
Each time you run this, Vault creates a new database user with a 1-hour lease.

What happens after one hour?

Before expiry: the app uses the credentials.
Renewal: the app can renew the lease, up to max_ttl (24h).
Expiry: Vault runs the revocation statement and the DB user is deleted.
Next request: Vault creates a fresh user.
Interview answer:

"Vault stores secrets centrally and can create dynamic, short-lived credentials, for example an AWS IAM user or a database user that expires after one hour. Terraform reads credentials from Vault at run time, so nothing is hard-coded, and leaked credentials stop working on their own."

24. OpenTofu
What it is: An open-source fork of Terraform, created in 2023 after HashiCorp changed Terraform's license. It is a community project under the Linux Foundation. The command is tofu instead of terraform.

Terraform	OpenTofu
License	Business Source License (free, not open source)	MPL 2.0 (open source)
Maintained by	HashiCorp (an IBM company)	Community, Linux Foundation
Providers	Terraform Registry	OpenTofu Registry. Most Terraform providers work.
Managed platform	HCP Terraform	No official one (third-party tools like Spacelift, env0, Scalr)
Unique features	HCP integration, newest HashiCorp features	Built-in state encryption, some features Terraform doesn't have
Commands	terraform init/plan/apply	tofu init/plan/apply
24.1 Install
Windows

powershell
winget install --exact --id=OpenTofu.Tofu
tofu -version
Linux: download the latest stable release (not an -rc / -alpha version) from https://github.com/opentofu/opentofu/releases, then:

bash
unzip tofu_<VERSION>_linux_amd64.zip
sudo mv tofu /usr/local/bin/tofu
tofu version
If tofu is not found, add /usr/local/bin to your PATH:

bash
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
source ~/.bashrc
24.2 Practice
hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "one" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t2.micro"
  tags = {
    Name = "raham-server"
  }
}
bash
tofu init
tofu plan
tofu apply
tofu destroy
24.3 Migrate from Terraform to OpenTofu
Back up your code and state file.
Run terraform plan and make sure there are no pending changes.
Check the OpenTofu migration guide for your Terraform version.
Install OpenTofu.
Run tofu init, then tofu plan. It should show no changes.
25. Terraformer
What it is: An open-source CLI tool (started by Google) that reads existing cloud resources and generates both Terraform code and state for them.

Use case: a company has 500 resources created by hand and wants them in Terraform quickly.

bash
# 1. Install Terraform and configure AWS credentials (section 1)

# 2. Install Terraformer
wget https://github.com/GoogleCloudPlatform/terraformer/releases/download/0.8.24/terraformer-all-linux-amd64
chmod +x terraformer-all-linux-amd64
sudo mv terraformer-all-linux-amd64 /usr/local/bin/terraformer
terraformer --version

# 3. Create provider file and init (Terraformer needs the provider plugin)
cat > main.tf <<'EOF'
provider "aws" {
  region = "us-east-1"
}
EOF
terraform init

# 4. Import existing resources
terraformer import aws --resources=sg,ec2_instance,elb --regions=us-east-1

# 5. Go into a generated folder and fix the provider name in state
cd generated/aws/ec2_instance
terraform state replace-provider -auto-approve "registry.terraform.io/-/aws" "hashicorp/aws"
terraform init
terraform plan
Watch out: generated code is a starting point. Review it before you trust it. For a few resources, Terraform's own import blocks (section 7) are simpler. For Azure, Microsoft's aztfexport does the same job.

26. Terrascan
What it is: An open-source static analysis tool that scans IaC code for security and compliance problems before you deploy.

Advantages:

Runs in CI/CD pipelines, IDEs and Git hooks
Hundreds of built-in policies (CIS benchmarks, best practices)
Supports AWS, Azure, GCP, Kubernetes, Helm, Dockerfiles
Clear reports showing which rule failed and where
Other popular scanners: Checkov, Trivy (tfsec is now part of Trivy) and KICS. Concepts are the same.

26.1 Install
bash
curl -L "$(curl -s https://api.github.com/repos/tenable/terrascan/releases/latest | grep -o -E "https://.+?_Linux_x86_64.tar.gz")" > terrascan.tar.gz
tar -xf terrascan.tar.gz terrascan && rm terrascan.tar.gz
sudo install terrascan /usr/local/bin && rm terrascan
terrascan version
26.2 Scan
bash
terrascan init                 # download policies
terrascan scan -i terraform    # scan Terraform files in this folder
Insecure code (scan this first and see the findings):

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"
}
Improved code (scan again and compare):

hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"
  monitoring    = true          # detailed CloudWatch monitoring
  ebs_optimized = true

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"  # IMDSv2 only, blocks a common credential-theft attack
  }

  root_block_device {
    encrypted = true            # encrypt the disk
  }

  tags = {
    Name = "secure-server"
  }
}
Interview answer:

"We scan Terraform code in the pipeline with tools like Terrascan, Checkov or Trivy before plan. They catch problems like unencrypted disks, public S3 buckets or IMDSv1, and we fail the build on high-severity findings."

27. Azure with Terraform
Run these in VS Code on your laptop.

Step 1 – Install Azure CLI

powershell
winget install --exact --id Microsoft.AzureCLI
Step 2 – Log in and get your subscription ID

bash
az login --use-device-code
az account show --query id -o tsv
Step 3 – Write the code

hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = "<your-subscription-id>"   # required in azurerm v4 (or set ARM_SUBSCRIPTION_ID)
}

resource "azurerm_resource_group" "example" {
  name     = "raham-resources"
  location = "West Europe"
}

resource "azurerm_virtual_network" "main" {
  name                = "raham-network"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
}

resource "azurerm_subnet" "internal" {
  name                 = "internal"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.2.0/24"]
}

resource "azurerm_network_interface" "main" {
  name                = "raham-nic"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.internal.id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_linux_virtual_machine" "main" {
  name                  = "raham-vm"
  location              = azurerm_resource_group.example.location
  resource_group_name   = azurerm_resource_group.example.name
  size                  = "Standard_B1s"
  admin_username        = "azureuser"
  network_interface_ids = [azurerm_network_interface.main.id]

  admin_ssh_key {
    username   = "azureuser"
    public_key = file("~/.ssh/id_rsa.pub")   # create with: ssh-keygen -t rsa -b 4096
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  tags = {
    environment = "staging"
  }
}

resource "azurerm_storage_account" "example" {
  name                     = "rahamdemosaformc"   # 3-24 lowercase letters/numbers, globally unique
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "GRS"

  tags = {
    environment = "staging"
  }
}
Step 4 – Run

bash
terraform init
terraform plan
terraform apply
terraform destroy   # when finished, to avoid charges
Why these changes matter:

Using references like azurerm_resource_group.example.name (not the text "raham-resources") tells Terraform to create the resource group first. With plain text, Terraform may try to create the VNet before the group exists and fail.
azurerm_linux_virtual_machine is the current resource. azurerm_virtual_machine is the old one.
SSH keys are safer than a password written in code.
28. GCP with Terraform
Step 1 – Install Google Cloud CLI (Windows PowerShell)

powershell
(New-Object Net.WebClient).DownloadFile("https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe", "$env:Temp\GoogleCloudSDKInstaller.exe")
& $env:Temp\GoogleCloudSDKInstaller.exe
Step 2 – Log in

bash
gcloud init                                # log in and choose your project
gcloud auth application-default login      # gives Terraform the credentials
gcloud init logs in the CLI only. Terraform needs the second command.

Step 3 – Write the code

hcl
provider "google" {
  project = "<your-project-id>"
  region  = "europe-west1"
}

resource "google_storage_bucket" "static_site" {
  name                        = "rahamtfdemobuck007"   # globally unique
  location                    = "EU"
  uniform_bucket_level_access = true
}
Step 4 – Run

bash
terraform init
terraform plan
terraform apply
29. Certification exam guide
HashiCorp Certified: Terraform Associate (004) – current version, tests Terraform 1.12.

Item	Detail
Type	Multiple choice
Mode	Online, proctored
Duration	60 minutes
Questions	About 57 (HashiCorp doesn't publish the exact number)
Fee	70.50 USD (retake is a new purchase)
Passing score	Not published by HashiCorp. Aim for 80%+ in practice tests.
Result	Shown right after the exam
Validity	2 years
Study tips:

Check the official exam objectives page before you start: https://developer.hashicorp.com/certifications/terraform-associate
Practise every command in this README yourself. The exam asks "what happens when…" questions.
Most-tested areas: state and backends, the core workflow, variables and outputs, modules, import, -replace, moved, HCP Terraform features (workspaces, Sentinel, VCS workflow).
30. Interview cheat sheet
Question	Short answer
What is Terraform?	An IaC tool by HashiCorp that creates infrastructure on any cloud from HCL code.
What is IaC?	Managing infrastructure with code instead of manual clicks: repeatable, reviewed, version-controlled.
Terraform vs Ansible?	Terraform provisions infrastructure; Ansible configures software inside servers.
What does init do?	Downloads providers and modules, sets up the backend, writes the lock file.
plan vs apply?	plan previews changes; apply makes them.
What is the state file?	Terraform's record of the resources it manages, mapping code to real IDs.
Why remote state?	Team sharing, locking, versioning, encryption, no single laptop dependency.
What is state locking?	Automatic lock during operations so two runs can't change state at once.
How is state locked on S3 now?	use_lockfile = true (DynamoDB locking is deprecated).
count vs for_each?	count for identical copies; for_each for named items with different values.
Implicit vs explicit dependency?	Implicit from references (aws_vpc.one.id); explicit with depends_on.
How to recreate a resource?	terraform apply -replace=<address> (old: taint).
How to bring manual resources into Terraform?	import block + terraform plan -generate-config-out.
What is drift?	Real infrastructure changed outside Terraform; plan detects it.
What is a module?	A reusable folder of Terraform code with variables as inputs and outputs.
Variable precedence?	CLI > *.auto.tfvars > terraform.tfvars.json > terraform.tfvars > TF_VAR_ env > default.
What are workspaces?	Several state files for the same code, for example dev, test, prod.
Does sensitive = true protect secrets?	It only hides them on screen; they are still saved in state.
What is a provisioner?	Runs scripts during creation; a last resort. Prefer user_data or Ansible.
What is Sentinel?	HashiCorp's policy-as-code; checks the plan before apply and can block it.
Terraform vs OpenTofu?	OpenTofu is the open-source fork of Terraform, created in 2023 after the license change.
31. Corrections made to the original notes
Changes made while turning the class notes into this README, so you know what's different from before:

Topic	Original note	Corrected to
Advantages	"Dry run (Don't Repeat Yourself)"	Dry run = preview with plan. DRY = Don't Repeat Yourself. Two different ideas.
Alternatives	"GDE = Google"	Google Cloud Deployment Manager (now Infrastructure Manager)
Spelling	"Mitchel Hashimoto", "Cloud Agonistic", "Graphwiz"	Mitchell Hashimoto, cloud agnostic, Graphviz
init	Downloads latest plugins every time	Uses the versions in .terraform.lock.hcl; upgrades only with init -upgrade
validate	Shows an error when variable values are missing	Checks syntax and references only; missing values are reported by plan
plan -destroy	Listed as the way "to destroy"	Only previews a destroy; terraform destroy deletes
Parallelism	"Maximum 10 resources at a time"	Default 10 concurrent operations; can be changed
-target	Only for destroying a specific resource	Works for plan/apply/destroy; for exceptional use only
CLI import	terraform import aws_instance.one	Needs the ID too: terraform import aws_instance.one i-xxxx, and imports into state only
Refresh	Detects a manually created server	Refresh only updates resources already in state. New manual resources need import. terraform refresh is deprecated → apply -refresh-only.
State backup	Backup created when a resource is deleted	terraform.tfstate.backup is the previous state, saved every time state changes
Locking	"Once we complete our work we lock the state file"; "local backend doesn't support locking"	Locking is automatic during operations and released after. The local backend does lock, but only on one machine.
Lock behaviour	Second operation waits	Second operation fails with a lock error unless -lock-timeout is set
S3 locking	DynamoDB + init -upgrade	use_lockfile = true (Terraform 1.10+); DynamoDB locking is deprecated
Version constraint	version = ">5.70.0"	~> 5.70 to avoid surprise major upgrades
Env variable list	'{ "t2.micro", "t2.medium" }'	'["t2.micro", "t2.medium"]'
CLI code example	count = var.var.instance_name	count = var.instance_count
Modules	Each module has separate plugins	Modules share the root module's providers
Modules	Child modules can't refer to variables	Root passes values via child variables; root reads child outputs via module.<name>.<output>
Functions	"Start with braces ()"	Parentheses (), e.g. upper("dev")
Sentinel policy	Used resource.applied.tags	tfplan/v2 uses rc.change.after; added enforcement levels
Remote backend	backend "remote"	cloud block is the recommended way now
HCP tools	Described as open source	Now under the Business Source License
OpenTofu	Fewer providers and features; install an -rc build	Most Terraform providers work; it has some unique features; install a stable release
Vault install	apt-key add	apt-key is deprecated; used the signed-by keyring method
Vault	Terraform fetches secrets (no example)	Added a working Terraform + Vault provider example
remote-exec	sudo cd /var/www/html then move files	cd doesn't carry between lines; used full paths
"File provisioner"	Example actually used user_data	Split into a real file provisioner and a separate user_data example
apache.sh	Started with sudo -i	Removed (user_data already runs as root; sudo -i would hang the script)
S3 upload	aws_s3_bucket_object with source = "demo.pem"	aws_s3_object with content (deprecated resource; file might not exist at plan time)
Terrascan code	Extra }; name "Monitoring-Off" with monitoring = true; IMDS disabled	Fixed syntax; IMDSv2 required, encrypted disk
Azure code	Hard-coded names, old azurerm_virtual_machine, password in code, no subscription_id	References for correct order, azurerm_linux_virtual_machine, SSH key, subscription_id (required in azurerm v4)
GCP auth	gcloud init only	Also gcloud auth application-default login for Terraform
Exam	Pass 70%, 9 chapters, 70 $	Version 004 (Terraform 1.12), 70.50 USD; passing score not published
Duplicates	Dynamic blocks, functions, secrets, HCP, refresh repeated 2–3 times	Each topic appears once
Claude finished the response
