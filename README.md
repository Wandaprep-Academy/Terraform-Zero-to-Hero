# Terraform Training Guide

---

## Table of Contents

1. [What is Terraform?](#1-what-is-terraform)
2. [Terraform Commands](#2-terraform-commands)
3. [Providers](#3-providers)
4. [Variables with Default Values](#4-variables-with-default-values)
5. [Variables with tfvars](#5-variables-with-tfvars)
6. [Variables with Multiple tfvars](#6-variables-with-multiple-tfvars)
7. [Variables Advanced](#7-variables-advanced)
8. [Variables with Count](#8-variables-with-count)
9. [Local Variables](#9-local-variables)
10. [Terraform Functions & Outputs](#10-terraform-functions--outputs)
11. [Modules](#11-modules)

---

## 1. What is Terraform?

Terraform is an open-source **Infrastructure as Code (IaC)** tool created by HashiCorp.
It allows you to define, provision, and manage cloud infrastructure using a simple
human-readable configuration language called **HCL (HashiCorp Configuration Language)**.

### Why use Terraform?

| Problem Without Terraform         | Solution With Terraform                        |
|-----------------------------------|------------------------------------------------|
| Clicking around the AWS Console   | Write code once, apply many times              |
| Hard to reproduce environments    | Same code = same infrastructure every time     |
| No history of infrastructure changes | Code lives in Git — full history & rollback |
| Manual errors                     | Automated, consistent deployments              |

### How Terraform Works — The 3 Stage

```
Write (.tf files)  →  Plan (preview changes)  →  Apply (create real infrastructure)
```

1. **Write** — You write `.tf` files describing what you want (e.g. an EC2 instance)
2. **Plan** — Terraform compares your code to the real world and shows what will change
3. **Apply** — Terraform talks to AWS (or another cloud) and makes it happen

### Key Concepts

- **State File (`terraform.tfstate`)** — Terraform saves a record of all resources it manages
  in a state file. This is how Terraform knows what already exists vs. what needs to change.
- **Provider** — A plugin that lets Terraform talk to a specific platform (AWS, Azure, GCP, etc.)
- **Resource** — A single piece of infrastructure (EC2 instance, S3 bucket, VPC, etc.)

---

## 2. Terraform Commands

These are the commands you will use every day. Always run them in the folder
that contains your `.tf` files.

### `terraform init`

```bash
terraform init
```

**What it does:** Initializes your Terraform project. This is ALWAYS the first command you run.
- Downloads the required **provider plugins** (e.g. the AWS provider)
- Creates the `.terraform/` folder and `.terraform.lock.hcl` file
- Must be re-run if you add a new provider or module

**When to use:** Once at the start of every new project, or after adding new providers/modules.

---

### `terraform plan`

```bash
terraform plan
```

**What it does:** Previews what Terraform WILL do before actually doing it. Nothing is created yet.
- Shows resources to be **created** (`+`)
- Shows resources to be **destroyed** (`-`)
- Shows resources to be **changed** (`~`)

**When to use:** Always run this before `apply` to review changes and catch mistakes.

```bash
# Save the plan to a file (best practice in production)
terraform plan -out=myplan.tfplan
```

---

### `terraform apply`

```bash
terraform apply
```

**What it does:** Executes the changes shown in the plan and creates/updates/destroys real infrastructure.
- Will prompt you to type `yes` to confirm
- Updates the `terraform.tfstate` file after completion

```bash
# Skip the yes/no prompt (use with caution in automation/CI-CD)
terraform apply -auto-approve

# Apply a saved plan file (no prompt needed)
terraform apply myplan.tfplan
```

**When to use:** After reviewing the plan and you are ready to create/change infrastructure.

---

### `terraform destroy`

```bash
terraform destroy
```

**What it does:** Destroys ALL resources managed by Terraform in the current folder.
- Will prompt you to type `yes` to confirm
- Useful for cleaning up test environments to avoid AWS costs

```bash
# Skip the prompt
terraform destroy -auto-approve
```

**When to use:** When you want to tear down your infrastructure (e.g. after a training session).

---

### `terraform validate`

```bash
terraform validate
```

**What it does:** Checks your `.tf` files for syntax errors and configuration mistakes.
Does NOT connect to AWS — it only checks your code locally.

**When to use:** After writing or editing `.tf` files to catch errors early.

---

### `terraform fmt`

```bash
terraform fmt
```

**What it does:** Automatically formats your `.tf` files to follow the standard Terraform style.
Fixes indentation, spacing, and alignment.

**When to use:** Before committing code to Git, to keep formatting consistent.

---

### `terraform show`

```bash
terraform show
```

**What it does:** Displays the current state of your infrastructure in a readable format.
Reads from `terraform.tfstate`.

---

### `terraform output`

```bash
terraform output
```

**What it does:** Displays the values of all `output` blocks defined in your configuration.
Useful for retrieving resource attributes like IP addresses after `apply`.

---

### `terraform state list`

```bash
terraform state list
```

**What it does:** Lists all resources currently tracked in the Terraform state file.

---

### Command Order Summary

```
terraform init      ← always first
terraform validate  ← check for errors
terraform fmt       ← format code
terraform plan      ← preview changes
terraform apply     ← create infrastructure
terraform destroy   ← tear down infrastructure
```

---

## 3. Providers

A **provider** is a plugin that allows Terraform to communicate with a specific platform or service.
Without a provider, Terraform has no way to talk to AWS, Azure, GCP, etc.

### How a Provider Works

```
Your .tf Code  →  Terraform Provider Plugin  →  AWS API  →  Real Infrastructure
```

### Basic Provider Configuration

```hcl
provider "aws" {
  region = "us-east-1"
}
```

### Provider with Named Profile

```hcl
# folder: 2-Using Profile/ec2.tf
provider "aws" {
  region  = "us-east-1"
  profile = "default"   # reads credentials from ~/.aws/credentials
}
```

The `profile` argument tells Terraform which credentials profile to use from your local
`~/.aws/credentials` file. This is the file created when you run `aws configure`.

### Separating Provider into Its Own File

As your project grows, it is best practice to keep provider config in a separate file.

```
3-Separate the blocks into files/
├── provider.tf   ← provider block lives here
└── ec2.tf        ← resource blocks live here
```

**provider.tf**
```hcl
provider "aws" {
  region  = "us-east-1"
  profile = "default"
}
```

**ec2.tf**
```hcl
resource "aws_instance" "test" {
  ami           = "ami-08f44e8eca9095668"
  instance_type = "t2.micro"
}
```

Terraform automatically reads ALL `.tf` files in the same folder, so splitting into multiple files
has no impact on how things work — it is purely for organization.

### Multiple Providers

You can use more than one provider in a single project (e.g. deploy to two AWS regions).

```hcl
# folder: 22-Multiple Providers/main.tf
provider "aws" {
  alias  = "us_east"
  region = "us-east-1"
}

provider "aws" {
  alias  = "us_west"
  region = "us-west-2"
}

resource "aws_instance" "east_server" {
  provider      = aws.us_east
  ami           = "ami-XXXXXXXXX"
  instance_type = "t2.micro"
}
```

---

## 4. Variables with Default Values

Hard-coding values like AMI IDs or instance types directly in your resource blocks is bad practice
because you have to change the code in multiple places. Variables solve this problem.

### Variable Block Syntax

```hcl
variable "variable_name" {
  default     = "some_value"   # optional default value
  type        = string         # optional type constraint
  description = "What this variable is for"  # optional description
}
```

### How to Reference a Variable

```hcl
var.variable_name
```

### Example

```hcl
# folder: 4-Variables with Default Values/

# variables.tf
variable "ami_id" {
  default = "ami-08f44e8eca9095668"
}

variable "instance_type" {
  default = "t2.micro"
}

variable "ec2_name_tag" {
  default = "MyInstance"
}

# ec2.tf
resource "aws_instance" "test" {
  ami           = var.ami_id         # references the variable
  instance_type = var.instance_type  # references the variable
  tags = {
    Name = var.ec2_name_tag
  }
}
```

**Benefit:** Change the value once in `variables.tf` and it updates everywhere it is used.

---

## 5. Variables with tfvars

With default values, you still have to edit `variables.tf` to change values.
`.tfvars` files let you store the actual values in a **separate file**, keeping your
variable declarations clean and allowing different value files for different environments.

### File Structure

```
5-Variables with tfvars/
├── variables/
│   └── values.tfvars   ← actual values live here
├── variables.tf        ← variable declarations (no defaults)
├── provider.tf
└── ec2.tf
```

### variables.tf — Declare variables WITHOUT defaults

```hcl
variable "ami_id" {}
variable "instance_type" {}
variable "ec2_name_tag" {}
```

### values.tfvars — Provide the actual values

```hcl
ami_id        = "ami-098e42ae54c764c35"
instance_type = "t2.micro"
ec2_name_tag  = "variablestestec2"
```

### How to Apply with a tfvars file

```bash
terraform apply -var-file="variables/values.tfvars"
```

**Why is this better?**
- Your `variables.tf` stays clean with no hardcoded values
- You can have separate `.tfvars` files for dev, test, and prod environments
- Sensitive values (like account IDs) are separated from code

---

## 6. Variables with Multiple tfvars

This is the real-world pattern. You have ONE set of Terraform code and MULTIPLE
`.tfvars` files — one per environment. You choose which file to use at runtime.

### File Structure

```
6-Variables with multiple tfvars/
├── variables/
│   ├── dev.tfvars
│   ├── test.tfvars
│   └── prod.tfvars
├── variables.tf
├── provider.tf
└── ec2.tf
```

### Environment-specific tfvars

```hcl
# dev.tfvars
instance_type = "t2.micro"
ec2_name_tag  = "dev-server"

# prod.tfvars
instance_type = "t2.large"
ec2_name_tag  = "prod-server"
```

### How to Deploy to a Specific Environment

```bash
# Deploy to dev
terraform apply -var-file="variables/dev.tfvars"

# Deploy to test
terraform apply -var-file="variables/test.tfvars"

# Deploy to prod
terraform apply -var-file="variables/prod.tfvars"
```

**Same code. Different environments. No code changes needed.**

---

## 7. Variables Advanced

Advanced variables use **lists** and **maps** to store multiple values in a single variable,
allowing one variable to hold data for many resources.

### List Variable

A list is an ordered collection of values accessed by **index (0, 1, 2...)**

```hcl
variable "instance_type" {
  type    = list(string)
  default = ["t2.medium", "t2.micro"]
  #              0            1
}

# Access by index:
var.instance_type[0]  # → "t2.medium"
var.instance_type[1]  # → "t2.micro"
```

### Map Variable

A map is a collection of key/value pairs accessed by **key name**

```hcl
variable "ami_ids" {
  default = {
    linux  = "ami-XXXXXXXXX"
    ubuntu = "ami-XXXXXXXXX"
  }
}

# Access by key:
var.ami_ids["linux"]   # → "ami-XXXXXXXXX"
var.ami_ids["ubuntu"]  # → "ami-XXXXXXXXX"
```

### Real-world Use Case — Region-based AMI Map

```hcl
variable "ami" {
  type = map
  default = {
    "us-east-1" = "ami-XXXXXXXXXXXX"
    "us-west-2" = "ami-XXXXXXXXXXXX"
    "ap-south-1" = "ami-XXXXXXXXXXXX"
  }
}

# Automatically pick the right AMI based on the current region
resource "aws_instance" "web" {
  ami           = var.ami[var.region]
  instance_type = "t2.micro"
}
```

---

## 8. Variables with Count

The `count` meta-argument lets you create **multiple identical (or similar) resources**
from a single resource block — no copy/paste required.

### How Count Works

```hcl
resource "aws_instance" "test" {
  count = 3   # creates 3 EC2 instances
  ami           = "ami-XXXXXXXXX"
  instance_type = "t2.micro"
}
```

### count.index

When using `count`, Terraform gives you `count.index` — the current loop iteration number (starts at 0).
Use it to pick different values from a list for each resource.

```hcl
# folder: 8-Variables with Count/

# variables.tf
variable "ec2_name_tag" {
  default = ["name1", "name2", "name3"]
}

variable "instance_type" {
  default = ["t2.micro", "t2.medium", "t2.nano"]
  #              0           1            2
}

variable "ami_ids" {
  default = {
    0 = "ami-00f7e5c52c0f43726"
    1 = "ami-0892d3c7ee96c0bf7"
    2 = "ami-0892d3c7ee96c0bf7"
  }
}

# ec2.tf
resource "aws_instance" "test" {
  count = length(var.ec2_name_tag)  # length() counts items in the list → 3

  ami           = var.ami_ids[count.index]       # picks ami_ids[0], [1], [2]
  instance_type = var.instance_type[count.index] # picks instance_type[0], [1], [2]

  tags = {
    Name = var.ec2_name_tag[count.index]         # picks name1, name2, name3
  }
}
```

**Result:** 3 EC2 instances are created, each with a different name, type, and AMI.

### length() Function

`length(var.ec2_name_tag)` automatically counts how many items are in the list.
This means if you add a 4th item to the list, Terraform automatically creates a 4th instance
without you needing to change the `count` value manually.

---

## 9. Local Variables

Local variables (`locals`) are like **internal constants** in your Terraform code.
Unlike input variables, locals cannot be overridden from outside — they are computed
values used internally within a module or configuration.

### When to Use Locals

- To avoid repeating the same expression multiple times
- To build complex values from multiple inputs
- To share common tags across many resources

### Syntax

```hcl
locals {
  name  = "value"
  name2 = "another_value"
}

# Reference with: local.name (not var.name)
```

### Example — Shared Tags

```hcl
# folder: 10-Local Variables/main.tf

locals {
  common_tags = {
    Owner = "DevOps Team"
    time  = formatdate("DD MMM YYYY hh:mm ZZZ", timestamp())
  }
}

resource "aws_instance" "test1" {
  ami           = "ami-XXXXXXXXXXXX"
  instance_type = "t2.micro"
  tags = merge(local.common_tags, { Name = "Server1" })
  # merge() combines two maps into one
}

resource "aws_instance" "test2" {
  ami           = "ami-XXXXXXXXXXXX"
  instance_type = "t2.micro"
  tags = merge(local.common_tags, { Name = "Server2" })
}
```

Both instances automatically get the `Owner` and `time` tags from locals, plus their own `Name` tag.
Change `common_tags` once and it updates everywhere.

---

## 10. Terraform Functions & Outputs

### Built-in Functions

Terraform has many built-in functions to transform and manipulate values.

| Function | What it does | Example |
|---|---|---|
| `length(list)` | Count items in a list | `length(["a","b","c"])` → `3` |
| `formatdate(format, time)` | Format a timestamp | `formatdate("DD MMM YYYY", timestamp())` |
| `timestamp()` | Current UTC time | `"2024-01-15T10:30:00Z"` |
| `merge(map1, map2)` | Combine two maps | `merge({a="1"},{b="2"})` → `{a="1",b="2"}` |
| `upper(string)` | Uppercase a string | `upper("hello")` → `"HELLO"` |
| `lower(string)` | Lowercase a string | `lower("HELLO")` → `"hello"` |
| `toset(list)` | Convert list to set | Used with `for_each` |
| `lookup(map, key)` | Get value from map | `lookup(var.ami_ids, "linux")` |

### Example — formatdate and timestamp

```hcl
# folder: 11-Terraform Functions & Outputs/main.tf

locals {
  time = formatdate("DD MMM YYYY hh:mm ZZZ", timestamp())
  # timestamp() returns current time in RFC3339 format
  # formatdate() converts it to a human-readable format
  # Result example: "15 Jan 2024 10:30 UTC"
}

resource "aws_instance" "myec2" {
  ami           = "ami-XXXXXXXXXXXX"
  instance_type = "t2.micro"
  tags = {
    date_created = local.time  # tag the instance with creation time
  }
}
```

---

### Output Blocks

Outputs allow you to **display values after `terraform apply`** — like IP addresses,
DNS names, or resource IDs. They are also used to pass values between modules.

### Syntax

```hcl
output "output_name" {
  value       = <expression>
  description = "What this output represents"  # optional
}
```

### Example

```hcl
output "timestamp" {
  value = timestamp()
}

output "formatted_timestamp" {
  value = formatdate("DD MMM YYYY hh:mm ZZZ", timestamp())
}
```

After `terraform apply`, Terraform will print:

```
Outputs:

formatted_timestamp = "15 Jan 2024 10:30 UTC"
timestamp = "2024-01-15T10:30:00Z"
```

### Real-world Outputs — EC2 IP Addresses

```hcl
output "public_ip" {
  value       = aws_instance.web.public_ip
  description = "The public IP address of the EC2 instance"
}

output "public_dns" {
  value       = aws_instance.web.public_dns
}
```

Run `terraform output` at any time to see these values again without re-running apply.

---

## 11. Modules

Modules are **reusable packages of Terraform code**. Instead of writing the same EC2
resource block in every project, you write it once as a module and call it from anywhere.

Think of a module like a **function in programming** — define it once, call it many times
with different inputs.

### Why Use Modules?

| Without Modules | With Modules |
|---|---|
| Copy/paste the same code across projects | Write once, reuse everywhere |
| Change a tag? Update 10 files | Change in one place, all projects benefit |
| Hard to enforce standards | Module enforces consistent configuration |

### Module Structure

```
20-Modules/
├── modules/              ← reusable modules (shared library)
│   ├── ec2/
│   │   ├── main.tf       ← resource definition
│   │   ├── variables.tf  ← inputs the module accepts
│   │   └── output.tf     ← values the module exposes
│   └── s3/
│       ├── main.tf
│       ├── variables.tf
│       └── output.tf
└── project-1/            ← a project that USES the modules
    ├── main.tf           ← calls the modules
    └── variables.tf
```

### Inside a Module — EC2 Module

**modules/ec2/variables.tf** — What inputs does the module accept?
```hcl
variable "ami_id" {}
variable "instance_type" {}
variable "ec2_name" {}
```

**modules/ec2/main.tf** — What does the module create?
```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
  tags = {
    Name = var.ec2_name
  }
}
```

**modules/ec2/output.tf** — What values does the module expose?
```hcl
output "publicip" {
  value = aws_instance.web.public_ip
}
output "privateip" {
  value = aws_instance.web.private_ip
}
```

### Calling a Module from a Project

**project-1/main.tf**
```hcl
# Call the EC2 module
module "mytest" {
  source        = "../modules/ec2"   # path to the module folder

  # Pass values INTO the module (matches module's variable names)
  ami_id        = var.ami_id
  ec2_name      = var.ec2_name
  instance_type = var.instance_type
}

# Call the S3 module
module "mys3" {
  source      = "../modules/s3"
  bucket_name = var.bucket_name
}

provider "aws" {
  region = var.region
}
```

### How to Reference a Module's Output

```hcl
# After calling a module, access its outputs like this:
output "ec2_public_ip" {
  value = module.mytest.publicip   # module.<module_name>.<output_name>
}
```

### Module Key Rules

1. Every module MUST have a `source` argument pointing to the module's folder
2. You pass data INTO a module through variables
3. You get data OUT of a module through outputs
4. Run `terraform init` again after adding a new module (Terraform needs to register it)

---

## Quick Reference Card

```
# Workflow
terraform init       → Download providers & modules
terraform validate   → Check code for errors
terraform fmt        → Auto-format code
terraform plan       → Preview changes
terraform apply      → Create infrastructure
terraform destroy    → Delete infrastructure

# Apply with specific tfvars file
terraform apply -var-file="variables/dev.tfvars"

# Apply without confirmation prompt
terraform apply -auto-approve

# See current outputs
terraform output

# List all resources in state
terraform state list
```

---

*This guide corresponds to the hands-on exercises in this Terraform training folder.*
*Each numbered folder maps to a section in this document.*
