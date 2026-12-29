**What is Terraform? Explain how you have used it in your project.**
Terraform is an Infrastructure as Code tool developed by HashiCorp.
We use it to automate infrastructure provisioning instead of creating resources manually through cloud consoles.
It uses HCL (HashiCorp Configuration Language), where we define the desired infrastructure configuration.
Terraform compares this configuration with the existing infrastructure and state, generates an execution plan, and applies the required changes.
In my project, we use Terraform to provision AWS infrastructure such as EC2 instances, VPCs, subnets, security groups, IAM roles, and EKS-related resources.
We maintain Terraform code in Git and integrate it with Jenkins for automated infrastructure deployment. 
We also use reusable modules to avoid duplicating code across environments.
For state management, we use a remote backend such as S3 with state locking so that multiple team members or pipelines do not modify the same state simultaneously.
**What are the main advantages of Terraform?**
- Infrastructure provisioning is automated and repeatable.
- Infrastructure configurations can be maintained in Git.
- Modules help with code reusability.
- Supports multiple cloud providers.
- Provides a plan before applying changes.
- Helps identify infrastructure drift.
**Explain the Terraform workflow.**
Terraform follows a workflow consisting of initialization, validation, planning, and applying.
First, I execute terraform init to initialize the working directory and download the required providers and modules.
Next, I use terraform fmt to format the configuration and terraform validate to check whether the configuration is syntactically valid and internally consistent.
Then I execute terraform plan. This is one of the important steps because it shows what resources Terraform is going to create, modify, or destroy.
After reviewing the plan, I execute terraform apply to provision the infrastructure.
If I need to remove infrastructure managed by Terraform, I use terraform destroy, after reviewing its impact.
Example:
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
**Is terraform validate enough to confirm that infrastructure can be created successfully?**
No. Validate checks the Terraform configuration, but it does not guarantee that AWS credentials are valid, the AMI exists, or we have permission to create the resources.

**What is the difference between Terraform and Ansible?**
Terraform and Ansible are both automation tools, but they are mainly used for different purposes.
Terraform is primarily used for infrastructure provisioning. For example, we use it to create EC2 instances, VPCs, subnets, security groups, and EKS clusters.
Ansible is primarily used for configuration management and application deployment. For example, after creating an EC2 instance using Terraform, we can use Ansible to install Docker, configure Jenkins, or deploy an application.
In a real-time project, both tools can be used together. Terraform provisions the infrastructure, and Ansible configures the servers.

**What is a Terraform provider?**
A provider is a plugin that allows Terraform to communicate with an external platform or service.
For example, if we want to provision infrastructure in AWS, we use the AWS provider. Similarly, we have Azure, Kubernetes, Helm, and GitHub providers.
The provider acts as an interface between Terraform Core and the external platform.
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

**. What is the difference between a resource and a data source?**
A resource is used to create and manage infrastructure, whereas a data source is used to retrieve information about infrastructure that already exists.
For example, if I want to create a new VPC, I use an aws_vpc resource.
If a VPC already exists and I only need its ID to create an EC2 instance, I use an aws_vpc data source.
data "aws_vpc" "existing" {
  default = true
}

resource "aws_subnet" "my_subnet" {
  vpc_id     = data.aws_vpc.existing.id
  cidr_block = "172.31.100.0/24"
}

**What are variables in Terraform? How do you use them?**
Variables are used to make Terraform configurations dynamic and reusable.
Instead of hardcoding values directly inside resource blocks, we declare variables and pass different values depending on the environment.
For example, in Dev we might need a t3.micro instance, whereas in Production we might need a t3.medium instance.
We can define the variable in variables.tf and provide its value through terraform.tfvars or other supported input methods.

**What is the difference between variables and locals?**
Variables and locals are both used to manage values in Terraform, but their purposes are different.
Variables are inputs to a Terraform module. We use them when we want to pass values from outside the module.
Locals are used for internal calculations or to avoid repeating the same expressions multiple times within a module.
For example, we can pass the environment name through a variable and use a local value to decide the instance type based on that environment.

variable "environment" {
  type = string
}

locals {
  instance_type = {
    dev  = "t3.micro"
    qa   = "t3.small"
    prod = "t3.medium"
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = local.instance_type[var.environment]
}

**What are Terraform modules? Why do we use them?**
A module is a collection of Terraform configuration files that are grouped together to provision a particular set of infrastructure resources.
We use modules mainly for code reusability, standardization, and maintainability.
For example, in a project, instead of writing the VPC creation configuration separately for Dev, QA, and Production, we create one reusable VPC module.
Then we call that module from different environment configurations and pass environment-specific values.
This reduces code duplication and makes infrastructure management easier.

**How do you pass data between modules?**
We use input variables and output values to exchange data between modules.
For example, suppose we have a VPC module and an EC2 module.
The VPC module creates the VPC and exposes its ID through an output variable. The root module then passes that VPC ID to the EC2 or security group module.

**What is the difference between count and for_each?**
Both count and for_each are used when we need to create multiple instances of the same resource.
The main difference is how Terraform identifies each resource.
With count, Terraform identifies resources using numerical indexes, such as 0, 1, and 2.
With for_each, Terraform identifies resources using map keys or set values.
For example, if I want to create three similar EC2 instances, I can use count.
But if each EC2 instance has a different name or configuration, I prefer for_each because it provides a stable key-based identity.
One important advantage of for_each is that removing one item does not automatically shift the identities of the remaining resources, unlike count when list positions change.

**What is Terraform state file? Why is it important?**
Terraform state is a file that maintains the mapping between Terraform configuration and the actual infrastructure created in the cloud.
Whenever we create a resource using Terraform, its resource ID and other relevant attributes are recorded in the state.
For example, when Terraform creates an EC2 instance, it stores information such as the instance ID, instance type, and other resource attributes.
During the next execution, Terraform uses this state to understand which resources are already managed and what changes are required.
Without state management, Terraform would have difficulty identifying and tracking the infrastructure it manages.

**Where do you store Terraform state in your project?**
n team environments, we generally avoid storing Terraform state only on an individual developer's local machine.
We use remote state storage, such as an Amazon S3 bucket.
We configure a separate state key for each environment, for example:
terraform-state/
    dev/terraform.tfstate
    qa/terraform.tfstate
    prod/terraform.tfstate
We also enable S3 versioning and encryption to protect the state file and support recovery.
For state locking, we can use S3 native lockfiles with the use_lockfile option.
This provides centralized state management and helps prevent concurrent state modifications.

**What happens if two developers execute terraform apply simultaneously?**
If both developers are using the same remote state and state locking is enabled, only one Terraform process can acquire the lock at a time.
The first process acquires the lock and starts modifying infrastructure.
The second process cannot acquire the same lock and will receive a locking error or have to wait, depending on the operation.
Once the first operation completes and releases the lock, the second developer can retry.
This prevents simultaneous state modifications and protects state consistency.

**What happens if the Terraform state file gets deleted?**
If the state file is deleted, Terraform loses the mapping between the configuration and the existing infrastructure.
For example, suppose Terraform has already created ten EC2 instances, but the state file is accidentally deleted.
When we execute Terraform plan, Terraform may consider those instances as resources that have not been created yet and propose creating them again.
To recover, I would first check whether we have an S3 version or backup of the state file.
If available, I would restore the last valid version.
If no backup is available, I would reconstruct the state using Terraform import for the existing resources.
After recovery, I would execute Terraform plan and verify that Terraform recognizes the existing infrastructure correctly.
Important: I would never directly run terraform apply after losing the state without first recovering or reconstructing it.

**What is terraform import?**
Terraform import is used when infrastructure has already been created manually or through another tool, and we want to bring it under Terraform management.
For example, suppose someone created an EC2 instance manually through the AWS console.
Instead of deleting it and creating another instance through Terraform, we can import the existing instance into Terraform state.
First, we write the corresponding resource block, then execute:terraform import aws_instance.web i-0123456789abcdef0
After importing, I verify the resource using terraform state show and update the Terraform configuration to match the existing infrastructure.
Finally, I run terraform plan to ensure there are no unexpected changes.

**What is Terraform state locking?**
State locking is a mechanism that prevents multiple Terraform operations from modifying the same state simultaneously.
For example, if two Jenkins pipelines attempt to deploy changes to the same production infrastructure, state locking ensures that only one process can modify the state at a time.
In an AWS S3 backend, we can enable native lockfile support using use_lockfile = true.
This helps prevent state corruption caused by concurrent operations.

**What is Terraform drift? How do you handle it?**
Terraform drift occurs when someone manually changes infrastructure outside Terraform, causing the actual infrastructure to differ from the configuration.
For example, suppose Terraform created an EC2 instance with instance type t3.micro, but someone manually changed it to t3.small through the AWS console.
When I execute terraform plan, Terraform detects the difference.
If the original configuration is still correct, Terraform proposes reverting the instance type.
If the manual change is required, I update the Terraform configuration accordingly.
My approach is to identify why the drift happened, update the source of truth, and then apply the changes after reviewing the plan.

**What is the lifecycle block? Explain its important arguments.**
The lifecycle block is used to control how Terraform handles resource creation, modification, and deletion.
It has several important arguments.
- create_before_destroy: Creates a replacement before deleting the existing resource.
- prevent_destroy: Prevents Terraform from destroying the resource while this rule is present.
- ignore_changes: Ignores changes to specified resource attributes during normal reconciliation.
- replace_triggered_by: Replaces a resource when another specified managed resource or attribute changes.
For example, if we have a production database, we can use prevent_destroy to reduce the possibility of accidental deletion.
If we are replacing EC2 instances and both old and new instances can coexist, create_before_destroy can help reduce downtime.
**What is the difference between implicit and explicit dependency?**
Terraform automatically identifies dependencies when one resource references another resource's attributes. This is called an implicit dependency.
For example, if an EC2 instance references a security group's ID, Terraform automatically understands that the security group must be created first.
An explicit dependency is when we manually specify the dependency using depends_on.
We use it when Terraform cannot identify the dependency through a direct resource reference.
I generally prefer implicit dependencies because they make the configuration simpler and easier to maintain.
**How do you force Terraform to recreate a resource?**
  In modern Terraform versions, we can use the -replace option.
  terraform plan -replace="aws_instance.web"
  After reviewing the plan, we can apply it:
  terraform apply -replace="aws_instance.web"
  This tells Terraform to replace the specified resource even if it would otherwise consider it up to date.

  **Your Terraform plan shows that an EC2 instance will be destroyed and recreated, but you don't want that. What will you do?**
First, I would not execute terraform apply immediately.
I would inspect the plan and identify which attribute is causing the replacement.
Terraform sometimes replaces resources when an immutable or replacement-required attribute is changed.
I would check whether the change is intentional or accidental.
If it is accidental, I would correct the configuration.
If the replacement is required, I would check whether we can use a rolling deployment, an Auto Scaling Group, or a blue-green approach to avoid application downtime.
After making the necessary corrections, I would generate a new plan and review it again.
**Your Jenkins Terraform pipeline failed during apply. How will you troubleshoot it?**
First, I would check the Jenkins console output to identify the exact error.
I would determine whether the failure is related to AWS authentication, IAM permissions, resource configuration, API throttling, or a dependency issue.
Next, I would check whether Terraform partially created any resources and verify the remote state.
After resolving the root cause, I would run terraform plan again to identify the remaining changes.
If the plan looks correct, I would rerun the apply operation.
I would not delete the state file or destroy the entire infrastructure just because the pipeline failed.

**Someone deleted an EC2 instance manually from AWS. What will Terraform do?**
When Terraform refreshes the infrastructure information during planning, it identifies that the EC2 instance no longer exists.
Since the resource is still defined in the Terraform configuration, Terraform generally proposes creating a new EC2 instance to bring the infrastructure back to the desired state.
I would review the plan and confirm whether recreating the instance is expected before applying.
**How do you manage Dev, QA, and Production environments?**
In my approach, I prefer maintaining reusable Terraform modules and separate environment-specific configurations.
For example, we can maintain one common EC2 module and call it from Dev, QA, and Production with different instance types, AMIs, and other configuration values.
We also maintain separate state files for each environment.
For production, we use restricted IAM permissions and an approval mechanism before applying changes.
This ensures that changes made in Dev do not accidentally affect Production.

**How do you integrate Terraform with Jenkins in your project?**
We integrate Terraform with Jenkins to automate infrastructure provisioning.
Our Terraform code is maintained in Git. Whenever infrastructure changes are committed, Jenkins checks out the repository and starts the pipeline.
The pipeline executes Terraform initialization, formatting, validation, and planning.
After the plan is generated, we review the proposed changes. For Production, we have an approval step before executing Terraform apply.
We use an S3 backend for remote state management and IAM roles for AWS authentication
This approach makes infrastructure deployment repeatable, traceable, and consistent across environments.

**What are provisioners in Terraform? Why do we use them?**
Provisioners in Terraform are used to execute scripts or commands on a local machine or a remote machine after a resource is created or before it is destroyed.

Terraform is primarily designed to provision infrastructure, not configure applications or operating systems. However, in some situations, we may need to perform additional configuration tasks, such as installing software, copying files, or executing initialization scripts.

Terraform supports three main provisioner types:"
1. file provisioner: Copies files or directories from the local machine to a remote resource.
2. local-exec provisioner: Executes commands on the machine where Terraform is running.
3. resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo EC2 instance created"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  key_name = "my-key"

  connection {
    type        = "ssh"
    user        = "ec2-user"
    private_key = file("my-key.pem")
    host        = self.public_ip
  }

  provisioner "remote-exec" {
    inline = [
      "sudo yum install nginx -y",
      "sudo systemctl start nginx"
    ]
  }
}
4. remote-exec provisioner: Executes commands on the remote resource, such as an EC2 instance, over SSH or WinRM.

**What is a file provisioner?**
"The file provisioner copies files from the machine running Terraform to a remote resource.
For example, if I create an EC2 instance and need to copy a configuration file or application script to it, I can use the file provisioner."
provisioner "file" {
  source      = "app.conf"
  destination = "/tmp/app.conf"
}
It requires a connection block to connect to the remote machine.

**What happens if a provisioner fails?**
"If a creation-time provisioner fails, Terraform marks the associated resource as tainted in traditional Terraform behavior, meaning Terraform may destroy and recreate it during a subsequent apply. 
I would inspect the error, fix the issue, and review the plan before applying again.
For a destroy-time provisioner, failure can prevent the resource from being destroyed successfully."

**Why are provisioners not recommended in Terraform?**
Provisioners are not recommended because they are difficult to manage, are not fully declarative, and can make infrastructure deployments less predictable.
For example, if I need to install Docker on an EC2 instance, instead of using remote-exec, I would prefer an EC2 user-data script, an AMI with Docker preinstalled, or a configuration management tool like Ansible.
I use provisioners only when there is no better alternative."

**What are Terraform workspaces?**
Terraform workspaces allow us to manage multiple instances of Terraform state using the same configuration directory.
For example, if I have dev, QA, and staging environments with similar infrastructure, I can use workspaces to maintain separate state files while reusing the same Terraform configuration."
terraform workspace list
terraform workspace show
terraform workspace new dev
terraform workspace select dev
terraform workspace delete dev

**How do you use workspaces for multiple environments?**
"I define environment-specific values using a map and select the appropriate value based on terraform.workspace. When I switch from dev to QA, Terraform uses the QA state and the corresponding instance type."
locals {
  instance_type = {
    dev  = "t3.micro"
    qa   = "t3.small"
    prod = "t3.medium"
  }
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = local.instance_type[terraform.workspace]

  tags = {
    Name = "${terraform.workspace}-web"
  }
}

**What is the difference between workspace and separate directories?**
Workspaces are useful when environments share the same infrastructure structure and differ mainly in configuration values.
Separate directories or independent root modules are more suitable when environments have significantly different infrastructure requirements, providers, permissions, or deployment processes.
For production environments, I generally prefer separate state isolation and often separate AWS accounts. Workspaces alone should not be treated as a security boundary."

**Scenario: You are working in the dev workspace, but accidentally run Terraform apply in the production environment. How do you avoid this?**
First, I verify the active workspace using terraform workspace show before executing the apply command.
In a CI/CD pipeline, I would configure environment-specific backend settings, AWS roles, and approval gates. For production, I would use a separate AWS account and restrict deployment permissions.
I would also display the selected environment in the pipeline and require manual approval before production deployment."
**What is terraform taint?**
terraform taint was used to mark a resource as needing replacement. When Terraform performs the next apply, it plans to destroy and recreate that resource.
For example, if an EC2 instance is running but its application configuration is corrupted, I may need to recreate the instance.
However, terraform taint is deprecated in modern Terraform workflows. The recommended approach is to use the -replace option with terraform apply."
**What is the difference between taint and replace?**
Taint	                                                  Replace
Older command used to mark a resource for replacement.	Current recommended replacement approach.
Modifies state to mark the resource as tainted.       	Requests replacement during a specific plan/apply operation.
Deprecated.                                           	Recommended.
terraform taint aws_instance.web	                      "terraform apply -replace=""aws_instance.web"""
**Scenario: Your EC2 instance is running, but the application is not working properly. You want Terraform to recreate only that instance. What will you do?**
I would first identify the exact resource address and check whether the issue can be fixed without replacing the instance.
If replacement is necessary, I would run:"
terraform plan -replace="aws_instance.web"
After reviewing the plan, I would execute:"
This ensures Terraform replaces the specified instance rather than unnecessarily recreating other resources.
Before replacement, I would check whether the instance contains important data or whether the application is behind a load balancer."

**What is Terraform refresh?**
Terraform refresh means synchronizing the Terraform state file with the actual infrastructure running in the cloud.
For example, suppose an EC2 instance is managed by Terraform, but someone manually changes its instance type through the AWS Console. Terraform refresh reads the current EC2 configuration from AWS and updates the state file to reflect the actual infrastructure.
The important point is that refresh updates the state; it does not modify the actual infrastructure."

**What is the difference between terraform refresh and terraform plan?**
terraform refresh	                                          terraform plan
Historically refreshed the state from real infrastructure.	Compares configuration, state and actual infrastructure.
Updates state information.                                 	Shows proposed infrastructure changes.
Does not show a normal change plan.                        	Shows what Terraform intends to create, update or destroy.
Deprecated as a standalone command.                        	Recommended for reviewing changes.
The standalone terraform refresh command is deprecated. Use:
terraform plan -refresh-only
To review state-only changes, and:
terraform apply -refresh-only
To accept those changes into the state.

**What is the difference between normal plan and refresh-only plan?**
Normal terraform plan refreshes the state and compares the actual infrastructure with the Terraform configuration. It shows the changes required to make infrastructure match the configuration.
terraform plan -refresh-only focuses on changes detected in the real infrastructure and shows how the state would be updated to reflect them. It does not propose changes to make the infrastructure match the configuration."

**Someone manually changes the EC2 instance type from t3.micro to t3.small through the AWS Console. What happens when you run Terraform plan?**
Terraform detects the difference between the configuration and the actual infrastructure.
If my Terraform configuration still specifies t3.micro, the normal plan generally proposes changing the instance back to t3.micro, depending on the resource behavior.
If the manual change is intentional, I would update the Terraform configuration to t3.small and apply it, or use refresh-only to synchronize the state where appropriate.
I would not blindly apply the plan without understanding why the manual change happened."
**Does refresh modify the actual AWS infrastructure?**
"No. Refresh only reads the current infrastructure details from the cloud provider and updates Terraform's state information. It does not create, update, or delete AWS resources."

**What is a provider alias in Terraform?**
Provider alias allows us to configure multiple instances of the same provider with different settings.
For example, if I need to create resources in two different AWS regions, such as us-east-1 and us-west-2, I can configure two AWS provider blocks with different aliases.
Then I can specify which provider configuration should be used by each resource."
Example
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "east" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"
}

resource "aws_instance" "west" {
  provider      = aws.west
  ami           = "ami-yyyyyyyy"
  instance_type = "t3.micro"
}

**Your company has two AWS accounts, one for development and another for production. How can you manage resources in both accounts using Terraform?**
I can configure multiple AWS provider blocks with aliases and assume different IAM roles for each account.
For example, the default provider can assume the development role, while the aliased provider can assume the production role.
Then I can associate resources with the appropriate provider configuration."
provider "aws" {
  region = "us-east-1"

  assume_role {
    role_arn = "arn:aws:iam::111111111111:role/DevRole"
  }
}

provider "aws" {
  alias  = "prod"
  region = "us-east-1"

  assume_role {
    role_arn = "arn:aws:iam::222222222222:role/ProdRole"
  }
}

resource "aws_s3_bucket" "dev" {
  bucket = "company-dev-example-bucket"
}

resource "aws_s3_bucket" "prod" {
  provider = aws.prod
  bucket   = "company-prod-example-bucket"
}
In a real production setup, I would also ensure that the CI/CD pipeline uses approved IAM roles and that production access is restricted."
**How do you pass an aliased provider to a child module?**
"We use the providers argument in the module block to pass the required provider configuration to the child module."
module "network" {
  source = "./modules/network"

  providers = {
    aws = aws.west
  }
}
The child module receives the aliased parent provider as its default aws provider configuration. If the child module needs multiple configurations, I would declare the required aliases in its configuration_aliases

**What are locals in Terraform?**
"Locals allow us to define reusable expressions or calculated values inside a Terraform configuration.

They help reduce repetition and make code easier to maintain.

For example, if I need to use the same environment name, project name, or common tags across multiple resources, I can define them once using locals and reference them wherever required."
variable "environment" {
  default = "dev"
}

locals {
  project_name = "payment"
  common_tags = {
    Environment = var.environment
    Project     = local.project_name
    ManagedBy   = "Terraform"
  }
}

resource "aws_s3_bucket" "app" {
  bucket = "payment-dev-example-bucket"
  tags   = local.common_tags
}

**You are creating 10 AWS resources and need to apply the same tags to all resources. How will you implement this?**
locals {
  common_tags = {
    Project     = "Ecommerce"
    Environment = "Dev"
    Owner       = "DevOps"
  }
}

resource "aws_instance" "app" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"
  tags          = local.common_tags
}

resource "aws_s3_bucket" "data" {
  bucket = "ecommerce-dev-example-data"
  tags   = local.common_tags
}

**Can locals reference variables and other locals?**
es. Locals can reference input variables, data sources, resources and other locals. This helps us create calculated values and reuse them throughout the configuration."

Example:
variable "environment" {
  default = "dev"
}

locals {
  project     = "ecommerce"
  bucket_name = "${local.project}-${var.environment}-data"
}

**What are dynamic blocks in Terraform?**
Dynamic blocks are used to generate repeated nested configuration blocks dynamically based on a collection such as a list or map.

For example, when creating an AWS security group, we may need multiple ingress rules. Instead of manually writing separate ingress blocks, we can use a dynamic block and generate them from a variable.

This makes Terraform code reusable and reduces duplication."
variable "ingress_rules" {
  default = [
    {
      port        = 22
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    },
    {
      port        = 80
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    },
    {
      port        = 443
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    }
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
}

**What is the difference between dynamic blocks and for_each?**
for_each is used to create multiple resource or module instances, whereas dynamic blocks are used to generate repeated nested blocks inside a resource, data source, provider or provisioner configuration where supported.

For example, I use for_each to create multiple EC2 instances and a dynamic block to generate multiple security group ingress rules."
for_each	                                      Dynamic block
Creates multiple resource or module instances.	Generates repeated nested blocks.
Works at resource/module level.                	Works inside a supported configuration block.
Creates separate Terraform resource addresses.	Does not create separate Terraform resource addresses for each nested block.
Example: multiple EC2 instances.               	Example: multiple ingress rules.

**Your application needs different inbound ports for dev, QA and production. How would you manage security group rules?**
"I would define the ingress rules as environment-specific input variables or maps and use a dynamic block to generate the security group rules.
This way, I can reuse the same security group module and pass different rule collections for different environments.
I would also ensure that the allowed CIDR ranges are restricted according to the environment's security requirements rather than opening all ports to the internet."
**Can dynamic blocks be nested?**
"Yes. Dynamic blocks can be nested when the provider schema supports nested blocks. For example, a resource may contain multiple parent configuration blocks, and each parent may contain multiple child blocks.
However, I would keep the configuration readable and avoid unnecessary nesting because it can make Terraform code difficult to understand and debug."
**Where does Terraform store workspace state files?**
For the local backend, Terraform stores the default workspace state in terraform.tfstate. For named workspaces, it stores state under the terraform.tfstate.d directory.
For a remote backend such as S3, Terraform maintains separate state for each workspace according to the backend's workspace key convention."
Example local structure:
terraform-project/
├── main.tf
├── variables.tf
├── terraform.tfstate
└── terraform.tfstate.d/
    ├── dev/
    │   └── terraform.tfstate
    └── prod/
        └── terraform.tfstate

**Can you delete a workspace?**
Yes. We can delete a workspace using terraform workspace delete dev.
However, Terraform does not allow deleting the currently selected workspace or deleting a workspace that still manages resources. I would first select another workspace and safely destroy or migrate the resources before deleting the workspace."
terraform workspace select default
terraform workspace delete dev

**What happens if you switch workspaces?**
When I switch workspaces, Terraform starts using the state associated with the selected workspace. The configuration files remain the same, but the state and potentially the variable values used for that environment can differ.
I always verify the active workspace before planning or applying changes."
terraform workspace show
terraform workspace select qa
terraform plan

**You created an EC2 instance using Terraform, but the remote-exec provisioner failed because SSH connection was refused. What will you do?**
First, I would check whether the EC2 instance is fully initialized and whether the SSH service is running.
Then I would verify:
1. The security group allows SSH from the Terraform execution machine.
2. The correct private key is configured.
3. The correct username is used, such as ec2-user for Amazon Linux.
4. The instance has a reachable IP address and network route.
5. The provisioner connection settings are correct.
I would fix the connectivity issue and review the Terraform plan before retrying. I would also consider moving the setup logic to user data or an Ansible configuration management process.

**What is the difference between a dynamic block and a module?**
"A dynamic block generates repeated nested configuration inside an existing resource. A module is a collection of Terraform configuration files that can be reused to manage infrastructure components.
For example, I use a dynamic block to create multiple security group ingress rules, but I use a module to create a reusable VPC or EKS infrastructure setup.
