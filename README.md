# Automated Web Application Deployment using Jenkins CI/CD and Terraform on AWS

**Student:** Rutuja Waghchoure  
**PRN:** 202301070180  
**AWS Region:** Asia Pacific (Sydney) - `ap-southeast-2`

## Project Overview

This project demonstrates a basic CI/CD workflow using Jenkins. Jenkins checks out the source code, builds the static website, validates the generated HTML file, and deploys it to an Nginx web server. Terraform provisions an Amazon S3 bucket with versioning enabled.

## Repository Structure

```text
jenkins_terraform/
├── Jenkinsfile
├── index.html
├── README.md
└── terraform/
    └── main.tf
```

## Technologies Used

- Jenkins for continuous integration and deployment
- GitHub for source-code management
- Terraform for infrastructure as code
- AWS S3 for artifact storage
- Nginx for hosting the static webpage
- Linux shell commands for build and deployment steps

## Jenkins Pipeline Setup

1. Install Jenkins, Git, Java, and Nginx on an Ubuntu EC2 instance.
2. Ensure the Jenkins agent that runs this job is the same machine that hosts Nginx, because the Deploy stage writes to the local `/var/www/html` directory.
3. Give the Jenkins service account only the required permission to install the webpage and reload Nginx. Do not grant unrestricted passwordless sudo.
4. In Jenkins, create a Pipeline job named **WebApp-CI-CD**.
5. Select **Pipeline script from SCM**, choose **Git**, and enter this repository URL:
   `https://github.com/rutuja142/jenkins_terraform.git`
6. Set the branch to `*/main` and script path to `Jenkinsfile`.
7. Save and select **Build Now**.

### Pipeline Stages

| Stage | Purpose |
|---|---|
| Checkout | Retrieves the source code from GitHub |
| Build | Checks and copies `index.html` into the build directory |
| Test | Confirms the generated file is non-empty and contains the expected success message |
| Deploy | Copies the page to Nginx web root and reloads Nginx |

After a successful build, open the public IP or DNS name of the EC2 web server in a browser. Configure the EC2 security group to allow HTTP traffic on port 80. Restrict SSH access to your own IP.

## Terraform Setup

Terraform configuration is in `terraform/main.tf`. It creates an S3 bucket with a generated unique suffix and enables bucket versioning.

### Prerequisites

- Terraform CLI (version 1.5 or later)
- AWS CLI or an attached IAM role with permissions to create and manage the S3 bucket and its versioning configuration
- AWS credentials configured securely

**Security:** Prefer an IAM role attached to the EC2 instance. Never put AWS access keys, secret keys, passwords, or private keys in this repository.

### Commands

Run these commands from the repository root:

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply
terraform output
```

Review the plan before applying. Terraform may create billable AWS resources. When you no longer need the bucket, remove it only after handling any objects stored in it, then run:

```bash
terraform destroy
```

## Verification and Evidence

Capture your own screenshots after running the project:

1. EC2 instance details and security group
2. Jenkins dashboard
3. Jenkins job named WebApp-CI-CD
4. Pipeline stage view showing all stages
5. Console output ending with `Finished: SUCCESS`
6. Deployed webpage in the browser
7. Terraform init/plan/apply output
8. S3 bucket showing versioning as Enabled
9. GitHub repository file list

## Important Notes

- This repository contains the project configuration; it does not prove that an AWS deployment or Jenkins build has already run.
- Add only genuine screenshots and outputs from your own execution to your project report.
- Do not commit Terraform state files, credentials, SSH keys, or other secrets.
- The S3 bucket name is generated with a random suffix to reduce naming conflicts.
