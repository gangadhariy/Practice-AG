# AWS Auto Scaling Group with NGINX Dashboard

This project demonstrates a production-style AWS Auto Scaling setup using:

- EC2 Launch Templates
- Auto Scaling Groups (ASG)
- Application Load Balancer (ALB)
- Target Groups
- CloudWatch Dynamic Scaling Policies
- SNS Notifications
- NGINX Automated Deployment
- EC2 Metadata Dashboard

The provided shell script automatically installs NGINX and deploys a dynamic dashboard page showing:

- Private IP of current EC2 instance
- Public IP of current EC2 instance
- Auto Scaling Group information
- Target Group explanation
- Launch Template explanation
- Dynamic Scaling explanation
- Health Check explanation

---

# Architecture

```text
User Traffic
     ↓
Application Load Balancer
     ↓
Target Group
     ↓
Auto Scaling Group
     ↓
EC2 Instances (NGINX Dashboard)
```

When traffic increases:

- CPU utilization increases
- CloudWatch monitors CPU threshold
- Auto Scaling launches new EC2 instances
- Load Balancer routes traffic to healthy instances

When traffic decreases:

- CPU utilization drops
- Auto Scaling terminates extra instances

---

# Project Files

```text
nginx.sh
README.md
```

---

# Step 1: Create Launch Template

Go to AWS Console:

**EC2 → Launch Templates → Create Launch Template**

Configure:

### Basic Configuration

- Template Name:
`Practice-LT`

- AMI:
Ubuntu 24/26 LTS

- Instance Type:
`t2.micro`

- Key Pair:
Select your PEM key

- Security Group:
Allow:

- SSH → Port 22
- HTTP → Port 80

---

### Advanced Details

Metadata Version:

Enable:

```text
IMDSv2 Required
```

---

### User Data

Paste contents of:

```bash
nginx.sh
```

Create Launch Template.

---

# Step 2: Create Auto Scaling Group

Go to:

**EC2 → Auto Scaling Groups → Create**

Choose:

```text
Launch Template → Practice-LT
```

Name:

```text
Practice-AG
```

---

# Step 3: Select Network

Choose:

- Default VPC
- Minimum 2 Availability Zones

Example:

- us-east-1a
- us-east-1b

---

# Step 4: Create Load Balancer and Target Group

Choose:

```text
Create new load balancer
```

Type:

```text
Application Load Balancer
```

Listener:

```text
HTTP : 80
```

Target Group:

```text
Create new target group
```

Health Check Path:

```text
/
```

---

# Step 5: Configure Capacity

Recommended:

```text
Minimum: 2
Desired: 2
Maximum: 4
```

---

# Step 6: Configure Dynamic Scaling Policy

Policy Type:

```text
Target Tracking Scaling
```

Metric:

```text
Average CPU Utilization
```

Target Value:

```text
50%
```

Warmup:

```text
300 seconds
```

Scale In:

```text
Enabled
```

This means:

- CPU > 50% → Scale Out
- CPU < 50% → Scale In

---

# Step 7: Configure SNS Notifications

Create SNS Topic:

Example:

```text
My-SNS-topic
```

Subscribe email.

Attach to Auto Scaling notifications.

You will receive alerts when:

- EC2 launches
- EC2 terminates
- Scaling activities occur

---

# Step 8: Test Deployment

Open Load Balancer DNS:

```text
http://your-load-balancer-dns
```

Dashboard should display:

- Current Host Private IP
- Current Host Public IP
- Auto Scaling Dashboard

Refresh page multiple times to see traffic routed to different EC2 instances.

---

# Step 9: Test Auto Scaling

SSH into EC2:

```bash
ssh -i key.pem ubuntu@public-ip
```

Install stress:

```bash
sudo apt install stress -y
```

Generate CPU load:

```bash
stress --cpu 4 --timeout 900s
```

Monitor:

```bash
top
```

CPU should rise above 50%.

AWS will:

- Trigger CloudWatch alarm
- Launch new EC2 instance
- Register it in target group
- Start load balancing traffic

---

# Stop Stress Test

```bash
pkill -9 stress
```

---

# Verify Scaling

Check:

**EC2 → Auto Scaling Group → Activity History**

Expected events:

```text
Launching a new EC2 instance
Terminating EC2 instance
Scaling activity successful
```

---

# Features Demonstrated

- Immutable Infrastructure
- Infrastructure Automation
- Dynamic Horizontal Scaling
- High Availability
- Load Balancing
- Health Monitoring
- CloudWatch Metrics
- SNS Alerting
- Launch Template Versioning

---

# Technologies Used

- AWS EC2
- AWS Auto Scaling
- AWS ALB
- AWS Target Groups
- AWS CloudWatch
- AWS SNS
- Ubuntu
- NGINX
- Bash
- IMDSv2 Metadata API

---

# Author

DevOps Practice Project  
Built for learning production-style AWS Auto Scaling deployment