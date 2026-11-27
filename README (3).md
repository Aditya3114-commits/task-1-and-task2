# Task 1: Web Application Deployment with Amazon RDS

**Participant Name:** YOUR NAME
**Competition ID:** YOUR ID
**Region:** us-east-1 (N. Virginia)

## 1. Business Scenario

A company wants to host its web application on an Amazon EC2 instance and store customer information in Amazon RDS. The application must be publicly accessible, while the database must stay private and accept connections only from the application server.

## 2. Architecture

```mermaid
flowchart TB
    Internet(("Internet"))
    subgraph VPC["company-vpc  10.0.0.0/16"]
        IGW["Internet Gateway<br/>company-igw"]
        subgraph PUB["Public Subnet  10.0.1.0/24  (AZ a)"]
            EC2["Ubuntu EC2 + Apache<br/>SG: projectsecurity<br/>HTTP 80 / SSH 22"]
        end
        subgraph PRIV["Private Subnets  10.0.2.0/24 (AZ a) and 10.0.3.0/24 (AZ b)"]
            RDS[("Amazon RDS MySQL<br/>projectdatabase<br/>SG: rdsprojectsecurity<br/>Public access: No")]
        end
    end
    Internet -->|"HTTP 80"| IGW
    IGW --> EC2
    EC2 -->|"TCP 3306  (SG to SG)"| RDS
    Internet -. "no direct access" .-> RDS
```

### Request flow

```mermaid
sequenceDiagram
    actor User as User (Browser)
    participant EC2 as EC2 + Apache (public subnet)
    participant RDS as RDS MySQL (private subnet)
    User->>EC2: HTTP request on port 80
    EC2-->>User: Custom HTML page (name + competition ID)
    EC2->>RDS: MySQL query on port 3306
    RDS-->>EC2: customers table records
    Note over RDS: Accepts connections only from the EC2 security group
```

### Deployment flowchart

```mermaid
flowchart TD
    A["Create VPC 10.0.0.0/16"] --> B["Create public subnet and 2 private subnets in 2 AZs"]
    B --> C["Create and attach Internet Gateway"]
    C --> D["Public route table: 0.0.0.0/0 to IGW"]
    D --> E["Create security groups: projectsecurity and rdsprojectsecurity"]
    E --> F["Launch Ubuntu EC2 in public subnet"]
    F --> G["Install Apache and publish custom HTML page"]
    G --> H["Create DB subnet group with the 2 private subnets"]
    H --> I["Create RDS MySQL, public access disabled"]
    I --> J["Connect from EC2 with mysql client"]
    J --> K["Create company_db and customers table"]
    K --> L["Insert 2 or more records and retrieve them"]
    L --> M(["Verify expected outcome"])
```

## 3. Resources Created

| Resource | Name | Configuration |
|---|---|---|
| VPC | company-vpc | CIDR `10.0.0.0/16`, DNS hostnames enabled |
| Public subnet | public-subnet | `10.0.1.0/24`, AZ a, auto-assign public IP on |
| Private subnet 1 | private-subnet-1 | `10.0.2.0/24`, AZ a |
| Private subnet 2 | private-subnet-2 | `10.0.3.0/24`, AZ b |
| Internet Gateway | company-igw | Attached to company-vpc |
| Public route table | public-rt | `0.0.0.0/0` to Internet Gateway, associated with public-subnet |
| Private route table | private-rt | Local route only, associated with both private subnets |
| EC2 security group | projectsecurity | HTTP 80 from `0.0.0.0/0`, SSH 22 from My IP |
| RDS security group | rdsprojectsecurity | MySQL 3306 only from `projectsecurity` |
| EC2 instance | web-server | Ubuntu, `t2.micro`, public subnet |
| DB subnet group | company-db-subnet-group | private-subnet-1 and private-subnet-2 |
| RDS instance | projectdatabase | MySQL, Public access **No** |

## 4. Implementation Steps

### Step 1: Create the VPC
VPC Console, Create VPC, VPC only. Name `company-vpc`, CIDR `10.0.0.0/16`. Enable DNS hostnames.

![VPC](screenshots/01-vpc.png)

### Step 2: Create the subnets
One public subnet and two private subnets in two different Availability Zones (required for an RDS subnet group). Auto-assign public IPv4 is enabled only on the public subnet.

![Subnets](screenshots/02-subnets.png)

### Step 3: Internet Gateway and route tables
Created `company-igw`, attached it to `company-vpc`, then created `public-rt` with the route `0.0.0.0/0` to the Internet Gateway and associated it with the public subnet only. The private subnets use a separate route table with no internet route.

![Internet Gateway](screenshots/03-igw.png)
![Public route table](screenshots/04-public-route-table.png)

### Step 4: Security groups
- `projectsecurity`: HTTP 80 from anywhere, SSH 22 from my IP
- `rdsprojectsecurity`: MySQL/Aurora 3306 with source set to the `projectsecurity` security group (not an IP range)

![EC2 security group](screenshots/05-ec2-sg.png)
![RDS security group](screenshots/06-rds-sg.png)

### Step 5: Launch the EC2 instance
Ubuntu 22.04 LTS, `t2.micro`, `company-vpc`, public subnet, auto-assign public IP enabled, security group `projectsecurity`, key pair `practice.pem`.

![EC2 instance](screenshots/07-ec2-instance.png)

### Step 6: Install Apache and publish the custom page

```bash
ssh -i practice.pem ubuntu@<EC2_PUBLIC_IP>

sudo apt update
sudo apt install -y apache2
sudo systemctl enable --now apache2

sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Web Application Deployment</title></head>
<body style="font-family:Arial;text-align:center;margin-top:80px;">
  <h1>Web Application Deployment with Amazon RDS</h1>
  <h2>Participant Name: YOUR NAME</h2>
  <h2>Competition ID: YOUR ID</h2>
</body>
</html>
EOF
```

The page is reachable at `http://<EC2_PUBLIC_IP>`.

![Web page](screenshots/08-web-page.png)

### Step 7: Create the RDS MySQL database
1. Created the DB subnet group `company-db-subnet-group` using the two private subnets (two AZs).
2. Created the MySQL database `projectdatabase` in `company-vpc` with the DB subnet group.
3. **Public access: No**, security group: `rdsprojectsecurity`.

![RDS connectivity](screenshots/09-rds-connectivity.png)

### Step 8: Connect from EC2 and create the data

```bash
sudo apt install -y mysql-client
mysql -h projectdatabase.cqvea6gyc2i6.us-east-1.rds.amazonaws.com -u admin -p
```

```sql
CREATE DATABASE company_db;
USE company_db;

CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    city VARCHAR(50)
);

INSERT INTO customers (name, email, city) VALUES
('Rahul Sharma', 'rahul@example.com', 'Pune'),
('Anita Desai', 'anita@example.com', 'Mumbai');

SELECT * FROM customers;
```

![MySQL output](screenshots/10-mysql-select.png)

## 5. Verification

| Requirement | Evidence | Result |
|---|---|---|
| Web page reachable on the EC2 public endpoint | Browser screenshot | Pass |
| EC2 can connect to the private RDS database | `mysql` login from EC2 | Pass |
| Customer records inserted and retrieved | `SELECT * FROM customers;` output | Pass |
| Database is not publicly accessible | RDS shows Publicly accessible: **No** | Pass |
| Port 3306 allowed only from the EC2 security group | `rdsprojectsecurity` inbound rule | Pass |

## 6. Issues Faced and Fixes

| Issue | Cause | Fix |
|---|---|---|
| "A valid resource id has to be specified" for the Internet Gateway | VPC or IGW target not selected from the dropdown | Selected the actual `vpc-` and `igw-` IDs from the lists |
| `mysql -h <RDS_ENDPOINT>` returned "No such file or directory" | Typed the placeholder with angle brackets literally | Used the real endpoint without `<` `>` |
| `ERROR 1045 Access denied for user 'admin'` | Wrong master password (network path was fine) | Reset the master password in RDS, Modify, Apply immediately |

## 7. Clean Up

Delete in this order to avoid charges: RDS database, EC2 instance, then the VPC (removes subnets, IGW and route tables).

## 8. Security Notes

- The database is in private subnets with no internet route and public access disabled.
- The RDS security group references the EC2 **security group**, not an IP range.
- No credentials or key files (`.pem`) are stored in this repository.
