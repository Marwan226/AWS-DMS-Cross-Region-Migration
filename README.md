<p align="center">
  <img src="images/banner.png" alt="AWS Database Migration Service" width="100%">
</p>

# AWS Database Migration Service

A MySQL 8.0 database migrated between two AWS Regions with **AWS Database Migration Service (DMS)**. The source database runs on an EC2 instance in **N. Virginia (us-east-1)**; the target runs on a second EC2 instance in **London (eu-west-2)**. DMS copies the existing table with a **full load**, then keeps it in sync with **change data capture** reading the MySQL binary log. The two VPCs are joined with an **inter-region peering** connection, so database traffic never crosses the public internet. The walkthrough ends with data validation, CloudWatch monitoring and a rehearsed cutover.

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="Architecture diagram" width="100%">
</p>

- **Networking:** two VPCs with non-overlapping CIDRs, joined by a peering connection, each with an explicit route to the other side. No NAT gateway, no Transit Gateway, no VPN.
- **Databases:** MySQL 8.0 on Ubuntu 24.04 EC2 in both Regions. The source holds `salesdb.customers` with five rows and row-based binary logging enabled; the target starts with an empty `salesdb`.
- **Migration:** a DMS replication instance in the source VPC reads through `marwan-source-endpoint` and writes through `marwan-target-endpoint`. The task runs Full Load + CDC with validation and CloudWatch logging on.
- **Evidence:** both endpoint connection tests run before the task, a premigration assessment is reviewed, and ten verification tests cover the full load, the table structure, validation and each CDC operation.
- **Cutover:** writes are frozen on the source with `super_read_only`, the remaining changes drain, the task is stopped, and the application connects to the target as `sales_app`.

> Only the data moves. The EC2 instances stay where they are; DMS copies rows and replicates changes, and the application is repointed at the end.

## Documentation

The full write-up, with every step, verification test, troubleshooting table and cleanup procedure, is in [`docs/`](docs/):

- [AWS DMS Report (PDF)](docs/AWS-DMS-Report.pdf)
- [AWS DMS Report (Word)](docs/AWS-DMS-Report.docx)

## Table of Contents

- [Overview](#overview)
- [AWS Services](#aws-services)
- [Prerequisites](#prerequisites)
- [Cost](#cost)
- [Guide](#guide)
  - [Phase 1 - Networking](#phase-1---networking)
  - [Phase 2 - EC2 provisioning](#phase-2---ec2-provisioning)
  - [Phase 3 - MySQL installation and configuration](#phase-3---mysql-installation-and-configuration)
  - [Phase 4 - DMS infrastructure](#phase-4---dms-infrastructure)
  - [Phase 5 - Premigration assessment](#phase-5---premigration-assessment)
- [Verification and Testing](#verification-and-testing)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Cleanup](#cleanup)
- [Repository Structure](#repository-structure)
- [References](#references)

## Overview

This project moves a live MySQL database from one AWS Region to another with **AWS Database Migration Service (AWS DMS)**, without taking the application offline for the copy. The source database runs on an EC2 instance in **N. Virginia (us-east-1)**; the target runs on a second EC2 instance in **London (eu-west-2)**. DMS performs a **full load** of the existing rows and then keeps the target in sync through **change data capture (CDC)**, reading the MySQL binary log.

The two networks are connected with an **inter-region VPC peering** connection, so database traffic never crosses the public internet. The walkthrough also covers a **premigration assessment**, **data validation**, **CloudWatch monitoring** and a **simulated production cutover**, where the application is pointed at the target and keeps writing there.

**The scenario**

A sales application writes customer records into `salesdb.customers` on a single MySQL server. The company is moving that database to a second region: new infrastructure, same schema, same data, and a planned switch-over window short enough that nobody notices. The database must keep serving reads and writes until the moment of the cutover.

Both databases run on EC2 rather than Amazon RDS. That is deliberate: it keeps MySQL administration visible (binary logging, replication users, grants, configuration files) instead of hiding it behind a managed service.

> **What actually moves**
> Only the database contents move. The EC2 instances themselves stay where they are; DMS copies rows and replicates changes. The application is repointed at the end, it is not migrated by DMS.
>

**Key terms**

| Term | Meaning |
| --- | --- |
| Full load | The one-time bulk copy of every existing row from source to target. |
| CDC | Change data capture. DMS reads the source binary log and applies INSERT, UPDATE and DELETE to the target after the full load. |
| Endpoint | The connection definition DMS uses for one database: host, port, user, password, SSL mode. |
| Replication instance | The DMS compute that runs the task. It reads the source and writes the target; it is not a database. |
| Subnet group | The subnets DMS places its network interface in. It needs at least two Availability Zones. |
| Migration task | The object that ties source endpoint, target endpoint, table mapping and migration type together. |
| Premigration assessment | A read-only check of the source and target that reports problems before any data moves. |
| Validation | DMS compares source and target rows per table and reports mismatches. |
| Cutover | Freezing writes on the source, draining the last changes, stopping the task and pointing the application at the target. |

**What the walkthrough proves**

- Two isolated VPCs in two Regions can be joined privately with a peering connection and explicit routes.
- MySQL 8.0 can be prepared for CDC with row-based binary logging and least-privilege replication users.
- DMS can copy an existing table and then apply INSERT, UPDATE and DELETE operations within seconds.
- Validation, CloudWatch metrics and task logs give evidence that the copy is correct, not just finished.
- A cutover can be rehearsed and reversed, and every resource can be deleted afterwards.

## AWS Services

| Service | Purpose | Why it is needed |
| --- | --- | --- |
| Amazon EC2 | Runs the two MySQL servers | Source and target database servers |
| Amazon VPC | Private networks | Isolates each environment and gives each a non-overlapping CIDR |
| VPC Peering | Connects the two VPCs | Private IP communication between Regions |
| Security Groups | Traffic control | MySQL reachable only from DMS, SSH only from your IP |
| AWS DMS | Migration engine | Full load, CDC, validation and the premigration assessment |
| Amazon S3 | Assessment report storage | DMS writes premigration assessment results as JSON |
| Amazon CloudWatch | Metrics and logs | Task progress, throughput, CDC latency and log streams |
| AWS IAM | Permissions | Lets DMS assume a role and write assessment reports to S3 |

**Deliberately not used:** Amazon RDS (the databases run on EC2), NAT Gateway and Transit Gateway (a peering connection is enough for two VPCs), AWS Site-to-Site VPN, Elastic Load Balancing, Route 53 and Lambda. Each of them adds cost or moving parts without changing what the migration demonstrates.

## Prerequisites

| Requirement | Details |
| --- | --- |
| AWS account | Pay-as-you-go account with permission to create EC2, VPC, DMS, S3 and CloudWatch resources, and to pass an existing IAM role to DMS. |
| Regions | Source **us-east-1** (N. Virginia) and target **eu-west-2** (London). Any second Region works the same way; the only requirement is that the two VPC CIDRs do not overlap. |
| Local tools | A browser for the AWS console, and Windows PowerShell with the OpenSSH client (`ssh -V`). MySQL Workbench is optional. |
| Network information | Your public IP, in `YOUR_PUBLIC_IP/32` form, for the SSH rules. |
| Key pairs | `marwan-dms-source-key.pem` and `marwan-dms-target-key.pem`, one per server. |
| Tags | Every resource tagged `Project=dms-cross-region`. |

**Region note.** The screenshots and the walkthrough use London as the target Region. If your own run uses another Region (for example `us-east-2`), only the Region selector, the target CIDR and the peering direction change; every step reads the same.

**Resource naming**

| Resource | Name |
| --- | --- |
| Source VPC | `marwan-source-vpc` (10.10.0.0/16) |
| Target VPC | `marwan-DMS-vpc` (10.20.0.0/16) |
| Peering connection | `marwan-cross-region-peering` |
| Security groups | `marwan-dms-sg`, `marwan-mysql-source-sg`, `marwan-mysql-target-sg` |
| EC2 instances | `marwan-mysql-source`, `marwan-mysql-target` |
| DMS subnet group / instance | `marwan-dms-subnet-group` / `marwan-dms-replication` |
| DMS endpoints | `marwan-source-endpoint`, `marwan-target-endpoint` |
| Migration task | `marwan-salesdb-full-load-cdc` |
| Assessment bucket | `marwan-dms-assessment-<suffix>` |
| Database / table | `salesdb` / `customers` |
| MySQL users | `dms_source`, `dms_target`, `sales_app` |

Wherever this report shows `REPLACE_WITH_STRONG_PASSWORD`, use your own strong password. No real password appears in this repository or in its screenshots.

**Before you start**

- Check that the two CIDRs do not overlap. Overlapping VPCs cannot be peered.
- Record your public IP; it changes when your connection changes and the SSH rules follow it.
- Keep both `.pem` files; AWS will not let you download them twice.
- Delete everything at the end: a DMS replication instance bills by the hour even when no task is running.

## Cost

The migration uses billable resources in two Regions. Whether DMS falls inside the Free Tier depends on the account's age and plan, so check Billing before starting rather than assuming it is free.

| Resource | What is charged |
| --- | --- |
| EC2 (two instances) | Instance hours for the duration of the run |
| EBS volumes | Storage per GB-month until the volumes are deleted |
| Public IPv4 addresses | An hourly charge per public address while it is attached |
| AWS DMS | Replication instance hours plus allocated storage |
| VPC peering | No hourly fee; cross-Region data transfer is charged per GB |
| CloudWatch | Log ingestion and retention |
| S3 | Assessment report storage and requests |

**Keeping the cost small**

- Use `t3.micro` for both EC2 instances and a Single-AZ `dms.t3.micro` replication instance.
- No NAT Gateway, no Multi-AZ, no extra Availability Zones beyond what the DMS subnet group needs.
- Run the whole walkthrough in one sitting; the replication instance is the largest hourly item.
- Delete every resource the moment the evidence is captured. The cleanup order is in section 09.

For current prices, check the AWS DMS pricing page and the EC2 On-Demand pricing page for both Regions before you start.

## Guide

Thirty steps in five phases. Each phase ends when its checkpoint holds.

### Phase 1 - Networking

Build two isolated networks, join them with a peering connection, add the routes both sides need, and create the three security groups. Nothing here costs money except the public addresses of the later instances.

**Step 1 - Create the source VPC.** Create the network that hosts the source MySQL server and the DMS replication instance.

*Where:* AWS Console > us-east-1 > VPC > Your VPCs > Create VPC > VPC and more

| Setting | Value |
| --- | --- |
| Name tag | marwan-source-vpc |
| IPv4 CIDR | 10.10.0.0/16 |
| Availability Zones | 2 |
| Public / private subnets | 2 / 0 |
| NAT gateways / VPC endpoints | None / None |
| DNS resolution / hostnames | Enabled / Enabled |
| Tag | Project = dms-cross-region |

1. Choose us-east-1 in the Region selector.
2. Open VPC and choose Create VPC > VPC and more.
3. Enter the name and CIDR, set 2 AZs with 2 public subnets, no NAT gateway and no endpoints.
4. Enable DNS resolution and DNS hostnames, add the tag, then create the VPC.
5. Record the VPC ID, both subnet IDs and CIDRs, and the route table ID.

**Expected:** VPC marwan-source-vpc with two public subnets in different Availability Zones, an Internet Gateway and a public route table.

*Why:* DMS needs a subnet group with subnets in at least two AZs, and the database needs a controlled network.

**Common problems**

- A /16 gives room for the two /20 subnets AWS creates and leaves space if you add more later.
- Record the exact subnet CIDRs: the target security group references them in Step 7.

<p align="center"><img src="images/step-01-ff8afd.jpg" alt="The Create VPC workflow for marwan-source-vpc partway through: the VPC, both subnets and the internet gateway exist, and the workflow is attaching the gateway (54%). Wait for it to finish before recording the IDs." width="100%"></p>

*The Create VPC workflow for marwan-source-vpc partway through: the VPC, both subnets and the internet gateway exist, and the workflow is attaching the gateway (54%). Wait for it to finish before recording the IDs.*

**Step 2 - Create the target VPC.** Create the second, independent network in the target Region.

*Where:* AWS Console > eu-west-2 > VPC > Your VPCs > Create VPC > VPC and more

| Setting | Value |
| --- | --- |
| Name tag | marwan-DMS-vpc |
| IPv4 CIDR | 10.20.0.0/16 |
| Availability Zones | 1 |
| Public / private subnets | 1 / 0 |
| NAT gateways / VPC endpoints | None / None |
| DNS resolution / hostnames | Enabled / Enabled |

1. Switch the Region selector to Europe (London) eu-west-2.
2. Create the VPC with the values above.
3. Record the VPC ID, the subnet ID and CIDR, and the route table ID.

**Expected:** VPC marwan-DMS-vpc (10.20.0.0/16) in eu-west-2 with one public subnet.

*Why:* The target database lives in its own network; connectivity is added with peering, not by sharing a VPC.

**Common problems**

- Check the Region selector before clicking create. Creating the VPC in the wrong Region is the most common mistake in this build.

**Step 3 - Create the inter-Region VPC peering connection.** Connect the two VPCs and accept the request on the target side.

*Where:* us-east-1 > VPC > Peering connections > Create peering connection, then eu-west-2 > VPC > Peering connections > Actions > Accept request

| Setting | Value |
| --- | --- |
| Name | marwan-cross-region-peering |
| Requester VPC | marwan-source-vpc (us-east-1) |
| Account | My account |
| Region | Europe (London) eu-west-2 |
| Accepter VPC | marwan-DMS-vpc |

1. In us-east-1 create the peering connection, choosing Another Region and eu-west-2 as the accepter Region.
2. Select marwan-DMS-vpc as the accepter VPC and create the request.
3. Switch to eu-west-2, open Peering connections, select the pending request and accept it.
4. Return to us-east-1 and confirm the status is Active.

**Expected:** Peering connection marwan-cross-region-peering in state Active.

*Why:* DMS in us-east-1 must reach the target MySQL in eu-west-2 over private IPs, without exposing port 3306 to the internet.

**Common problems**

- A connection left in Pending acceptance does nothing. It must be accepted from the target Region.
- Peering does not route traffic by itself; Step 4 adds the routes.

<p align="center"><img src="images/step-03-4839e1.jpg" alt="The request created in N. Virginia: marwan-cross-region-peering, requester CIDR 10.10.0.0/16, accepter Region London (eu-west-2), status Pending Acceptance." width="100%"></p>

*The request created in N. Virginia: marwan-cross-region-peering, requester CIDR 10.10.0.0/16, accepter Region London (eu-west-2), status Pending Acceptance.*

<p align="center"><img src="images/step-03-4e800c.jpg" alt="Accepting the same request from London. The dialog names the requester VPC in us-east-1 and the accepter VPC in eu-west-2; Accept request makes the connection Active." width="100%"></p>

*Accepting the same request from London. The dialog names the requester VPC in us-east-1 and the accepter VPC in eu-west-2; Accept request makes the connection Active.*

**Step 4 - Configure the route tables.** Add a route in each VPC that sends traffic for the other VPC through the peering connection.

*Where:* VPC > Route tables > select the route table > Routes > Edit routes (once in each Region)

| Route table | Route to add |
| --- | --- |
| Source (us-east-1) | 10.20.0.0/16 → peering connection |
| Target (eu-west-2) | 10.10.0.0/16 → peering connection |

1. In us-east-1 open the route table used by the source subnets and choose Edit routes.
2. Add destination 10.20.0.0/16 with target Peering Connection.
3. Switch to eu-west-2 and add 10.10.0.0/16 to the target route table the same way.
4. Confirm neither route shows Blackhole.

**Expected:** Both route tables list the peering route with status Active.

*Why:* A peering connection without routes carries no traffic: each side needs an explicit route to the other CIDR.

**Common problems**

- Blackhole means the peering is not Active or was deleted.
- Repeat the edit for every route table associated with the subnets you use.

<p align="center"><img src="images/step-04-a8d70b.jpg" alt="Source public route table in N. Virginia: 0.0.0.0/0 to the internet gateway, the local 10.10.0.0/16, and 10.20.0.0/16 to the peering connection, all Active." width="100%"></p>

*Source public route table in N. Virginia: 0.0.0.0/0 to the internet gateway, the local 10.10.0.0/16, and 10.20.0.0/16 to the peering connection, all Active.*

<p align="center"><img src="images/step-04-2fe24f.jpg" alt="Target route table in London: the local 10.20.0.0/16, the internet route, and 10.10.0.0/16 pointing at the peering connection, all Active." width="100%"></p>

*Target route table in London: the local 10.20.0.0/16, the internet route, and 10.10.0.0/16 pointing at the peering connection, all Active.*

**Step 5 - Create the DMS security group.** Give the replication instance its own security group with no inbound rules.

*Where:* AWS Console > us-east-1 > EC2 > Security Groups > Create security group

| Setting | Value |
| --- | --- |
| Name | marwan-dms-sg |
| Description | Security group for the DMS replication instance |
| VPC | marwan-source-vpc |
| Inbound rules | None |
| Outbound rules | Allow all (default) |

1. Create the group in the source VPC.
2. Leave inbound empty and keep the default outbound rule.
3. Add the Project tag and create the group.

**Expected:** Security group marwan-dms-sg exists in the source VPC with no inbound rules.

*Why:* DMS opens every connection itself; the databases never connect back to DMS. The group exists so the source security group can reference it by ID.

**Common problems**

- Do not add inbound rules here. Nothing should be able to reach DMS.

**Step 6 - Create the source security group.** Protect the source MySQL server: SSH only from you, MySQL only from DMS.

*Where:* AWS Console > us-east-1 > EC2 > Security Groups > Create security group

| Setting | Value |
| --- | --- |
| Name | marwan-mysql-source-sg |
| VPC | marwan-source-vpc |
| Inbound 1 | SSH, TCP 22, source: My IP (/32) |
| Inbound 2 | MySQL/Aurora, TCP 3306, source: marwan-dms-sg |

1. Create the group in the source VPC.
2. Add an SSH rule whose source is My IP.
3. Add a MySQL/Aurora rule and pick marwan-dms-sg as the source instead of a CIDR.
4. Save the group.

**Expected:** Only two inbound rules exist, and neither uses 0.0.0.0/0.

*Why:* Referencing the DMS security group keeps the rule correct even if the replication instance's private IP changes.

**Common problems**

- Never open 22 or 3306 to 0.0.0.0/0, even briefly: scanners find it in minutes.
- If SSH later times out, your public IP changed and the My IP rule needs updating.

<p align="center"><img src="images/step-06-742e45.jpg" alt="Creating marwan-mysql-source-sg in the source VPC: MySQL/Aurora 3306 sourced from the DMS security group (sg-0ae1f15cd667eab34). The SSH rule still shows Anywhere-IPv4 in this form; narrow it to My IP before saving." width="100%"></p>

*Creating marwan-mysql-source-sg in the source VPC: MySQL/Aurora 3306 sourced from the DMS security group (sg-0ae1f15cd667eab34). The SSH rule still shows Anywhere-IPv4 in this form; narrow it to My IP before saving.*

**Step 7 - Create the target security group.** Protect the target MySQL server and allow DMS in across the peering.

*Where:* AWS Console > eu-west-2 > EC2 > Security Groups > Create security group

| Setting | Value |
| --- | --- |
| Name | marwan-mysql-target-sg |
| VPC | marwan-DMS-vpc |
| Inbound 1 | SSH, TCP 22, source: My IP (/32) |
| Inbound 2 | MySQL/Aurora, TCP 3306, source: source subnet A CIDR |
| Inbound 3 | MySQL/Aurora, TCP 3306, source: source subnet B CIDR |

1. Switch to eu-west-2 and create the group in the target VPC.
2. Add SSH from My IP.
3. Add two MySQL/Aurora rules using the source subnet CIDRs recorded in Step 1.
4. Keep the default outbound rule and save.

**Expected:** Three inbound rules: SSH from your IP and MySQL from both source subnet CIDRs.

*Why:* Security groups are per-VPC, so the DMS group cannot be referenced across Regions; the source subnet CIDRs are the portable equivalent.

**Common problems**

- This lets anything in the source subnets reach 3306. In production use dedicated DMS subnets and narrower rules.
- Use the CIDRs AWS actually assigned, not the ones you planned.

<p align="center"><img src="images/step-07-2cae2d.jpg" alt="marwan-mysql-target-sg after the rules were saved: three inbound rules in the target VPC, SSH on 22 and MySQL/Aurora on 3306 twice, one per source subnet CIDR." width="100%"></p>

*marwan-mysql-target-sg after the rules were saved: three inbound rules in the target VPC, SSH on 22 and MySQL/Aurora on 3306 twice, one per source subnet CIDR.*

### Phase 2 - EC2 provisioning

Two Ubuntu servers, one per Region. Everything after this phase happens over SSH on those servers or in the DMS console.

**Step 8 - Launch the source EC2 instance.** Launch the Ubuntu server that hosts the source MySQL database.

*Where:* AWS Console > us-east-1 > EC2 > Instances > Launch instances

| Setting | Value |
| --- | --- |
| Name | marwan-mysql-source |
| AMI | Ubuntu Server 24.04 LTS (x86_64) |
| Instance type | t3.micro |
| Key pair | marwan-dms-source-key (.pem) |
| VPC / subnet | marwan-source-vpc / public subnet A |
| Auto-assign public IP | Enable |
| Security group | marwan-mysql-source-sg |
| Storage | 8 GiB gp3, encryption enabled |

1. Launch the instance with the values above.
2. Create the key pair in .pem format and store it safely.
3. Record the public IP, the private IP and the instance ID.

**Expected:** Instance marwan-mysql-source is Running with a public and a private IP.

*Why:* The databases run on EC2 rather than RDS, so MySQL is installed and administered directly.

**Common problems**

- Keep the .pem file private; it cannot be downloaded again.
- An 8 GiB volume is enough for this dataset; grow it if you add tables.

**Step 9 - Launch the target EC2 instance.** Launch the second Ubuntu server in the target Region.

*Where:* AWS Console > eu-west-2 > EC2 > Instances > Launch instances

| Setting | Value |
| --- | --- |
| Name | marwan-mysql-target |
| AMI | Ubuntu Server 24.04 LTS (x86_64) |
| Instance type | t3.micro |
| Key pair | marwan-dms-target-key (.pem) |
| VPC / subnet | marwan-DMS-vpc / public subnet |
| Auto-assign public IP | Enable |
| Security group | marwan-mysql-target-sg |
| Storage | 8 GiB gp3, encryption enabled |

1. Switch to eu-west-2 and repeat the launch with the target values.
2. Record the public IP, the private IP and the instance ID.

**Expected:** Instance marwan-mysql-target is Running in eu-west-2.

*Why:* The target must be independent of the source and in a different Region, otherwise the migration proves nothing about cross-Region work.

**Common problems**

- Use a separate key pair per server so a leaked key does not open both.

**Step 10 - Connect to both servers over SSH.** Open one SSH session per server from Windows PowerShell.

*Where:* Local machine > Windows PowerShell

| Setting | Value |
| --- | --- |
| Key folder | C:\keys |
| Source key | marwan-dms-source-key.pem |
| Target key | marwan-dms-target-key.pem |
| User | ubuntu |

```bash
ssh -i C:\keys\marwan-dms-source-key.pem ubuntu@SOURCE_PUBLIC_IP
ssh -i C:\keys\marwan-dms-target-key.pem ubuntu@TARGET_PUBLIC_IP

# If Windows rejects the key permissions
icacls C:\keys\marwan-dms-source-key.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

1. Create the key folder and move both .pem files into it.
2. Connect to the source, answering yes to the host key prompt.
3. Open a second window and connect to the target.

**Expected:** Two terminals, one showing ubuntu@ip-10-10-... and one showing ubuntu@ip-10-20-...

*Why:* Every MySQL change in the next phase is made from these sessions.

**Common problems**

- If SSH times out, check that the My IP rule still matches your current public address.
- Use the ubuntu user, not root or ec2-user.

### Phase 3 - MySQL installation and configuration

Install MySQL 8.0 on both servers, enable row-based binary logging on the source, create the sample database, and create three MySQL accounts: one for DMS on the source, one for DMS on the target, and one for the application.

**Step 11 - Install MySQL on both servers.** Install and start MySQL Server on the source and on the target.

*Where:* SSH terminal on each server

| Setting | Value |
| --- | --- |
| Package | mysql-server (Ubuntu 24.04 repository) |
| Service | mysql, enabled and started |

```sql
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable mysql
sudo systemctl start mysql
sudo mysql -e "SELECT VERSION();"
```

1. Run the commands on the source, then repeat them on the target.
2. Compare the two versions.

**Expected:** SELECT VERSION() returns 8.0.x on both servers.

*Why:* Both ends must run the same major version; a version gap shows up later as migration and validation errors.

**Common problems**

- Different major versions can break validation. Align them before continuing.

**Step 12 - Configure binary logging on the source.** Open MySQL to the private network and switch on row-based binary logging.

*Where:* Source server > /etc/mysql/mysql.conf.d/mysqld.cnf

| Setting | Value |
| --- | --- |
| bind-address | 0.0.0.0 |
| server-id | 101 |
| log_bin | /var/lib/mysql/mysql-bin |
| binlog_format | ROW |
| binlog_row_image | FULL |
| binlog_expire_logs_seconds | 86400 |
| local_infile | 1 |

```sql
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql

sudo mysql
SHOW VARIABLES LIKE 'server_id';
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'binlog_row_image';
SHOW VARIABLES LIKE 'binlog_expire_logs_seconds';
SHOW MASTER STATUS;
```

1. Replace `bind-address = 127.0.0.1` with `0.0.0.0` rather than adding a second line.
2. Add the binary logging settings inside the [mysqld] section.
3. Save, restart MySQL and verify each variable.

**Expected:** server_id 101, log_bin ON, binlog_format ROW, binlog_row_image FULL, retention 86400 seconds.

*Why:* CDC reads the binary log. Without ROW format and a full row image, DMS cannot reconstruct the change it has to apply.

**Common problems**

- A duplicated setting stops MySQL from starting; sudo journalctl -u mysql -n 100 --no-pager shows why.
- Retention must cover the whole full load, or DMS loses the log position before the copy finishes.

**Step 13 - Configure MySQL on the target.** Apply the matching configuration on the target, with its own server ID.

*Where:* Target server > /etc/mysql/mysql.conf.d/mysqld.cnf

| Setting | Value |
| --- | --- |
| bind-address | 0.0.0.0 |
| server-id | 202 |
| log_bin | /var/lib/mysql/mysql-bin |
| binlog_format / binlog_row_image | ROW / FULL |
| binlog_expire_logs_seconds | 86400 |
| local_infile | 1 |

```sql
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql

sudo mysql -e "SHOW VARIABLES LIKE 'local_infile';"
sudo mysql -e "SHOW VARIABLES LIKE 'server_id';"
sudo mysql -e "SHOW VARIABLES LIKE 'have_ssl';"
```

1. Edit the file and set the values above.
2. Restart MySQL and check local_infile, server_id and have_ssl.

**Expected:** server_id 202, local_infile ON, have_ssl YES.

*Why:* DMS loads the full load with LOCAL INFILE, so the target must allow it; SSL keeps the cross-Region connection encrypted.

**Common problems**

- The target server ID must differ from the source (202 against 101).

**Step 14 - Create the source database and sample data.** Create salesdb with a customers table and five rows.

*Where:* Source server > sudo mysql

| Setting | Value |
| --- | --- |
| Database | salesdb |
| Table | customers (primary key, unique email, index on city) |
| Engine | InnoDB |
| Rows | 5 |

```sql
CREATE DATABASE IF NOT EXISTS salesdb;
USE salesdb;

CREATE TABLE customers (
  customer_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(120) NOT NULL,
  city VARCHAR(60) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (customer_id),
  UNIQUE KEY uq_customers_email (email),
  KEY idx_customers_city (city)
) ENGINE=InnoDB;

INSERT INTO customers (first_name,last_name,email,city) VALUES
('Ahmed','Hassan','ahmed@example.com','Cairo'),
('Mona','Ali','mona@example.com','Alexandria'),
('Omar','Khaled','omar@example.com','Giza'),
('Sara','Mohamed','sara@example.com','Cairo'),
('Youssef','Mahmoud','youssef@example.com','Tanta');

SELECT * FROM customers;
SELECT COUNT(*) FROM customers;
```

1. Run the statements in the MySQL console.
2. Capture the output of the verification queries.

**Expected:** COUNT(*) returns 5 and SELECT * lists the five customers.

*Why:* The full load needs existing data to copy, and this table is the baseline every later check compares against.

**Common problems**

- Take the screenshot now: it is the evidence of the source state before anything moved.

**Step 15 - Create the source DMS user.** Create a dedicated MySQL account for DMS on the source.

*Where:* Source server > sudo mysql

| Setting | Value |
| --- | --- |
| User | dms_source@'%' |
| Global privileges | SELECT, REPLICATION SLAVE, REPLICATION CLIENT |
| Database privileges | SELECT on salesdb.* |
| Assessment privileges | SELECT on mysql.user, mysql.db, mysql.tables_priv, mysql.role_edges, performance_schema.replication_connection_status |

```sql
CREATE USER 'dms_source'@'%' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';

GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'dms_source'@'%';
GRANT SELECT ON salesdb.* TO 'dms_source'@'%';
GRANT SELECT ON mysql.user TO 'dms_source'@'%';
GRANT SELECT ON mysql.db TO 'dms_source'@'%';
GRANT SELECT ON mysql.tables_priv TO 'dms_source'@'%';
GRANT SELECT ON mysql.role_edges TO 'dms_source'@'%';
GRANT SELECT ON performance_schema.replication_connection_status TO 'dms_source'@'%';
FLUSH PRIVILEGES;

SHOW GRANTS FOR 'dms_source'@'%';
```

1. Create the user with a strong password.
2. Grant the privileges listed above, then flush and review the grants.

**Expected:** SHOW GRANTS lists the replication privileges, SELECT on salesdb and the read-only assessment grants.

*Why:* DMS must read data and the binary log, and root must never be handed to a service.

**Common problems**

- The '%' host is acceptable only because the security group restricts who can reach 3306.
- The assessment grants are read-only; DMS needs them to check the source before the migration.

<p align="center"><img src="images/step-15-e7f8a4.jpg" alt="SHOW GRANTS for dms_source on the source server: replication privileges globally, SELECT on salesdb, and the read-only grants the premigration assessment uses." width="100%"></p>

*SHOW GRANTS for dms_source on the source server: replication privileges globally, SELECT on salesdb, and the read-only grants the premigration assessment uses.*

<p align="center"><img src="images/step-15-af2fd4.jpg" alt="The same session after FLUSH PRIVILEGES, with the source instance ID, public IP and private IP visible in the footer." width="100%"></p>

*The same session after FLUSH PRIVILEGES, with the source instance ID, public IP and private IP visible in the footer.*

**Step 16 - Create the target database.** Create an empty salesdb on the target and nothing else.

*Where:* Target server > sudo mysql

| Setting | Value |
| --- | --- |
| Database | salesdb |
| Tables | None: DMS creates them during the full load |

```sql
CREATE DATABASE salesdb;
SHOW DATABASES;
USE salesdb;
SHOW TABLES;
```

1. Create the database on the target.
2. Confirm SHOW TABLES returns an empty set.

**Expected:** salesdb exists on the target with no tables.

*Why:* DMS creates the table during the full load; a hand-made table with a different definition would break the copy.

**Common problems**

- Do not create the customers table manually on the target.

**Step 17 - Create the target DMS user.** Create the MySQL account DMS uses to write to the target.

*Where:* Target server > sudo mysql

| Setting | Value |
| --- | --- |
| User | dms_target@'%' |
| salesdb.* privileges | ALTER, CREATE, DROP, INDEX, INSERT, UPDATE, DELETE, SELECT, CREATE TEMPORARY TABLES |
| awsdms_control.* | ALL PRIVILEGES |
| Assessment privileges | SELECT on mysql.user, mysql.db, mysql.tables_priv, mysql.role_edges |

```sql
CREATE USER 'dms_target'@'%' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';

GRANT ALTER, CREATE, DROP, INDEX, INSERT, UPDATE, DELETE, SELECT,
  CREATE TEMPORARY TABLES ON salesdb.* TO 'dms_target'@'%';
GRANT ALL PRIVILEGES ON awsdms_control.* TO 'dms_target'@'%';
GRANT SELECT ON mysql.user TO 'dms_target'@'%';
GRANT SELECT ON mysql.db TO 'dms_target'@'%';
GRANT SELECT ON mysql.tables_priv TO 'dms_target'@'%';
GRANT SELECT ON mysql.role_edges TO 'dms_target'@'%';
FLUSH PRIVILEGES;

SHOW GRANTS FOR 'dms_target'@'%';
```

1. Create the user with a strong password, different from the source one.
2. Grant the privileges, flush and review the grants.

**Expected:** SHOW GRANTS lists the salesdb privileges, ALL on awsdms_control and the assessment grants.

*Why:* The full load creates tables, so DMS needs DDL rights, and it keeps its own bookkeeping in awsdms_control.

**Common problems**

- Use a different password from the source DMS user.

<p align="center"><img src="images/step-17-e3c1fa.jpg" alt="SHOW GRANTS on the target: dms_target with DDL and DML on salesdb plus ALL on awsdms_control, and sales_app limited to SELECT, INSERT, UPDATE and DELETE." width="100%"></p>

*SHOW GRANTS on the target: dms_target with DDL and DML on salesdb plus ALL on awsdms_control, and sales_app limited to SELECT, INSERT, UPDATE and DELETE.*

**Step 18 - Create the application user.** Create a separate account for the application, on both servers.

*Where:* Source and target servers > sudo mysql

| Setting | Value |
| --- | --- |
| User | sales_app@'%' |
| Privileges | SELECT, INSERT, UPDATE, DELETE on salesdb.* |

```sql
CREATE USER 'sales_app'@'%' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE ON salesdb.* TO 'sales_app'@'%';
FLUSH PRIVILEGES;
```

1. Run the statements on the source, then the same statements on the target.

**Expected:** sales_app exists on both servers with DML rights on salesdb.

*Why:* A real application never connects with migration credentials, and the cutover test needs an application identity to prove the target works.

**Common problems**

- On the target salesdb has no tables yet; the grant still succeeds and applies once DMS creates them.

### Phase 4 - DMS infrastructure

Now the DMS objects: subnet group, replication instance, two endpoints and their connection tests. The connection tests are the real proof that the peering, the routes, the security groups and the MySQL configuration all agree.

**Step 19 - Create the DMS replication subnet group.** Tell DMS which subnets it may place its network interface in.

*Where:* AWS Console > us-east-1 > AWS DMS > Subnet groups > Create subnet group

| Setting | Value |
| --- | --- |
| Name | marwan-dms-subnet-group |
| Description | Subnets for the cross-Region migration |
| VPC | marwan-source-vpc |
| Subnets | Source subnet A and source subnet B (different AZs) |

1. Create the subnet group with both source subnets.
2. Wait for the status to show Complete.

**Expected:** Subnet group marwan-dms-subnet-group is listed as Complete.

*Why:* DMS requires subnets in at least two Availability Zones before it can create a replication instance.

**Common problems**

- Both subnets must be in different AZs; the console rejects the group otherwise.

**Step 20 - Create the replication instance.** Create the DMS compute that runs the migration task.

*Where:* AWS Console > us-east-1 > AWS DMS > Replication instances > Create replication instance

| Setting | Value |
| --- | --- |
| Identifier | marwan-dms-replication |
| Instance class | dms.t3.micro (or the smallest available) |
| Engine version | Default recommended |
| Allocated storage | 50 GB |
| Multi-AZ | No (Single-AZ) |
| VPC / subnet group | marwan-source-vpc / marwan-dms-subnet-group |
| Security group | marwan-dms-sg |
| KMS key | Default AWS DMS key |

1. Create the instance with the values above.
2. Wait until the status changes from Creating to Available.

**Expected:** Replication instance marwan-dms-replication shows Available.

*Why:* The instance reads the source and writes the target; it is the only component that needs to reach both databases.

**Common problems**

- Replication instance hours are billable even with no task running. Delete it when the evidence is captured.
- Single-AZ is enough here; Multi-AZ doubles the hourly cost.

**Step 21 - Record the DMS network information.** Confirm where the replication instance was placed.

*Where:* AWS DMS > Replication instances > marwan-dms-replication > Connectivity and security

| Setting | Value |
| --- | --- |
| VPC | marwan-source-vpc |
| Subnet group | marwan-dms-subnet-group |
| Security group | marwan-dms-sg |
| Private IP | record it from the console |

1. Open the instance details and review Connectivity and security.
2. Record the private IP.

**Expected:** The instance sits in the source VPC with marwan-dms-sg attached.

*Why:* Knowing the actual placement avoids chasing the wrong network later.

**Common problems**

- The target security group is built on the source subnet CIDRs, not on this single IP.
- The instance in this run was created with public access enabled. DMS reaches both databases over private IPs, so Publicly accessible can stay No; turn it on only if you have a specific reason.

**Step 22 - Create the source endpoint.** Create the DMS endpoint that points at the source MySQL server.

*Where:* AWS Console > us-east-1 > AWS DMS > Endpoints > Create endpoint

| Setting | Value |
| --- | --- |
| Endpoint identifier | marwan-source-endpoint |
| Endpoint type | Source |
| Engine | MySQL |
| Server name | source EC2 private IP (10.10.x.x) |
| Port | 3306 |
| User name / password | dms_source / its password |
| Database name | salesdb |
| SSL mode | require |

1. Create a source endpoint with the values above.
2. Use the private IP, not the public one.

**Expected:** Endpoint marwan-source-endpoint is listed under Endpoints.

*Why:* DMS needs explicit connection details for each side; the endpoint is where credentials and SSL policy live.

**Common problems**

- The private IP keeps traffic inside the VPC and matches the security group rule.

**Step 23 - Create the target endpoint.** Create the endpoint that points at the target MySQL server in London.

*Where:* AWS Console > us-east-1 > AWS DMS > Endpoints > Create endpoint

| Setting | Value |
| --- | --- |
| Endpoint identifier | marwan-target-endpoint |
| Endpoint type | Target |
| Engine | MySQL |
| Server name | target EC2 private IP (10.20.x.x) |
| Port | 3306 |
| User name / password | dms_target / its password |
| Database name | salesdb |
| SSL mode | require |
| Extra connection attribute | Initstmt=SET FOREIGN_KEY_CHECKS=0; |

1. Create the target endpoint with the values above.
2. Add the extra connection attribute.

**Expected:** Both endpoints are listed under Endpoints.

*Why:* The target endpoint is where the cross-Region path is exercised for the first time.

**Common problems**

- Initstmt only disables foreign key checks inside the DMS session; it does not migrate foreign keys.

**Step 24 - Test the source endpoint.** Prove network, credentials and MySQL settings before running a task.

*Where:* AWS DMS > Endpoints > marwan-source-endpoint > Actions > Test connection

| Setting | Value |
| --- | --- |
| Endpoint | marwan-source-endpoint |
| Replication instance | marwan-dms-replication |

1. Select the endpoint, choose Test connection and pick the replication instance.
2. Wait for the result.

**Expected:** Status: Successful.

*Why:* A failed test costs seconds; a failed full load costs an hour.

**Common problems**

- If it fails, check in order: private IP, source security group, bind-address, MySQL running, credentials.

<p align="center"><img src="images/step-24-f4177c.jpg" alt="Test endpoint connection for marwan-source-endpoint: Successful, run from marwan-dms-replication (engine version 3.5.4)." width="100%"></p>

*Test endpoint connection for marwan-source-endpoint: Successful, run from marwan-dms-replication (engine version 3.5.4).*

**Step 25 - Test the target endpoint.** Prove the peering, the routes and the target security group in one action.

*Where:* AWS DMS > Endpoints > marwan-target-endpoint > Actions > Test connection

| Setting | Value |
| --- | --- |
| Endpoint | marwan-target-endpoint |
| Replication instance | marwan-dms-replication |

```bash
# Optional TCP check from the source server
nc -vz TARGET_PRIVATE_IP 3306
```

1. Run the connection test for the target endpoint.
2. If it fails, check in order: peering Active, both route tables, target security group CIDRs, MySQL running, bind-address, private IP.

**Expected:** Status: Successful for both endpoints.

*Why:* This is the only test that exercises the whole cross-Region path end to end before data moves.

**Common problems**

- A successful nc test only proves TCP; it does not prove TLS or authentication.
- A timeout here is almost always a missing route or a security group that does not cover the source subnet.

<p align="center"><img src="images/step-25-b02099.jpg" alt="Test endpoint connection for marwan-target-endpoint in London: Successful, reached from the replication instance in N. Virginia over the peering connection." width="100%"></p>

*Test endpoint connection for marwan-target-endpoint in London: Successful, reached from the replication instance in N. Virginia over the peering connection.*

### Phase 5 - Premigration assessment

The assessment reads the source and target and reports what would go wrong, before any data moves. It needs an S3 bucket for its reports and an IAM role DMS can assume.

**Step 26 - Create the S3 assessment bucket.** Create a private bucket for the assessment reports.

*Where:* AWS Console > us-east-1 > S3 > Buckets > Create bucket

| Setting | Value |
| --- | --- |
| Bucket name | marwan-dms-assessment-<unique suffix> |
| Region | us-east-1 |
| Object ownership | ACLs disabled |
| Block public access | All enabled |
| Versioning | Disabled |
| Default encryption | SSE-S3 |

1. Create the bucket with a globally unique name.
2. Keep Block all public access enabled and choose SSE-S3.

**Expected:** A private bucket exists in the same Region as the replication instance.

*Why:* DMS writes assessment results as JSON objects, and they must not be public.

**Common problems**

- Bucket names are global; append random digits if the name is taken.

**Step 27 - Use an existing IAM role for the assessment.** Point DMS at a role that can write to the assessment bucket.

*Where:* AWS Console > IAM > Roles

| Setting | Value |
| --- | --- |
| Role | an existing role that trusts dms.amazonaws.com and can write to the bucket |
| IAM changes made | None |

1. Open IAM > Roles and find the role you will use.
2. Note its name and ARN; do not edit its policies.

**Expected:** A role is recorded and attached to the assessment run.

*Why:* The assessment needs to write objects to S3, and creating new policies is outside the scope of this build.

**Common problems**

- If the existing role cannot write to the bucket, the assessment run fails with an S3 access error; use a role that can, or add a bucket policy that allows it.

**Step 28 - Review the role trust relationship.** Confirm, read only, that the role trusts the DMS service.

*Where:* IAM > Roles > the role > Trust relationships

| Setting | Value |
| --- | --- |
| Trusted service | dms.amazonaws.com |
| Action | sts:AssumeRole |
| Edits made | None |

1. Open the Trust relationships tab.
2. Confirm the principal is dms.amazonaws.com with sts:AssumeRole.

**Expected:** The trust policy references dms.amazonaws.com.

*Why:* DMS can only assume a role whose trust policy names the DMS service; without it the assessment cannot start.

**Common problems**

- If the service is missing from the trust policy, DMS cannot use the role. Do not edit a shared role; pick another one.

**Step 29 - Create the task and run the assessment.** Create the Full Load + CDC task without starting it, then run the premigration assessment.

*Where:* AWS Console > us-east-1 > AWS DMS > Database migration tasks > Create task

| Setting | Value |
| --- | --- |
| Task identifier | marwan-salesdb-full-load-cdc |
| Replication instance | marwan-dms-replication |
| Source / target endpoint | marwan-source-endpoint / marwan-target-endpoint |
| Migration type | Migrate existing data and replicate ongoing changes |
| Start task on create | Disabled |
| Target table preparation | Drop tables on target |
| Validation | Enabled |
| CloudWatch logging | Enabled |
| LOB columns | Do not include LOB columns |
| Premigration assessment | Enabled, all assessments, the S3 bucket and the existing role |

```bash
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "include-salesdb-tables",
      "object-locator": { "schema-name": "salesdb", "table-name": "%" },
      "rule-action": "include"
    }
  ]
}
```

1. Create the task with the settings above and leave Start task on create disabled.
2. Paste the table mapping JSON into the JSON editor.
3. Enable the premigration assessment, choose the bucket and the role, then create the task.

**Expected:** Task marwan-salesdb-full-load-cdc exists in a stopped state and an assessment run has started.

*Why:* The assessment findings decide whether the migration can start; starting the task first would waste the run.

**Common problems**

- Use the explicit schema name salesdb in the mapping; a wildcard would pull in system schemas.
- Leaving Start task on create enabled starts moving data before the assessment is reviewed.

**Step 30 - Review the assessment report.** Read the assessment results in the console and in S3.

*Where:* AWS DMS > Database migration tasks > marwan-salesdb-full-load-cdc > Premigration assessments

| Setting | Value |
| --- | --- |
| Statuses | Passed / Warning / Failed / Error / Skipped |
| Report location | the assessment bucket (summary.json and one JSON per assessment) |

1. Wait for the run to finish and open it.
2. Review each assessment and its details.
3. Download the JSON reports from S3 and save them with the rest of the evidence.
4. Fix anything that failed and rerun the assessment from Actions.

**Expected:** Every assessment is Passed, or each warning is understood and accepted.

*Why:* A failed assessment points at a configuration problem that would otherwise surface mid-migration, with data already half copied.

**Common problems**

- Do not start the task while a Failed result is unexplained.
- Warnings about unsupported objects are normal for system schemas; read them before dismissing them.

## Verification and Testing

With both endpoint tests successful and the assessment reviewed, start the task and run these tests in order. Each one has an expected result you can see, not a claim that something worked.

| # | Test | How to verify | Expected result |
| --- | --- | --- | --- |
| 1 | Start Full Load + CDC | Task details > Full load progress and Table statistics | Status goes Starting to Running; full load reaches 100% |
| 2 | Full load on the target | `SELECT COUNT(*) FROM customers;` and `SELECT * FROM customers ORDER BY customer_id;` on the target | 5 rows, identical to the source |
| 3 | Target table structure | `SHOW CREATE TABLE customers;` on both servers | Columns and primary key match; indexes, triggers and foreign keys checked and recreated if missing |
| 4 | DMS validation | Task > Table statistics | salesdb.customers shows Validated with zero failed, pending or suspended records |
| 5 | CDC INSERT | Insert a sixth customer on the source, query the target by email | The new row appears on the target |
| 6 | CDC UPDATE | `UPDATE customers SET city='Giza' WHERE customer_id=2;` on the source | Customer 2 shows Giza on the target |
| 7 | CDC DELETE | `DELETE FROM customers WHERE customer_id=5;` on the source | Customer 5 is gone on the target and the count returns to 5 |
| 8 | Monitoring and latency | Task > CloudWatch metrics | FullLoadProgressPercent 100, TablesLoaded 1, TablesErrored 0, CDC throughput visible, latency drops after apply |
| 9 | Task logs | CloudWatch > Log groups > dms-tasks-marwan-dms-replication | A stream for the task with Source Capture, Target Load, Target Apply, Task Manager and Validation entries |
| 10 | Simulated cutover | Freeze writes on the source, let the changes drain, stop the task, connect as sales_app to the target | The application writes to the target and the source is read-only |

**Test commands**

```sql
-- Test 2: the full load arrived
USE salesdb;
SELECT COUNT(*) FROM customers;
SELECT * FROM customers ORDER BY customer_id;

-- Test 3: structure comparison
SHOW CREATE TABLE customers;
SHOW INDEX FROM customers;

-- Test 5: CDC INSERT (source)
INSERT INTO customers (first_name,last_name,email,city)
VALUES ('Sara','Mansour','sara.mansour@example.com','Cairo');
-- then on the target
SELECT * FROM customers WHERE email='sara.mansour@example.com';

-- Test 6: CDC UPDATE (source)
UPDATE customers SET city='Giza' WHERE customer_id=2;

-- Test 7: CDC DELETE (source)
DELETE FROM customers WHERE customer_id=5;

-- Test 10: cutover
SET GLOBAL super_read_only = ON;
mysql -h TARGET_PRIVATE_IP -u sales_app -p salesdb
SELECT COUNT(*) FROM customers;
```

**Expected row counts through CDC**

| Operation | Source rows | Target rows |
| --- | --- | --- |
| Initial records | 5 | 5 |
| INSERT | 6 | 6 |
| UPDATE | 6 | 6 |
| DELETE | 5 | 5 |

> **The strongest evidence**
> Tests 4 to 7 together prove the migration is live, not just a copy: validation reports no differences, and an INSERT, an UPDATE and a DELETE each reach the target while the task is running.
>
> If validation shows mismatches, check primary keys first: DMS validates row by row and needs a key to match rows.
>

**Structure is not fully automatic.** DMS copies columns and primary keys, but secondary indexes, triggers, foreign keys and the AUTO_INCREMENT counter may need to be recreated on the target. Compare `SHOW CREATE TABLE` output on both servers and add what is missing:

```sql
ALTER TABLE customers ADD UNIQUE KEY uq_customers_email (email);
ALTER TABLE customers ADD KEY idx_customers_city (city);
ALTER TABLE customers MODIFY customer_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT;
SELECT MAX(customer_id) FROM customers;      -- 5
ALTER TABLE customers AUTO_INCREMENT = 6;    -- only if MAX is 5
```

## Troubleshooting

The failures below are the ones this build actually produces. Almost all of them are one of three things: a route, a security group rule, or a MySQL setting.

| Problem | Likely cause | Fix |
| --- | --- | --- |
| SSH connection timeout | Wrong IP, or the SSH rule no longer matches your address | Check the public IP and the My IP /32 rule |
| Cannot connect to MySQL | Service stopped | `sudo systemctl status mysql` |
| Connection refused on 3306 | bind-address still 127.0.0.1 | Set 0.0.0.0 and restart MySQL |
| Source endpoint test failed | Wrong private IP or password | Recheck the endpoint values |
| Target endpoint test timeout | Missing route or security group rule | Check the peering, both route tables and the target rules |
| Access denied for user | Missing grants | `SHOW GRANTS FOR 'dms_source'@'%';` |
| CDC not working | Binary logging disabled | `SHOW VARIABLES LIKE 'log_bin';` |
| CDC error on start | Wrong binlog format | `binlog_format = ROW` |
| CDC loses the log position | Logs expire before the full load ends | Raise `binlog_expire_logs_seconds` |
| Full load failed | dms_target lacks DDL or DML privileges | Review the grants on the target |
| Duplicate key error | Leftover data on the target | Use Drop tables on target, or clean the target |
| Validation mismatch | Data differences or missing primary key | Check Table statistics and the table keys |
| Assessment failed | IAM role or MySQL grants | Review the role trust policy and the assessment grants |
| S3 report missing | Wrong bucket or role | Check the bucket Region and the role's write access |
| CloudWatch logs missing | Logging disabled on the task | Enable logging in the task settings |
| High CDC latency | Source, target, instance or network bottleneck | Compare CDCLatencySource with CDCLatencyTarget |
| Task stops on memory | Replication instance too small | Use a larger instance class |
| SSL connection fails | SSL not available on the server | `SHOW VARIABLES LIKE 'have_ssl';` |

**Diagnostic commands**

```sql
# On either EC2 server
sudo systemctl status mysql --no-pager
sudo journalctl -u mysql -n 100 --no-pager
sudo ss -lntp | grep 3306
ip route
nc -vz TARGET_PRIVATE_IP 3306

# In the MySQL console
SHOW MASTER STATUS;
SHOW GRANTS FOR 'dms_source'@'%';
```

## Best Practices

- Never expose SSH or MySQL to 0.0.0.0/0. Reference security groups where you can and exact CIDRs where you cannot.
- Give DMS its own least-privilege MySQL users on each side, and give the application a different account again.
- Test both endpoints and read the premigration assessment before starting the task. Both are cheap; a half-finished full load is not.
- Confirm `binlog_format = ROW`, `binlog_row_image = FULL` and a retention window longer than the full load.
- Compare `SHOW CREATE TABLE` on both sides: secondary indexes, foreign keys, triggers and AUTO_INCREMENT are not guaranteed to arrive.
- Keep the MySQL major version identical on both servers.
- In production, use dedicated DMS subnets, narrower rules and a Multi-AZ replication instance.
- Tag every resource and delete everything when the evidence is captured; the replication instance bills by the hour.
- Never put passwords, keys or account identifiers in screenshots, the README or the report.

## Cleanup

Save the evidence first: the assessment JSON files, the task logs and the screenshots. Then delete in this order, so nothing is left holding a network interface or a public address.

| # | Resource | Action |
| --- | --- | --- |
| 1 | Migration task | Stop it, wait for Stopped, then delete |
| 2 | DMS endpoints | Delete marwan-source-endpoint and marwan-target-endpoint |
| 3 | Replication instance | Delete marwan-dms-replication and wait for it to disappear |
| 4 | Subnet group | Delete marwan-dms-subnet-group |
| 5 | Peering routes | Remove 10.20.0.0/16 from the source route table and 10.10.0.0/16 from the target route table |
| 6 | Peering connection | Delete marwan-cross-region-peering |
| 7 | EC2 instances | Terminate both, then check for leftover EBS volumes |
| 8 | Security groups | Delete marwan-dms-sg, marwan-mysql-source-sg and marwan-mysql-target-sg |
| 9 | VPCs | Delete the subnets, detach and delete the Internet Gateways, then delete both VPCs |
| 10 | S3 bucket | Save the reports, empty the bucket, then delete it |
| 11 | CloudWatch logs | Delete the dms-tasks log group after saving the streams |
| 12 | IAM | Nothing to delete: no policy or role was created for this build |
| 13 | Final check | No EC2 instances, volumes, snapshots, Elastic IPs, DMS resources, peerings or buckets remain |

> **Billing check**
> Open Billing and Cost Management > Cost Explorer, group by service and look at EC2, DMS, EBS, VPC, CloudWatch and S3. Billing data lags by hours, so a recent charge does not prove a resource still exists.
>

## Repository Structure

```bash
.
    README.md                full walkthrough, screenshots and checklists
    .gitignore               keys, .env and editor files
    images/
        banner.png           repository banner
        architecture.png     architecture diagram
        step-01-*.jpg        source VPC creation workflow
        step-03-*.jpg        peering request and acceptance (two shots)
        step-04-*.jpg        route tables in both Regions
        step-06-*.jpg        source security group creation
        step-07-*.jpg        target security group rules
        step-15-*.jpg        MySQL grants for the DMS user (source)
        step-17-*.jpg        MySQL grants on the target
        step-24-*.jpg        source endpoint connection test
        step-25-*.jpg        target endpoint connection test
    docs/
        AWS-DMS-Report.pdf   the full report
        AWS-DMS-Report.docx  the same report, editable
```

Every screenshot was taken during the build. Account identifiers and owner IDs are covered; passwords never appear in text or in an image. Where a step has no screenshot, the report states the expected result instead of claiming a result.

## References

- AWS DMS User Guide: [What is AWS Database Migration Service?](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- AWS DMS User Guide: [Best practices for AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_BestPractices.html)
- AWS DMS User Guide: [Using table mapping rules](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TableMapping.html)
- AWS DMS User Guide: [Premigration assessments](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.AssessmentReport.html)
- Amazon VPC: [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- MySQL 8.0 Reference Manual: [The binary log](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)

Prices, quotas and console labels change; check the current AWS documentation and the pricing pages for both Regions before you run this yourself.

---

Built with AWS DMS, MySQL 8.0, EC2 and VPC peering across two Regions. The screenshots come from the build itself; account identifiers are covered and no password appears in the repository.
