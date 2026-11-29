---
title: "VPC, Routing, and Security Groups"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

In this step, we will create a Virtual Private Cloud (**VPC**) spanning across 2 **Availability Zones** in Singapore (`ap-southeast-1`), configure route tables, attach a free **S3 Gateway Endpoint**, and create a chain of **3 Security Groups** to protect each application tier.

---

## Step 1: Create VPC, 4 Subnets (2 Public, 2 Private), and Internet Gateway

To quickly create the entire standard network architecture without manually configuring individual route tables, use the visual **VPC and more** wizard on the AWS Console:

1. In the **AWS Management Console** search bar (ensure **`Asia Pacific (Singapore) ap-southeast-1`** is selected in the top right corner), type **`VPC`** and open the **VPC** service.

![Search and open the VPC service on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/01-vpc-search.jpg)

2. In the left navigation pane, select **`Your VPCs`** and click the **`Create VPC`** button in the top right corner.

![Click the Create VPC button on the Your VPCs page](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/02-vpc-create-btn.png)

3. Under **Resources to create**, select **`VPC and more`** and fill in:
  - **Name tag auto-generation**: Keep **`Auto-generate`** checked and enter `projectf` (AWS will automatically name the VPC `projectf-vpc`).
  - **IPv4 CIDR block**: Enter `10.0.0.0/16`.
  - **IPv6 CIDR block**: Keep **`No IPv6 CIDR block`**.
  - **Tenancy**: Keep **`Default`**.

![Select VPC and more, name it projectf, and set CIDR to 10.0.0.0/16](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/03-vpc-and-more-settings.png)

4. Scroll down to the AZ and Subnet section:
  - **Number of Availability Zones (AZs)**: Select **`2`**.
  - **Number of public subnets**: Select **`2`**.
  - **Number of private subnets**: Select **`2`**.
  - *(Optional)* Expand **Customize subnets CIDR blocks** if you want to specify the exact design ranges: Public `10.0.0.0/20` and `10.0.16.0/20`; Private `10.0.128.0/20` and `10.0.144.0/20`.

![Select 2 AZs, 2 public subnets, and 2 private subnets](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/04-vpc-az-subnets.jpg)

5. Scroll down further and configure:
  - **NAT gateways ($)**: Select **`None`** *(no NAT Gateway is used to save over $32/month)*.
  - **VPC endpoints**: Select **`S3 Gateway`** *(AWS automatically attaches a free S3 Gateway Endpoint to the route tables)*.
  - **DNS options**: Check both **`Enable DNS hostnames`** and **`Enable DNS resolution`**.
  - Review the **Preview** diagram on the right and click the **`Create VPC`** button.

![Select NAT gateways None, S3 Gateway, enable DNS hostnames, and click Create VPC](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/05-vpc-nat-endpoint-dns.jpg)

6. Once created, the `projectf-vpc` details page displays the **Resource map** consisting of 4 Subnets, Route tables, an Internet Gateway (`projectf-igw`), and an S3 Gateway Endpoint (`projectf-vpce-s3`). **Copy the VPC ID** to use in subsequent steps.

![Resource map of projectf-vpc after successful creation](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/06-vpc-created-resource-map.jpg)

---

## Step 2: Enable Auto-assign Public IPv4 for the 2 Public Subnets

Because our ECS Fargate tasks will run in the Public Subnets (with Inbound traffic locked down by Security Groups) to directly reach Cognito, SES, and Bedrock without incurring NAT Gateway costs, enable the auto-assign IP flag for both Public Subnets as follows:

1. In the left navigation pane of the **VPC** page, select **`Subnets`** and type `projectf` in the filter box to display the 4 newly created Subnets.

![List of 4 Subnets in projectf-vpc](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/07-subnets-list.png)

2. Select one Public Subnet (for example, `projectf-subnet-public2-ap-southeast-1b`) → click the **`Actions`** button in the top right corner → select **`Edit subnet settings`**.

![Select Public Subnet, then click Actions and Edit subnet settings](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/08-subnet-edit-settings-menu.jpg)

3. Under **Auto-assign IP settings**, check the box for **`Enable auto-assign public IPv4 address`** → scroll to the bottom of the page and click **`Save`**.

![Check Enable auto-assign public IPv4 address for the Public Subnet](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/09-subnet-public-auto-assign-ip.jpg)

4. Repeat the exact same steps for the remaining Public Subnet (`projectf-subnet-public1-ap-southeast-1a`): select the subnet → `Actions` → `Edit subnet settings` → check `Enable auto-assign public IPv4 address` → `Save`.

![Select Public Subnet public1, then click Actions and Edit subnet settings](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/10-subnet-public1-edit-menu.png)

---

## Step 3: Set Up a Chain of 3 Tier-Locked Security Groups

We will create 3 chained Security Groups to ensure external users must route through **CloudFront + WAF**, preventing direct access to the ALB, ECS, or RDS:

```text
Internet -> CloudFront (Prefix List) -> [alb-sg :80] -> [projectf-ecs-sg :8080] -> [rds-sg :5432]
```

### 3.1. Create the First Security Group for the ALB (`alb-sg`)

1. In the **AWS Management Console** search bar, type **`Security groups`** and select **Security groups** (or select it directly from the left navigation pane on the **VPC** page).

![Search and open Security groups on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/11-sg-search.jpg)

2. Click the **`Create security group`** button in the top right corner.

![Click the Create security group button](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/12-sg-create-btn.png)

3. Under **Basic details**:
  - **Security group name**: Enter `alb-sg`
  - **Description**: Enter `Allow HTTP traffic only from CloudFront origin-facing prefix list`
  - **VPC**: Open the dropdown list and select **`projectf-vpc`** created in Step 1.

![Fill in Basic details and select projectf-vpc for alb-sg](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/13-alb-sg-basic-details.png)

4. Under **Inbound rules**, click **`Add rule`**:
  - **Type**: Select **`HTTP`** (Port `80`).
  - **Source**: Select **`Custom`** → type `pl-31a34658` and select **`com.amazonaws.global.cloudfront.origin-facing (pl-31a34658)`**.
  - Leave the default **Outbound rules** unchanged (`All traffic` → `0.0.0.0/0`), scroll to the bottom of the page, and click **`Create security group`**.

![Configure Inbound rule HTTP 80 from pl-31a34658 and click Create security group](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/14-alb-sg-inbound-rules.png)

5. When the screen displays the green banner **`Security group (... | alb-sg) was created successfully`**, the setup is complete.

![Security Group alb-sg created successfully](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/15-alb-sg-created.png)

### 3.2. Create the Second Security Group for ECS Fargate (`projectf-ecs-sg`)

1. Return to the **Security groups** list → click **`Create security group`**.
2. Under **Basic details**:
  - **Security group name**: Enter `projectf-ecs-sg`
  - **Description**: Enter `Allow port 8080 traffic only from ALB security group`
  - **VPC**: Select **`projectf-vpc`**.
3. Under **Inbound rules**, click **`Add rule`**:
  - **Type**: Select **`Custom TCP`**.
  - **Port range**: Enter `8080`.
  - **Source**: Select **`Custom`** → type `alb-sg` and select the **`alb-sg`** Security Group created in section 3.1.
4. Click **`Create security group`**.

![Configure Security Group projectf-ecs-sg to allow port 8080 from alb-sg](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/16-ecs-sg-config.png)

![Security Group projectf-ecs-sg created successfully](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/17-ecs-sg-created.png)

### 3.3. Create the Third Security Group for Amazon RDS (`rds-sg`)

1. Return to the **Security groups** list → click **`Create security group`**.
2. Under **Basic details**:
  - **Security group name**: Enter `rds-sg`
  - **Description**: Enter `Allow PostgreSQL 5432 from ECS security group`
  - **VPC**: Select **`projectf-vpc`**.
3. Under **Inbound rules**, click **`Add rule`**:
  - **Rule 1**: For **Type**, select **`PostgreSQL`** (Port `5432`); for **Source**, select **`Custom`** → type `projectf-ecs-sg` and select the **`projectf-ecs-sg`** Security Group created in section 3.2.
  - **Rule 2 (temporarily opened to import SQL from your local machine in section `5.3.2`)**: Click **`Add rule`**, for **Type**, select **`PostgreSQL`** (Port `5432`), and for **Source**, select **`Anywhere-IPv4`** (`0.0.0.0/0`). *(Immediately after importing the SQL file in section `5.3.2`, we will delete this rule to lock down the Database).*
4. Click **`Create security group`**.

![Configure Security Group rds-sg to allow port 5432 from projectf-ecs-sg and temporarily Anywhere-IPv4](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/18-rds-sg-config.png)

![Security Group rds-sg created successfully](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/19-rds-sg-created.png)

[AWS Documentation on S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)