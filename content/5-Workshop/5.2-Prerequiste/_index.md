---
title: "Prerequisites"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

In this section, we will start with the most critical prerequisite: **configuring permissions (Permissions & Policies) for your IAM User (Dev) account**, followed by selecting the right AWS Console Region, setting up cost alerts (AWS Budgets), preparing local tools and your GitHub fork, and configuring GitHub Actions secrets.

---

## Step 1: Configure Permissions (Permissions & Policies) for Your IAM User (Dev)

Before creating any budget alerts or provisioning AWS services, the **IAM User (Dev)** account you use for this workshop needs sufficient permissions across the service groups used by **Project F**:

| Service Group | Purpose |
|---|---|
| **Networking & Database (`VPC`, `RDS`)** | Create a virtual private cloud (VPC), split Public/Private Subnets, attach an S3 Gateway Endpoint, and provision a PostgreSQL database on Amazon RDS. |
| **Containers & Load Balancing (`ECR`, `ECS`, `ALB`)** | Push Docker images to ECR, run the Spring Boot backend on ECS Fargate (with Auto Scaling), and distribute traffic through an ALB. |
| **Storage & CDN (`S3`, `CloudFront`, `WAF`)** | Host the static React web app and store invoices/documents on S3, deliver content over HTTPS via CloudFront, and block malicious requests with AWS WAF. |
| **Authentication, Email & Secrets (`Cognito`, `SES`, `SSM`)** | Manage user authentication with Cognito, send password emails via SES, and store sensitive values (`DB_PASSWORD`, API keys) in SSM Parameter Store. |
| **Monitoring, Cost & AI (`CloudWatch`, `SNS`, `Budgets`, `Bedrock`)** | View container logs on CloudWatch, receive alert notifications via SNS, track spending with Budgets, and invoke AI models on Bedrock. |

### IAM permissions

Attach the following IAM permission policy (for example, named `ProjectF-Workshop-Dev-Policy`) to your AWS user account to deploy and clean up resources in this workshop:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "acm:*",
                "application-autoscaling:*",
                "bedrock:*",
                "budgets:*",
                "cloudfront:*",
                "cloudtrail:*",
                "cloudwatch:*",
                "cognito-idp:*",
                "ec2:AllocateAddress",
                "ec2:AssociateAddress",
                "ec2:AssociateRouteTable",
                "ec2:AttachInternetGateway",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:CreateInternetGateway",
                "ec2:CreateRoute",
                "ec2:CreateRouteTable",
                "ec2:CreateSecurityGroup",
                "ec2:CreateSubnet",
                "ec2:CreateTags",
                "ec2:CreateVpc",
                "ec2:CreateVpcEndpoint",
                "ec2:DeleteInternetGateway",
                "ec2:DeleteRoute",
                "ec2:DeleteRouteTable",
                "ec2:DeleteSecurityGroup",
                "ec2:DeleteSubnet",
                "ec2:DeleteTags",
                "ec2:DeleteVpc",
                "ec2:DeleteVpcEndpoints",
                "ec2:Describe*",
                "ec2:DetachInternetGateway",
                "ec2:DisassociateAddress",
                "ec2:DisassociateRouteTable",
                "ec2:ModifySubnetAttribute",
                "ec2:ModifyVpcAttribute",
                "ec2:ModifyVpcEndpoint",
                "ec2:ReleaseAddress",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ecr:*",
                "ecs:*",
                "elasticloadbalancing:*",
                "iam:AttachRolePolicy",
                "iam:CreateOpenIDConnectProvider",
                "iam:CreateRole",
                "iam:CreateServiceLinkedRole",
                "iam:DeleteOpenIDConnectProvider",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:DetachRolePolicy",
                "iam:GetOpenIDConnectProvider",
                "iam:GetRole",
                "iam:GetRolePolicy",
                "iam:ListAttachedRolePolicies",
                "iam:ListOpenIDConnectProviders",
                "iam:ListRolePolicies",
                "iam:ListRoles",
                "iam:PassRole",
                "iam:PutRolePolicy",
                "iam:TagOpenIDConnectProvider",
                "iam:TagRole",
                "iam:UntagRole",
                "iam:UpdateAssumeRolePolicy",
                "kms:CreateGrant",
                "kms:Decrypt",
                "kms:DescribeKey",
                "kms:Encrypt",
                "kms:GenerateDataKey",
                "kms:ListAliases",
                "logs:*",
                "rds:*",
                "s3:*",
                "servicequotas:*",
                "ses:*",
                "sns:*",
                "ssm:*",
                "tag:GetResources",
                "tag:GetTagKeys",
                "tag:GetTagValues",
                "tag:TagResources",
                "tag:UntagResources",
                "wafv2:*"
            ],
            "Resource": "*"
        }
    ]
}
```

[Look up additional permissions in the AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

---

## Step 2: Set Up a Budget Alert (AWS Budgets)

Next, create a budget alert to monitor your costs throughout the workshop:

1. In the top search bar of the **AWS Management Console**, type **`budgets`** and select **`Budgets`** (or **Billing and Cost Management**).

![Search for Budgets in the AWS Console search bar](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/01-budget-search.jpg)

2. On the **Budgets** page, click **`Create budget`** in the top-right corner.

![Click Create budget](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/02-budget-create-btn.png)

3. Under **Budget setup**:
- Select **`Use a template (simplified)`**.
  - Under **Templates**, select **`Monthly cost budget`**.

![Select the Monthly cost budget template](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/03-budget-setup.jpg)

4. Under **Monthly cost budget - Template**, fill in the fields:
- **Budget name**: Enter `ProjectF-Monthly-Cap`
  - **Enter your budgeted amount ($)**: Enter `77.00` (or your preferred monthly budget limit, aligned with the estimated On-Demand cost of `~$74.09/month`).
  - **Email recipients**: Enter your email address (for example, `event.fcode.sys@gmail.com`) to receive automatic alerts when actual spend reaches 85%, 100%, or is forecasted to exceed 100%.

![Enter details for the ProjectF-Monthly-Cap budget](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/04-budget-details.png)

5. Scroll down and click **`Create budget`** in the bottom-right corner to finish. Once created, the console displays the green confirmation banner **`Your budget ProjectF-Monthly-Cap has been created successfully`** with status **`Healthy / OK`**.

![ProjectF-Monthly-Cap budget alert created successfully](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/05-budget-created.png)

---

## Step 3: Prepare Database Tools and Fork the Source Repository

Because we run the **GitHub Actions CI/CD workflow directly on your GitHub fork**, compiling `Java 21` and `Node.js 24`, building the `Docker image`, pushing to `Amazon ECR`, updating `ECS Fargate`, and syncing `S3 + CloudFront` are 100% automated on GitHub's cloud runners. As a result, you **do not need** to install Docker, Java, Node.js, or the AWS CLI on your local machine!

### 3.1. The only tool required on your local machine

To complete the entire lab, you only need the following on your computer:

| Tool | Required? | Purpose in Workshop | Official Download Link |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` or `pgAdmin 4`)** | **Required** | Connect to Amazon RDS PostgreSQL (in Section `5.3.2`) to run the schema initialization and seed SQL scripts in the `./database/*` directory. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Optional (Not required)* | Only needed if you want to test or modify the source code locally on your own machine. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

### 3.2. Fork the Project F Source Repository to Your GitHub Account

Because you are not in the Contributors list of the upstream repository `kazetani-SE/Project-F`, you cannot edit **Settings → Secrets and variables** or configure **GitHub OIDC** pointing to the upstream repo. Simply perform the following steps directly in your browser:

1. Open your browser, go to the upstream repository [https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F), and click **`Fork`** in the top-right corner.

![Click Fork on the upstream Project F repository page](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/06-github-fork-btn.jpg)

2. On the **Create a new fork** screen, keep the repository name as `Project-F` and click the green **`Create fork`** button in the bottom-right corner.

![Click Create fork to create a copy under your personal GitHub account](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/07-github-create-fork.png)

3. Once GitHub creates your fork at `https://github.com/<your-github-username>/Project-F`, click the **`Actions`** tab on the top navigation bar.

![Select the Actions tab on your newly created fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/08-github-fork-actions-tab.jpg)

4. Click the green **`I understand my workflows, go ahead and enable them`** button to enable GitHub Actions on your fork.

![Click the button to enable GitHub Actions workflows on your fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/09-github-enable-workflows.png)

5. When the screen displays **`Actions Enabled`** along with the **`Deploy to AWS (S3/CloudFront & ECS Fargate)`** workflow on the left sidebar, your fork is ready for automated CI/CD.

![Deploy to AWS workflow enabled on your fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/10-github-actions-enabled.png)

[Upstream Project F source repository](https://github.com/kazetani-SE/Project-F)

### 3.3. Tagging Convention and Test Data

1. **Tagging convention**: When creating resources in the AWS Console in later sections, add the tag:
  - **Key**: `Project`
  - **Value**: `ProjectF-Workshop`
   *(With this tag, you can filter and clean up all resources in just a few minutes at the end of the workshop).*
2. **Test data**: Prepare a small PDF file (under 5MB) and 2 personal email addresses so you can test uploading invoices to S3 and sending account provisioning emails via SES later.

---

## Step 4: Readiness Checklist Before Provisioning Infrastructure

Quickly review this table to make sure nothing blocks you halfway through:

| What to Check | What You Need to Do | Ready Criteria |
|---|---|---|
| **IAM → Roles** | Check or prepare 3 roles: **Deploy Role** (for GitHub OIDC on your fork), **ECS Execution Role** (pull images, read SSM, write logs), and **ECS Task Role** (call S3, Cognito, SES, Bedrock). | You have saved the role ARNs to fill into the configuration in later steps. |
| **Service Quotas** | Check Fargate vCPU, ALB, and VPC quotas in Singapore. | Your account has enough quota to create 1 ALB and run 2 Fargate tasks in parallel during rolling updates. |
| **Billing → Budgets** | Double-check the `ProjectF-Monthly-Cap` budget created in Step 2. | The budget shows status **OK** along with your alert email address. |
| **VPC & RDS** | Prepare a PostgreSQL client (`psql` / DBeaver) and the 2 init + seed SQL files in `./database/*` (Section 5.3.2). | You can connect from your machine to load the schema and seed data right after RDS is created. |
| **Amazon SES** | Go to **Amazon SES → Verified identities** in Singapore and click **`Create identity`** to verify your sender email and 1–2 recipient emails (if still in Sandbox mode). | Email status shows green **Verified** so it is ready to receive password emails. |
| **Amazon Bedrock** *(Sydney)* | Switch to the Sydney Region (`ap-southeast-2`), open **Model catalog**, and check the Claude Haiku Inference Profile. | You can copy the Inference Profile ID (even if AI access isn't enabled yet on your account, you can still complete the full web and business workflows). |

---

## Step 5: Connect GitHub OIDC to Your Fork and Configure Secrets & Variables

Because you **forked** the repository to your personal account in Step 3.2, you have full permissions to link your AWS account to `<your-github-username>/Project-F` using **GitHub OIDC** (no long-term static keys required):

### 5.1. Create a GitHub OIDC Provider and IAM Deploy Role in the AWS Console

1. In the **AWS Management Console** search bar, type **`IAM`** and open **IAM**.

![Search for and open the IAM service in the AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/11-iam-search.jpg)

2. In the left navigation menu (under *Access Management*), select **`Identity providers`** → click **`Add provider`** in the top-right corner.

![Select Identity providers and click Add provider](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/12-iam-identity-providers-add.png)

3. On the **Add Identity provider** screen, under **Provider details**:
- **Provider type**: Select **`OpenID Connect`**.
  - **Provider URL**: Enter `https://token.actions.githubusercontent.com`
  - **Audience**: Enter `sts.amazonaws.com`

![Enter OpenID Connect Provider URL and Audience for GitHub Actions](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/13-iam-oidc-provider-details.png)

4. Scroll down to **Trusted identity propagation - *optional***:
- **Do not check** `Configure trusted identity propagation` *(this option is only for enterprise SSO systems such as Okta or Microsoft Entra ID)*.
  - Click **`Add provider`** in the bottom-right corner.

![Leave Configure trusted identity propagation unchecked and click Add provider](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/14-iam-oidc-add-provider-btn.png)

5. Once created, the screen displays the green confirmation **`token.actions.githubusercontent.com added`**.

![Identity Provider token.actions.githubusercontent.com added successfully](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/15-iam-oidc-provider-added.png)

6. Next, in the left navigation menu of **IAM**, select **`Roles`** → click **`Create role`** in the top-right corner (or click **`Assign role`** directly on the green banner).

![Select Roles in the left menu and click Create role](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/16-iam-roles-create-btn.jpg)

7. On the **Select trusted entity** screen:
- **Trusted entity type**: Select **`Web identity`**.
  - Under **Web identity**:
    - **Identity provider**: Select `token.actions.githubusercontent.com`.
    - **Audience**: Select `sts.amazonaws.com`.

![Select Web identity as the trusted entity type with provider token.actions.githubusercontent.com](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/17-iam-role-web-identity.jpg)

8. Scroll down within the **Web identity** section and enter your fork details:
- **GitHub organization**: Enter **`<your-github-username>`** *(your personal GitHub account username holding your fork—do not enter `kazetani-SE`)*.
  - **GitHub repository - *optional***: Enter `Project-F`.
  - **GitHub branch - *optional***: Enter `main` (or leave blank to allow any branch on your fork) → click **`Next`**.

![Enter your GitHub username as organization, Project-F as repository, main as branch, and click Next](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/18-iam-role-github-repo-details.png)

9. On the **Add permissions** screen:
- In the **Permissions policies** search box, type `ProjectF-Workshop-Dev-Policy`.
  - Check the box next to **`ProjectF-Workshop-Dev-Policy`** → click **`Next`** in the bottom-right corner.

![Search for and select ProjectF-Workshop-Dev-Policy and click Next](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/19-iam-role-add-permissions.png)

10. On the **Name, review, and create** screen:
- **Role name**: Enter `ProjectF-GitHubActions-DeployRole`
  - Scroll down and click **`Create role`**.

![Name the role ProjectF-GitHubActions-DeployRole and click Create role](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/20-iam-role-name-review.png)

11. After seeing **`Role ProjectF-GitHubActions-DeployRole created`**, click **`View role`** (or click `ProjectF-GitHubActions-DeployRole` in the list) and copy the Role **ARN** (formatted as `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

![ProjectF-GitHubActions-DeployRole created; open it to copy the ARN](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/21-iam-role-created.png)

### 5.2. Configure Secrets and Variables on Your GitHub Fork

Now open your forked GitHub repository (`https://github.com/<your-github-username>/Project-F`) and complete these steps:

1. On the top navigation bar of your forked repository, click the **`Settings`** tab.

![Select the Settings tab on your GitHub fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/22-github-settings-tab.png)

2. In the left sidebar, expand **`Secrets and variables`** → select **`Actions`**, then on the **`Secrets`** tab click the green **`New repository secret`** button.

![Go to Secrets and variables -> Actions and click New repository secret](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/23-github-secrets-and-variables-actions.png)

3. On the **New secret** screen:
- **Name**: Enter `AWS_ROLE_ARN`
  - **Secret**: Paste the ARN of `ProjectF-GitHubActions-DeployRole` (`arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`) copied in Step 5.1 → click **`Add secret`**.

![Enter AWS_ROLE_ARN as Name, paste the Deploy Role ARN, and click Add secret](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/24-github-new-secret-aws-role-arn.png)

4. Once added, `AWS_ROLE_ARN` appears in the **Repository secrets** list.

![Confirm AWS_ROLE_ARN is saved in Repository secrets](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/25-github-secret-aws-role-arn-added.png)

*(Small note: Our CI/CD workflow fetches the existing Task Definition from ECS to attach the new image, so you only need to register the initial revision of the Task Definition in Section 5.4.3, and GitHub Actions on your fork will automatically update it on subsequent runs!)*