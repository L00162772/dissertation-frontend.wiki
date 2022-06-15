# Deployment Process
This page will examine the process of getting the required infrastructure setup in AWS in order to deploy the codebase

- [Setup](#setup)
  * [Terraform Cloud](#terraform-cloud)
  * [GitHub](#github)
-

## Setup
### Terraform Cloud
Terraform Cloud is used for deploying code and infrastructure. The Terraform Cloud keeps track of theTFState file and also provides a way to destroy infrastructure. See this [page](https://learn.hashicorp.com/tutorials/terraform/github-actions) for the official documentation on perfroming this setup or just follow the project specific settings below
1. Navigate to [the Terraform Cloud New Account page](https://app.terraform.io/signup/account) to setup an account with astudent number
2. When you login to Terraform Cloud - select Start from Scratch
3. Create an organization called dissertation- its important that the organization name is this as it is preconfigured in the terraform files
4. For Choose Workflow, select API-driven Workflow
5. For Workspace name, enter dissertation-frontendend its important that the workspace name is this as it is preconfigured in the terraform files
6. In the workspace, select the dropdown option for Variables
7. Under Environment Variables, add 2 environment variables  AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY. For the value, make sure these reference the values you obtained from the AWS console when setting up your account. Also prior to saving the variable, select the sensitive option
8. In order to call Terraform Cloud from GitHub, we need an API Token. Select the user icon in the top right hand corner of the screen and User Settings
9. Select tokens and then Create an API Token. Provide a descriptive name and then hit Create. Save this token as it will be needed in GitHub

### GitHub
1. In GitHub, we need to setup some environment variables. Navigate to the repository Settings and then Secrets
2. Add secrets named AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY, again ensure these are the same values you retrieved when setting up your account
3. Also add a secret named TF_API_TOKEN - this should be the value you retrieved from Terraform Cloud for the API Token
4. We also need to setup a Personal Access Token. We use [this github action](https://github.com/peter-evans/repository-dispatch) to trigger different workflow files based on events. In order to use this, we need to create a Personal Access Token. Navigate to your profile (top right hand corner of the screen) --> Settings --> Developer Settings --> Personal Access Tokens --> Generate New Token --> Provide any name you wish --> Select all checkboxes under repo and admin:repo_hook and hit the button to generate the token. Copy this token as this is the only time this token will be visible to you
5. Now we need to add this token as a repository secret. Navigate to the repository Settings and then Secrets. Add a secret named REPO_ACCESS_TOKEN and copy in the Personal Access Token that you just created
#### Manual Approval
In order to ensure that infrastructure is not deployed to your account when you merge into your fork, we use a new feature called GitHub Environments.
This ensures that prior to creating the terraform infrastructure and destroying it - we must manually approve the steps
1. In GitHub, Navigate to Settings and then Environments
2. Click New Environment and call it dissertation-frontend, click Configure Environment - It is important the name is dissertation-frontend as this is referenced in the GitHub actions files
3. Select the checkbox for Required Reviewers and search based on your username / L number. This will setup the manual approval step

