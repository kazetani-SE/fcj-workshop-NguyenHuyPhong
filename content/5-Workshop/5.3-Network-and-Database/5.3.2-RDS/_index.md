---
title: "RDS PostgreSQL and Schema Import"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

After setting up the `projectf-vpc` network and `rds-sg` in section `5.3.1`, we will initialize the **Amazon RDS for PostgreSQL** database and import the entire table structure along with sample data from the `./database/*` directory.

---

## Step 1: Create a DB Subnet Group in `projectf-vpc`

1. In the **AWS Management Console** search bar, type **`RDS`** and open the **Aurora and RDS** service.

![Search and open Aurora and RDS service on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/20-rds-search.jpg)

2. In the left navigation pane, select **`Subnet groups`** → click the **`Create DB subnet group`** button in the top right corner.

![Select Subnet groups and click Create DB subnet group](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/21-rds-subnet-groups-create-btn.png)

3. Under **Subnet group details** and **Add subnets**:
- **Name**: Enter `projectf-rds-subnet-group`
  - **Description**: Enter `Subnet group for Project F RDS PostgreSQL`
  - **VPC**: Select **`projectf-vpc`**.
  - **Availability Zones**: Select both **`ap-southeast-1a`** and **`ap-southeast-1b`**.
  - **Subnets**: Select the 2 Private Subnets (`projectf-subnet-private1-ap-southeast-1a` — `10.0.128.0/20` and `projectf-subnet-private2-ap-southeast-1b` — `10.0.144.0/20`).
  - Click the **`Create`** button.

![Enter projectf-rds-subnet-group details and select 2 Private Subnets across 2 AZs](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/22-rds-subnet-group-details.jpg)

4. When the screen displays **`Successfully created projectf-rds-subnet-group`** with the status **`Complete`**, the setup is finished.

![Successfully created DB Subnet Group projectf-rds-subnet-group](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/23-rds-subnet-group-created.png)

---

## Step 2: Initialize Amazon RDS for PostgreSQL (`project-f-database-1`)

1. In the left navigation pane of **RDS**, select **`Databases`** → click the **`Create database`** button → select **`Full configuration`**.

![Click Create database and select Full configuration](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/24-rds-create-db-full-config.png)

2. Under **Engine options**, **Choose a database creation method**, and **Templates**:
- **Engine type**: Select **`PostgreSQL`**.
  - **Choose a database creation method**: Select **`Full configuration`** (or `Standard create`).
  - **Templates**: Select **`Dev/Test`** (or **`Free tier`** if available).

![Select PostgreSQL, Full configuration, and Dev/Test template](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/25-rds-engine-template.png)

3. Under **Availability and durability**: Select **`Single-AZ DB instance deployment (1 instance)`**.

![Select Single-AZ DB instance deployment (1 instance)](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/26-rds-single-az.jpg)

4. Under **Settings** and **Credentials Settings**:
- **Engine version**: Select **`PostgreSQL 18.3-R2`** (or the latest `18.x` version).
  - **DB instance identifier**: Enter `project-f-database-1`
  - **Master username**: Enter `postgres`
  - **Credentials management**: Select **`Self managed`**.

![Configure Engine version, DB instance identifier, and Self managed credentials](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/27-rds-settings-credentials.png)

5. Enter the **Master password** and **Confirm master password** (note down this password to save it into SSM Parameter Store later), and keep **`Password authentication`**.

![Enter Master password and select Password authentication](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/28-rds-master-password.png)

6. Under **Instance configuration** and **Storage**:
- **DB instance class**: Select **`Burstable classes (includes t classes)`** → **Instance type**: Select **`db.t4g.micro`** (`2 vCPUs`, `1 GiB RAM`).
  - **Storage type**: Select **`General Purpose SSD (gp3)`** (or `gp2`).
  - **Allocated storage**: Enter `20` GiB.

![Select Instance type db.t4g.micro and Storage gp3 20 GiB](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/29-rds-instance-storage.png)

7. Under **Connectivity**:
- **Compute resource**: Select **`Don't connect to an EC2 compute resource`**.
  - **Virtual private cloud (VPC)**: Select **`projectf-vpc`**.
  - **DB subnet group**: Select **`projectf-rds-subnet-group`**.

![Configure Connectivity with projectf-vpc and projectf-rds-subnet-group](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/30-rds-connectivity-vpc.png)

8. Continue under **Connectivity**:
- **Public access**: Temporarily select **`Yes`** if you need to connect from DBeaver on your local machine to run the initialization SQL files in Step 3 *(after importing the SQL files, we will switch this back to **`No`** in Step 4)*.
  - **VPC security group (firewall)**: Select **`Choose existing`** → remove the `default` group and select **`rds-sg`**.
  - **Availability Zone**: Select **`ap-southeast-1a`**.

![Select Public access, attach rds-sg, and choose Availability Zone ap-southeast-1a](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/31-rds-public-access-sg.jpg)

9. Expand **Additional configuration**:
- **Initial database name**: Enter `project_f_db`.
  - **Encryption**: Keep **`Enable encryption`** checked.
  - **Backup**: Keep **`Enable automated backup`** checked.

![Enter Initial database name as project_f_db and keep Enable encryption](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/32-rds-additional-db-name.png)

- **Backup retention period**: Select **`1 day`**.

![Set Backup retention period to 1 day](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/33-rds-backup-retention.png)

10. Scroll down to the bottom of the page, review **Estimated monthly costs**, and click the **`Create database`** button. The initialization process takes about 5–7 minutes until the **Status** column changes to **`Available`**.

![Review estimated costs and click Create database](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/34-rds-create-database-btn.png)

11. Once the status is **`Available`**, click on **`project-f-database-1`**, look at the **`Connectivity & security`** tab, and copy the **Endpoint** address (e.g., `project-f-database-1.xxxx.ap-southeast-1.rds.amazonaws.com`).

---

## Step 3: Temporarily Open Route Table and Import Schema + Seed (`./database/*`) via DBeaver

### 3.1. Temporarily Add an Internet Gateway Route on the Private Subnet Route Table

Because RDS resides in a Private Subnet (`ap-southeast-1a`) with no outbound Internet route, to allow DBeaver on your local machine to connect and import the initial SQL files, temporarily open a `0.0.0.0/0` route to the Internet Gateway:

1. In the **AWS Management Console** search bar, type **`Route Table`** and select **Route table**.

![Search and open Route table on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/35-route-table-search.jpg)

2. Select the route table **`projectf-rtb-private1-ap-southeast-1a`** (corresponding to the RDS Availability Zone) → switch to the **`Routes`** tab → click **`Edit routes`**.

![Select projectf-rtb-private1-ap-southeast-1a, open Routes tab, and click Edit routes](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/36-route-table-select-edit.png)

3. Click **`Add route`**, enter `0.0.0.0/0` as the **Destination**, select **`Internet Gateway`** as the **Target** → select **`projectf-igw`** and click **`Save changes`** (confirm the `0.0.0.0/0` route shows the status **`Active`**).

![Add temporary 0.0.0.0/0 route pointing to Internet Gateway for Private Subnet](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/37-route-table-igw-added.png)

### 3.2. Connect DBeaver and Execute the 2 SQL Files in `./database/*`

1. Open **DBeaver** on your local computer → click the **`New Database Connection`** icon → select **`PostgreSQL`** → click **`Next`**.
2. On the **`Main`** tab, fill in the following details:
  - **Host**: Paste the RDS **Endpoint** address copied in Step 2.
  - **Port**: `5432`
  - **Database**: `project_f_db`.
  - **Username**: `postgres`
  - **Password**: Enter the Master Password you set in Step 2.
  - In the top right corner of the configuration window, click **`+ SSH, SSL, ...`** → select **`SSL`** to open the SSL tab.

![Enter PostgreSQL RDS connection details on DBeaver Main tab and enable SSL tab](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/38-dbeaver-main-config.png)

3. Switch to the **`SSL`** tab:
- Under **Advanced → SSL mode**: Select **`require`**.
  - Click the **`Test Connection ...`** button in the bottom left corner.

![Select SSL mode as require and click Test Connection in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/39-dbeaver-ssl-require.png)

4. When the dialog displays **`Connected` (`PostgreSQL 18.3`)**, click **`OK`** → click **`OK / Finish`** to save the connection.

![Successfully connected DBeaver to Amazon RDS PostgreSQL 18.3](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/40-dbeaver-connected.png)

5. Right-click the newly created RDS connection in DBeaver → select **`SQL Editor` → `New SQL script`**.

![Open New SQL script window in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/41-dbeaver-new-sql-script.jpg)

6. **Run the Schema Initialization File (`database/init_database.sql`)**:
- Open the **`database/init_database.sql`** file in your forked GitHub repository and click **Copy raw file**.

![Open database/init_database.sql on GitHub](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/42-github-init-database-sql.png)

- Paste the entire content into the SQL Editor window in DBeaver.

![Paste init_database.sql content into DBeaver SQL Editor](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/43-dbeaver-paste-init-sql.jpg)

- Click the **Execute (`▶`)** button (or press `Alt + X`) to execute the entire script creating tables, enums, views, and `projectf_private.*` functions.

![Successfully executed init_database.sql script in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/44-dbeaver-execute-init-sql.jpg)

- Right-click the **`project_f_db`** database in the left sidebar → select **`Refresh` (`F5`)** to verify that the **`projectf_private`** schema and all tables in **`public`** have been created.

![Refresh project_f_db database in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/45-dbeaver-refresh-db.png)

![Verify projectf_private schema and public tables are created](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/46-dbeaver-schemas-tables-created.png)

7. **Run the Sample Data File (`database/seed.sql`)**:
- Open the **`database/seed.sql`** file on GitHub and click **Copy raw file**.

![Copy database/seed.sql file on GitHub](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/47-github-seed-sql.jpg)

- Paste it into the DBeaver SQL Editor window and click **Execute (`▶`)** to populate sample data across all modules.

![Successfully executed seed.sql script in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/48-dbeaver-execute-seed-sql.jpg)

- Run `SELECT * FROM club_members;` to confirm that the sample data has been properly loaded into Amazon RDS.

![Verify sample data in club_members table in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/49-dbeaver-verify-club-members.jpg)

8. **Update the Admin (`PRESIDENT`) Account Email to Your Real Email**:
- `seed.sql` includes a pre-configured dedicated admin account **`AD000001`** (`System Admin`, `PRESIDENT` role, default email `admin@projectf.local`).
  - Run the following query in DBeaver right away to update the Admin account's email to **your personal email** *(so that later, when you create a user with this same email in Amazon Cognito in section `5.4.2` using the password `Admin32527151`, the system will automatically link `auth_user_id` upon your first login)*:
     ```sql
     UPDATE club_members
     SET email = 'email-cua-ban@gmail.com'
     WHERE student_id = 'AD000001';
     ```

![Update email for Admin account AD000001 in DBeaver](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/50-dbeaver-update-admin-email.png)

---

## Step 4: Lock Down Private Access for RDS After Importing SQL

Immediately after executing both SQL files in DBeaver, close all temporary access paths to completely isolate the database from the Internet:

### 4.1. Remove the Temporary Internet Gateway Route from the Route Table

1. In the **AWS Console** search bar, type **`Route Table`** and open **Route table**.

![Search Route table on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/51-lock-rtb-search.jpg)

2. Select **`projectf-rtb-private1-ap-southeast-1a`** → **`Routes`** tab → click **`Edit routes`**.

![Select projectf-rtb-private1-ap-southeast-1a and click Edit routes](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/52-lock-rtb-select-edit.jpg)

3. On the `0.0.0.0/0` route pointing to the Internet Gateway, click **`Remove`** → click **`Save changes`**.

![Remove 0.0.0.0/0 route to Internet Gateway and click Save changes](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/53-lock-rtb-remove-igw.png)

![Route table updated successfully — Private Subnet no longer has Internet access](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/54-lock-rtb-updated.png)

### 4.2. Remove the Temporary `Anywhere-IPv4` Rule on `rds-sg`

1. Search for **`Security Group`** in the AWS Console search bar → open **`Security groups`** and filter by `rds` to select **`rds-sg`**.

![Search Security groups on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/55-lock-sg-search.jpg)

![Select rds-sg Security Group from the list](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/56-lock-sg-list.png)

2. On the **`Inbound rules`** tab, click **`Edit inbound rules`**.

![Click Edit inbound rules on rds-sg](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/57-lock-sg-edit-inbound.png)

3. Click **`Delete`** on the `0.0.0.0/0` rule (leaving **only 1 rule** allowing port `5432` from **`projectf-ecs-sg`**) → click **`Save rules`**.

![Delete 0.0.0.0/0 rule and click Save rules](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/58-lock-sg-delete-anywhere.png)

![Successfully locked down rds-sg — only 1 Inbound rule from projectf-ecs-sg remains](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/59-lock-sg-saved.png)

### 4.3. Disable `Public access` on Amazon RDS (`Not publicly accessible`)

1. Search for **`RDS`** in the AWS Console search bar → open **`Aurora and RDS` → `Databases`**.

![Search Aurora and RDS on AWS Console](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/60-lock-rds-search.jpg)

2. Select **`project-f-database-1`** → click the **`Modify`** button in the top right corner.

![Select project-f-database-1 and click Modify](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/61-lock-rds-modify-btn.png)

3. Scroll down to **Connectivity → Additional configuration → Public access**, switch to **`Not publicly accessible`** → scroll to the bottom of the page and click **`Continue`**.

![Switch Public access to Not publicly accessible](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/62-lock-rds-not-public.png)

4. On the **Summary of modifications** screen, select **`Apply immediately`** → click **`Modify DB instance`**.

![Select Apply immediately and click Modify DB instance](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/63-lock-rds-apply-immediately.png)

5. When the screen displays the green banner **`Successfully modified project-f-database-1`**, the database is completely isolated inside the Private Subnet.

![Successfully updated project-f-database-1 to Not publicly accessible](/fcj-workshop-NguyenHuyPhong/images/5-Workshop/5.3-Network-and-Database/64-lock-rds-modified.png)