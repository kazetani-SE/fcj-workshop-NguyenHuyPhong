---
title: "Prerequisite"
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

In this section, we will start with the most critical prerequisite: **configuring permissions (Permissions & Policies) for your IAM User (Dev) account**, followed by selecting the proper Region on the AWS Console, setting up billing alerts (AWS Budgets), forking the source code repository, and preparing variables for GitHub Actions.

---

## Step 1: Configure Permissions & Policies for the IAM User (Dev) Account

Before you can create a billing budget or provision any AWS services, the **IAM User (Dev)** account you use for this workshop must be granted sufficient permissions to operate across the service groups of **Project F**:

| Service Group | What do we use it for? |
|---|---|
| **Networking & Database (`VPC`, `RDS`)** | Create a virtual network (VPC), divide into Public/Private Subnets, attach an S3 Gateway Endpoint, and provision a PostgreSQL database on Amazon RDS. |
| **Containers & Load Balancer (`ECR`, `ECS`, `ALB`)** | Push Docker images to ECR, run the Spring Boot application on ECS Fargate (with Auto Scaling), and distribute traffic via ALB. |
| **Storage & CDN (`S3`, `CloudFront`, `WAF`)** | Host the static React web app and store invoices/documents on S3, distribute content via CloudFront HTTPS, and block malicious requests with AWS WAF. |
| **Authentication, Email & Secrets (`Cognito`, `SES`, `SSM`)** | Manage user authentication with Cognito, send password emails via SES, and securely store sensitive parameters (`DB_PASSWORD`, API keys) in SSM Parameter Store. |
| **Monitoring, Cost & AI (`CloudWatch`, `SNS`, `Budgets`, `Bedrock`)** | View container logs on CloudWatch, receive email alerts via SNS, control spending with Budgets, and invoke AI models on Amazon Bedrock. |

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

[Learn more at AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html)

---

## Step 2: Set Up Billing Alerts (AWS Budgets)

Next, we will create a budget alert to monitor costs throughout the hands-on lab:

1. In the search bar at the top of the **AWS Management Console**, type **`budgets`** and select **`Budgets`** (or **Billing and Cost Management**).

![Search for Budgets in the AWS Console search bar](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/01-budget-search.jpg)

2. On the **Budgets** page, click the **`Create budget`** button in the top-right corner.

![Click Create budget button](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/02-budget-create-btn.png)

3. Under **Budget setup**:
   - Select **`Use a template (simplified)`**.
   - Under **Templates**, select **`Monthly cost budget`**.

![Select Monthly cost budget template](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/03-budget-setup.jpg)

4. Under **Monthly cost budget - Template**, fill in the fields sequentially:
   - **Budget name**: Enter `ProjectF-Monthly-Cap`
   - **Enter your budgeted amount ($)**: Enter `77.00` (or your desired monthly budget limit, matching the estimated On-Demand threshold of `~$74.09/month`).
   - **Email recipients**: Enter your email address (e.g., `event.fcode.sys@gmail.com`) to receive automated alerts when actual spend reaches 85%, 100%, or is forecasted to exceed 100%.

![Fill in details for ProjectF-Monthly-Cap budget](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/04-budget-details.png)

5. Scroll down to the bottom of the page and click **`Create budget`** in the bottom-right corner to finish. Once created, the system displays a green banner **`Your budget ProjectF-Monthly-Cap has been created successfully`** with the status **`Healthy / OK`**.

![Successfully created ProjectF-Monthly-Cap budget alert](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/05-budget-created.png)

---

## Step 3: Prepare Database Connection Tool and Fork the Source Repository

Because we use a **GitHub Actions CI/CD pipeline directly on your GitHub Fork**, the entire process of building `Java 21`, `Node.js 24`, packaging the `Docker image`, pushing to `Amazon ECR`, updating `ECS Fargate`, and syncing `S3 + CloudFront` is 100% automated by GitHub's cloud runners. Therefore, you are **not required** to install Docker, Java, Node.js, or AWS CLI on your local machine!

### 3.1. The only tool required on your local machine

To complete the entire lab, you only need to prepare the following on your computer:

| Tool | Required? | Purpose in the Workshop | Official Download Link |
|---|---|---|---|
| **PostgreSQL Client (`DBeaver` or `pgAdmin 4`)** | **Required** | Connect to Amazon RDS PostgreSQL (in section `5.3.2`) to execute SQL scripts for schema initialization and seed data inside the `./database/*` directory. | [dbeaver.io/download](https://dbeaver.io/download/) / [pgadmin.org](https://www.pgadmin.org/download/) |
| **Git, Docker, Java 21, Node.js** | *Optional (Not required)* | Only needed if you want to run or modify the source code locally on `localhost`. | [git-scm.com](https://git-scm.com/downloads) · [adoptium.net](https://adoptium.net/temurin/releases/?version=21) · [nodejs.org](https://nodejs.org/en/download) |

### 3.2. Fork the Project F repository to your GitHub account

Since you are not a collaborator on the upstream repository `kazetani-SE/Project-F`, you will not be able to edit **Settings → Secrets and variables** or configure **GitHub OIDC** pointing to the upstream repo. Simply perform the following steps directly in your browser:

1. Open your browser, go to the upstream repository [https://github.com/kazetani-SE/Project-F](https://github.com/kazetani-SE/Project-F), and click the **`Fork`** button in the top-right corner.

![Click the Fork button on the upstream Project F repository](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/06-github-fork-btn.jpg)

2. On the **Create a new fork** screen, keep the repository name as `Project-F` and click the green **`Create fork`** button at the bottom right.

![Click Create fork to clone the repository to your personal GitHub account](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/07-github-create-fork.png)

3. Once GitHub finishes creating your Fork at `https://github.com/<your-github-username>/Project-F`, click on the **`Actions`** tab in the top navigation bar.

![Select the Actions tab on your newly created Fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/08-github-fork-actions-tab.jpg)

4. Click the green **`I understand my workflows, go ahead and enable them`** button to enable GitHub Actions on your Fork.

![Click to enable GitHub Actions workflows on your Fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/09-github-enable-workflows.png)

5. When the screen shows **`Actions Enabled`** along with the **`Deploy to AWS (S3/CloudFront & ECS Fargate)`** workflow on the left sidebar, your Fork is ready for automated CI/CD.

![Deploy to AWS workflow enabled on your Fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/10-github-actions-enabled.png)

[Upstream Project F Source Repository](https://github.com/kazetani-SE/Project-F)

### 3.3. Tagging Convention and Test Data

1. **Tagging Convention**: When creating resources on the AWS Console in subsequent chapters, apply the following tag:
   - **Key**: `Project`
   - **Value**: `ProjectF-Workshop`
   *(With this tag, we can filter and cleanly delete all resources within minutes at the end of the lab).*
2. **Test Data**: Prepare 1 small PDF file (under 5MB) and 2 personal email addresses so we can test uploading invoices to S3 and sending account credential emails via SES later on.

---

## Step 4: Pre-Deployment Readiness Checklist

Review this checklist quickly to ensure there are no blockers before provisioning infrastructure:

| Check Location | Action Required | Completion Criteria |
|---|---|---|
| **IAM → Roles** | Verify or prepare 3 roles: **Deploy Role** (for GitHub OIDC on your Fork), **ECS Execution Role** (pull images, read SSM, write logs), and **ECS Task Role** (access S3, Cognito, SES, Bedrock). | You have saved the ARNs of these roles to enter into configuration files in later steps. |
| **Service Quotas** | Check Fargate vCPU, ALB, and VPC limits in Singapore (`ap-southeast-1`). | Your account has enough quota to create 1 ALB and run 2 Fargate tasks concurrently during rolling updates. |
| **Billing → Budgets** | Verify the `ProjectF-Monthly-Cap` budget created in Step 2. | The budget displays an **OK** status with your notification email address. |
| **VPC & RDS** | Have your PostgreSQL client (`psql` / DBeaver) and the 2 initialization + seed SQL files in `./database/*` ready (section 5.3.2). | You can connect from your local machine to load the schema and sample data right after RDS finishes provisioning. |
| **Amazon SES** | Go to **Amazon SES → Verified identities** in Singapore, click **`Create identity`** to verify your sender email and 1–2 recipient emails (if still in Sandbox mode). | Email statuses show green **Verified** so they are ready to receive password emails. |
| **Amazon Bedrock** *(Sydney)* | Switch to the Sydney Region (`ap-southeast-2`), open **Model catalog**, and check the Inference Profile for Claude Haiku. | You have copied the Inference Profile ID (if AI access isn't enabled on your account yet, you can still complete the entire web application and core business workflows). |

---

## Step 5: Connect GitHub OIDC to Your Fork and Configure Secrets & Variables

Because you **Forked** the repository to your personal account in Step 3.2, you have full control to connect your AWS account to your Fork `<your-github-username>/Project-F` via **GitHub OIDC** (without storing long-lived static access keys):

### 5.1. Create GitHub OIDC Provider and IAM Deploy Role on AWS Console

1. In the **AWS Management Console** search bar, type **`IAM`** and open the **IAM** service.

![Search and open IAM service on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/11-iam-search.jpg)

2. In the left navigation menu (under *Access management*), select **`Identity providers`** → click **`Add provider`** in the top-right corner.

![Select Identity providers and click Add provider](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/12-iam-identity-providers-add.png)

3. On the **Add Identity provider** screen, under **Provider details**:
   - **Provider type**: Select **`OpenID Connect`**.
   - **Provider URL**: Enter `https://token.actions.githubusercontent.com`
   - **Audience**: Enter `sts.amazonaws.com`

![Enter OpenID Connect Provider URL and Audience for GitHub Actions](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/13-iam-oidc-provider-details.png)

4. Scroll down to **Trusted identity propagation - *optional***:
   - **Do not check** `Configure trusted identity propagation` *(this option is only for enterprise SSO systems such as Okta, Microsoft Entra ID, etc.)*.
   - Click **`Add provider`** in the bottom-right corner.

![Leave Configure trusted identity propagation unchecked and click Add provider](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/14-iam-oidc-add-provider-btn.png)

5. Once created, the screen displays a green banner: **`token.actions.githubusercontent.com added`**.

![Successfully created Identity Provider token.actions.githubusercontent.com](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/15-iam-oidc-provider-added.png)

6. Next, in the left navigation menu of **IAM**, select **`Roles`** → click **`Create role`** in the top-right corner (or click **`Assign role`** directly on the green banner).

![Select Roles on the left menu and click Create role](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/16-iam-roles-create-btn.jpg)

7. On the **Select trusted entity** screen:
   - **Trusted entity type**: Select **`Web identity`**.
   - Under **Web identity**:
     - **Identity provider**: Select `token.actions.githubusercontent.com`.
     - **Audience**: Select `sts.amazonaws.com`.

![Select Web identity as Trusted entity type with token.actions.githubusercontent.com provider](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/17-iam-role-web-identity.jpg)

8. Scroll down within the same **Web identity** section and enter your Fork's repository details:
   - **GitHub organization**: Enter **`<your-github-username>`** *(your personal GitHub username hosting your Fork—do NOT enter `kazetani-SE`)*.
   - **GitHub repository - *optional***: Enter `Project-F`.
   - **GitHub branch - *optional***: Enter `main` (or leave blank to allow all branches on your Fork) → click **`Next`**.

![Enter your GitHub username as organization, Project-F as repository, main as branch, and click Next](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/18-iam-role-github-repo-details.png)

9. On the **Add permissions** screen:
   - In the **Permissions policies** search box, type `ProjectF-Workshop-Dev-Policy`.
   - Check the box next to **`ProjectF-Workshop-Dev-Policy`** → click **`Next`** in the bottom-right corner.

![Search and select ProjectF-Workshop-Dev-Policy then click Next](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/19-iam-role-add-permissions.png)

10. On the **Name, review, and create** screen:
    - **Role name**: Enter `ProjectF-GitHubActions-DeployRole`
    - Scroll down to the bottom of the page and click **`Create role`**.

![Name the Role ProjectF-GitHubActions-DeployRole and click Create role](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/20-iam-role-name-review.png)

11. After the system displays **`Role ProjectF-GitHubActions-DeployRole created`**, click **`View role`** (or click `ProjectF-GitHubActions-DeployRole` in the list) and copy the Role's **ARN** (formatted as `arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`).

![Successfully created ProjectF-GitHubActions-DeployRole and click to copy ARN](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/21-iam-role-created.png)

12. **Update Trust Policy using your GitHub Fork's `Immutable subject claim`** *(Required for newly created GitHub Forks)*:
    - On your **GitHub Fork** page, go to **`Settings` → `Actions` → `OIDC`** and click the copy button next to **`Default subject claim prefix`** (formatted as `repo:<username>@<owner_id>/Project-F@<repo_id>`).

![Copy Default subject claim prefix in Settings -> Actions -> OIDC on your GitHub Fork](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/21a-github-oidc-subject-claim.png)

    - Return to the **`ProjectF-GitHubActions-DeployRole`** details page in AWS IAM → select the **`Trust relationships`** tab → click **`Edit trust policy`**.
    - Change the `Condition` operator to **`StringLike`** and paste the copied string followed by `:*` at the end (keep the existing `Federated` ARN and `aud: sts.amazonaws.com` intact), then click **`Update policy`**:

```json
"Condition": {
    "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
        "token.actions.githubusercontent.com:sub": "<DEFAULT_SUBJECT_CLAIM_PREFIX>:*"
    }
}
```

![Open Trust relationships tab of ProjectF-GitHubActions-DeployRole and click Edit trust policy](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/21b-iam-role-trust-relationships.png)

![Update Condition to StringLike with Default subject claim prefix and click Update policy](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/21c-iam-role-edit-trust-policy.png)

### 5.2. Configure Secrets and Variables on Your GitHub Fork

Now open your GitHub Fork page (`https://github.com/<your-github-username>/Project-F`) and follow these steps:

1. In your Fork repository's top menu bar, click on the **`Settings`** tab.

![Select Settings tab on your GitHub Fork page](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/22-github-settings-tab.png)

2. In the left sidebar, expand **`Secrets and variables`** → select **`Actions`**, then under the **`Secrets`** tab click the green **`New repository secret`** button.

![Select Secrets and variables -> Actions and click New repository secret](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/23-github-secrets-and-variables-actions.png)

3. On the **New secret** screen:
   - **Name**: Enter `AWS_ROLE_ARN`
   - **Secret**: Paste the ARN of `ProjectF-GitHubActions-DeployRole` (`arn:aws:iam::<ACCOUNT_ID>:role/ProjectF-GitHubActions-DeployRole`) that you copied in Step 5.1 → click **`Add secret`**.

![Enter AWS_ROLE_ARN as Name, paste the Deploy Role ARN, and click Add secret](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/24-github-new-secret-aws-role-arn.png)

4. Once added, `AWS_ROLE_ARN` will appear under **Repository secrets**.

![Confirm secret AWS_ROLE_ARN is saved in Repository secrets](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.2-Prerequisite/25-github-secret-aws-role-arn-added.png)

*(Quick note: Our CI/CD workflow downloads the existing ECS Task Definition to attach the newly built image, so you only need to register the initial revision of the Task Definition in section 5.4.3—after that, GitHub Actions on your Fork will handle all subsequent updates automatically!)*