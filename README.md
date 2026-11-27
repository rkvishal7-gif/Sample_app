# Sample App: CI/CD on AWS

A simple web page deployed automatically to an EC2 instance using AWS CodeDeploy and CodePipeline.

## Architecture
Source (S3 / GitHub) -> CodePipeline -> CodeDeploy -> EC2 (Apache httpd)

## Tools used
- AWS EC2, VPC (public and private subnets), NAT gateway
- AWS S3, CodeDeploy, CodePipeline
- Amazon Linux 2023, Git, GitHub

## Project files
- `appspec.yml`: tells CodeDeploy how to deploy
- `scripts/httpd_install.sh`: installs Apache
- `scripts/httpd_start.sh`: starts Apache
- `scripts/httpd_stop.sh`: stops Apache
- `index.html`: the web page that is deployed

## What I learned
- Deploying to a private-subnet instance through a NAT gateway
- Debugging failed deployments from the CodeDeploy log output
- Pushing a project to GitHub with Git
