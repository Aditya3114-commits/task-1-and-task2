# Task 2: Secure Three-Tier AWS Architecture

**Participant Name:** YOUR NAME
**Competition ID:** YOUR ID
**Region:** us-east-1 (N. Virginia)

## 1. Business Scenario

An e-commerce company wants to separate its web, application and database layers to improve security. Public users must reach only the web layer. The application and database layers must not be directly accessible from the internet.

This task extends the VPC built in [Task 1](../Task1/README.md).

## 2. Architecture

```mermaid
flowchart TB
    User(("Internet User"))
    subgraph VPC["company-vpc  10.0.0.0/16"]
        IGW["Internet Gateway"]
        subgraph WEB["WEB TIER - public-subnet  10.0.1.0/24"]
            W["web-server (Apache)<br/>SG: projectsecurity"]
            NAT["NAT Gateway<br/>company-nat"]
        end
        subgraph APP["APP TIER - app-subnet  10.0.4.0/24  (private)"]
            A["app-server  port 8080<br/>SG: appsecurity<br/>No public IP"]
        end
        subgraph DB["DB TIER - private subnets  10.0.2.0/24 and 10.0.3.0/24"]
            R[("Amazon RDS MySQL<br/>SG: rdsprojectsecurity<br/>Not public")]
        end
    end
    User -->|"HTTP 80"| IGW
    IGW --> W
    W -->|"TCP 8080"| A
    A -->|"TCP 3306"| R
    W -. "SSH 22 (bastion)" .-> A
    A -. "outbound only (apt)" .-> NAT
    NAT -.-> IGW
```

Traffic flow: **Internet, web (80), app (8080), database (3306)**. Each tier accepts traffic only from the tier directly before it.

### Security decision flow

```mermaid
flowchart TD
    S["Incoming connection"] --> Q{"Which tier is the target?"}
    Q -->|"Web tier"| W1{"TCP port 80?"}
    W1 -->|Yes| OK1["ALLOWED"]
    W1 -->|No| X1["BLOCKED"]
    Q -->|"App tier"| A1{"Source is projectsecurity<br/>and port 8080 or 22?"}
    A1 -->|Yes| OK2["ALLOWED"]
    A1 -->|No| X2["BLOCKED"]
    Q -->|"Database tier"| D1{"Source is appsecurity<br/>and port 3306?"}
    D1 -->|Yes| OK3["ALLOWED"]
    D1 -->|No| X3["BLOCKED"]
    classDef ok fill:#d4edda,stroke:#28a745,color:#000
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#000
    class OK1,OK2,OK3 ok
    class X1,X2,X3 bad
```

### Deployment flowchart

```mermaid
flowchart TD
    A["Start: Task 1 VPC, web server and RDS"] --> B["Create app-subnet 10.0.4.0/24 (private)"]
    B --> C["Create NAT Gateway in public subnet"]
    C --> D["Create app-rt: 0.0.0.0/0 to NAT, associate with app-subnet"]
    D --> E["Create appsecurity: 8080 and 22 from projectsecurity"]
    E --> F["Edit rdsprojectsecurity: remove web rule, allow 3306 from appsecurity"]
    F --> G["Launch app-server in app-subnet, no public IP"]
    G --> H["Connect through bastion host with ssh -J"]
    H --> I["Install packages and start app on port 8080"]
    I --> J["Verify allowed traffic: web to app, app to RDS"]
    J --> K["Verify blocked traffic: internet, web to RDS, wrong ports"]
    K --> L(["Segmented three-tier architecture complete"])
```

## 3. Tier Summary

| Tier | Subnet | Resource | Security group | Public? |
|---|---|---|---|---|
| Web | public-subnet `10.0.1.0/24` | web-server (EC2, Apache) | `projectsecurity` | Yes |
| Application | app-subnet `10.0.4.0/24` | app-server (EC2, port 8080) | `appsecurity` | No |
| Database | private-subnet-1 and private-subnet-2 | projectdatabase (RDS MySQL) | `rdsprojectsecurity` | No |

## 4. Security Group Rules

**projectsecurity (web tier)**

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | `0.0.0.0/0` |
| SSH | 22 | My IP (bastion access) |

**appsecurity (application tier)**

| Type | Port | Source |
|---|---|---|
| Custom TCP | 8080 | `projectsecurity` |
| SSH | 22 | `projectsecurity` (bastion access only) |

**rdsprojectsecurity (database tier)**

| Type | Port | Source |
|---|---|---|
| MySQL/Aurora | 3306 | `appsecurity` only |

The old rule allowing the web tier to reach the database was **removed**, so the web tier cannot talk to RDS directly.

![Web SG](screenshots/01-web-sg.png)
![App SG](screenshots/02-app-sg.png)
![DB SG](screenshots/03-db-sg.png)

## 5. Implementation Steps

### Step 1: Create the application subnet
`app-subnet`, CIDR `10.0.4.0/24`, in the same Availability Zone as the public subnet, with auto-assign public IP **disabled**.

![App subnet](screenshots/04-app-subnet.png)

### Step 2: NAT Gateway for outbound access
Created `company-nat` in the **public** subnet with an Elastic IP, so the private app server can install packages without being reachable from the internet.

![NAT Gateway](screenshots/05-nat-gateway.png)

### Step 3: Route table for the app subnet
Created `app-rt` with `0.0.0.0/0` to the NAT Gateway and associated it with `app-subnet` only. The database subnets keep a local-only route table.

![App route table](screenshots/06-app-route-table.png)

### Step 4: Security groups
Created `appsecurity` in `company-vpc` and updated `rdsprojectsecurity` as shown in section 4.

### Step 5: Launch the application server
Ubuntu EC2 instance `app-server` in `app-subnet`, security group `appsecurity`, **no public IP** (private IP `10.0.4.185`).

![App server](screenshots/07-app-server.png)

### Step 6: Management access through a bastion host
The private instance is managed by jumping through the web server (controlled bastion host):

```powershell
ssh -i .\Downloads\practice.pem -J ubuntu@<WEB_PUBLIC_IP> ubuntu@10.0.4.185
```

![Bastion SSH](screenshots/08-bastion-ssh.png)

### Step 7: Set up the application tier on port 8080

```bash
sudo apt update
sudo apt install -y python3 mysql-client

sudo mkdir -p /opt/app && cd /opt/app
echo "<h1>Application Tier Response - app-server</h1>" | sudo tee index.html

sudo tee /etc/systemd/system/appsvc.service > /dev/null <<'EOF'
[Unit]
Description=Demo App Tier
After=network.target

[Service]
WorkingDirectory=/opt/app
ExecStart=/usr/bin/python3 -m http.server 8080
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now appsvc
curl -I http://localhost:8080
```

![App service running](screenshots/09-app-service.png)

## 6. Verification of Tier Communication

### Allowed traffic

| Test | Run from | Command | Result |
|---|---|---|---|
| Public web page | Browser | `http://<WEB_PUBLIC_IP>` | Works |
| Web to app (8080) | web-server | `curl http://10.0.4.185:8080` | Works |
| App to database (3306) | app-server | `mysql -h <RDS_ENDPOINT> -u admin -p -e "USE company_db; SELECT * FROM customers;"` | Works |

![Web to app](screenshots/10-web-to-app.png)
![App to RDS](screenshots/11-app-to-rds.png)

### Blocked traffic

| Test | Run from | Command | Result |
|---|---|---|---|
| Internet to app server | Laptop | `curl.exe --max-time 5 http://10.0.4.185:8080` | Blocked (private IP, no public address) |
| Internet to RDS | Laptop | `Test-NetConnection <RDS_ENDPOINT> -Port 3306` | Blocked (not publicly accessible) |
| Web to RDS directly | web-server | `mysql -h <RDS_ENDPOINT> -u admin -p --connect-timeout=5` | Blocked (timeout) |
| Web to app on wrong port | web-server | `curl --max-time 5 http://10.0.4.185:80` | Blocked (timeout) |

![Blocked: internet to app](screenshots/12-blocked-internet-app.png)
![Blocked: internet to RDS](screenshots/13-blocked-internet-rds.png)
![Blocked: web to RDS](screenshots/14-blocked-web-rds.png)
![Blocked: wrong port](screenshots/15-blocked-wrong-port.png)

## 7. Expected Outcome: Achieved

- Internet users can reach **only the web tier** (port 80).
- The web tier reaches the application tier **only on port 8080**.
- **Only the application tier** can connect to the private database (port 3306).
- The application and database tiers have **no public IP** and no direct internet exposure.
- The private application server is managed through a bastion host.

## 8. Issues Faced and Fixes

| Issue | Cause | Fix |
|---|---|---|
| `ssh: unknown option -- j` | Jump host flag is case-sensitive | Used capital `-J` |
| SSH to the bastion timed out while port 80 worked | The "My IP" SSH rule held an old public IP | Re-selected **My IP** in `projectsecurity` |
| `curl localhost:8080` failed right after starting the service | Ran before the service finished binding | Re-ran `curl` after the service was active |

## 9. Clean Up

To avoid charges, delete in this order: RDS database, both EC2 instances, **NAT Gateway** (then release its Elastic IP), then the VPC.

## 10. Security Notes

- Security groups reference **other security groups**, not IP ranges, to enforce tier-to-tier access.
- No rule in `appsecurity` or `rdsprojectsecurity` uses `0.0.0.0/0`.
- The NAT Gateway allows outbound traffic only. It does not allow inbound connections from the internet.
- No credentials or key files (`.pem`) are stored in this repository.
