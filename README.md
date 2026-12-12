# Ansible Tower / Automation Platform Lab

> **This repository is archived.** The lab now lives in [`aws-tf-ec2-labs/ansible-tower`](https://github.com/hf-monteiro/aws-tf-ec2-labs/tree/main/ansible-tower), together with the other EC2 labs and one shared set of modules.

[![CI](https://github.com/hf-monteiro/aws-tf-ansible-tower/actions/workflows/ci.yml/badge.svg)](https://github.com/hf-monteiro/aws-tf-ansible-tower/actions/workflows/ci.yml)

Terraform templates for deploying an Ansible Tower (Red Hat Automation Platform) lab environment on AWS EC2, with a security group and a user data script that installs the Automation Platform setup bundle. Includes example playbooks for domain join and PowerShell execution.

## Architecture

```mermaid
flowchart TD
    subgraph VPC["VPC (172.31.0.0/16)"]
        subgraph SG["Security Group"]
            EC2["EC2 Instance\nAnsible Tower\n(user_data bootstrap)"]
        end
        VPCHOSTS["Hosts inside the VPC\n(browser / CLI)"]
    end

    OPS["Operator"] -- "port 22\nSSH (0.0.0.0/0, lab only)" --> EC2
    VPCHOSTS -- "all traffic\nincl. 443 Tower UI" --> EC2
    BUNDLE["Setup bundle\n(S3 download URL)"] -- "user_data\nwget + setup.sh" --> EC2

    EC2 -- "WinRM / SSH" --> TARGETS["Managed Hosts\n(Windows / Linux)"]

    subgraph "Ansible Tower Components"
        PRJ["Project\n(playbook source)"]
        INV["Inventory\n(host definitions)"]
        TPL["Job Template\n(playbook + credentials)"]
        CRED["Credentials\n(SSH / WinRM / AWS)"]
    end

    EC2 --- PRJ & INV & TPL & CRED
```

The security group allows SSH from anywhere and all traffic from `172.31.0.0/16` (the default VPC range), so the Tower UI on port 443 is reachable only from inside the VPC. Restrict the SSH rule before using this outside a lab.

The stack also launches a second instance, `<name>-network-interface`, attached to a separately created network interface.

## Repository Structure

```
├── ansible-tower/
│   ├── main.tf           # Security group + EC2 instances
│   ├── user_data.tpl     # Bootstrap script (installs Ansible Automation Platform)
│   ├── variables.tf      # Input variables
│   ├── outputs.tf        # Output values
│   └── versions.tf       # Terraform and provider versions
├── modules/
│   ├── ec2_instance/      # EC2 module
│   └── sg_security_group/ # Security group module
└── playbook-examples/
    ├── join_domain.yml          # Example: join Windows host to AD domain
    └── powershell_execution.yml # Example: run PowerShell on Windows hosts
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5 or later
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured with a `default` profile
- Existing VPC with at least one subnet
- A self-owned RHEL AMI (the AMI lookup filters on `owners = ["self"]`)
- The Ansible Automation Platform setup bundle uploaded somewhere the instance can download it; update the URL in `user_data.tpl`
- Red Hat account with an Ansible Automation Platform subscription (for activation)

## Variables to Update

All variables have placeholder defaults in `ansible-tower/variables.tf`.

| Variable | Description |
|----------|-------------|
| `vpc_id` | Target VPC ID |
| `subnet_id` | Subnet ID for EC2 placement |
| `availability_zone` | Availability zone of that subnet |
| `image_id` | AMI ID (self-owned RHEL AMI) |
| `key_name` | EC2 key pair name |
| `instance_type` | Instance type (default `t3.large`) |
| `name` | Name tag for the instance and security group |
| `region` | AWS region |

## Usage

```shell
cd ansible-tower
terraform init
terraform plan
terraform apply
```

`user_data.tpl` downloads and runs the setup bundle on first boot. It generates the admin and PostgreSQL passwords with `openssl rand` and writes them into the bundle's `inventory` file on the instance; SSH in to read the admin password. For shared environments, inject secrets from SSM Parameter Store or Secrets Manager instead.

After setup finishes, open `https://<EC2_PRIVATE_IP>` from inside the VPC, log in as `admin`, and activate with your Red Hat account.

## Setting Up Ansible Tower

1. **Project**: configure the playbook repository path and SCM credentials. Put the playbooks you want to run in the path the project points to; examples are in `playbook-examples/`.
2. **Inventory**: add hosts by DNS name or IP address.
3. **Credentials**: add SSH, WinRM, or AWS credentials.
4. **Job Template**: link the project, inventory, credentials, and playbook.
5. **Run**: click the rocket icon to launch the job template.

The example playbooks take variables such as `hostname`, `domain`, `domainuser` and `userpass`; set them as extra variables on the job template.

## License

Released under the [MIT License](LICENSE). The modules `modules/ec2_instance` and `modules/sg_security_group` are adapted from [terraform-aws-modules](https://github.com/terraform-aws-modules) and remain under the Apache License 2.0; see the `LICENSE` file in each module folder.
