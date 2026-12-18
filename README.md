# 🚀 AWS EC2 Web Server with Application Load Balancer

## 📌 Project Overview

This project demonstrates how to deploy and host a static website using **Amazon EC2, Apache Web Server, and Application Load Balancer (ALB)**.

The Application Load Balancer receives incoming HTTP traffic and forwards requests to a registered EC2 instance through a Target Group.

The Target Group uses health checks to monitor the availability of the EC2 web server.

## 🏗️ Architecture

```text
              User / Browser
                    |
                    v
        Application Load Balancer
               (HTTP : 80)
                    |
                    v
               Target Group
             (Health Checks)
                    |
                    v
              EC2 Instance
             (Amazon Linux)
                    |
                    v
            Apache Web Server
                    |
                    v
                Website
```

## 🛠️ Technologies & AWS Services

| Technology / Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the web server |
| Application Load Balancer | Distributes incoming HTTP traffic |
| Target Groups | Routes requests to registered targets |
| Security Groups | Controls inbound and outbound traffic |
| Amazon Linux | Operating system |
| Apache HTTP Server | Hosts the website |
| Git & GitHub | Version control and project storage |

## ⚙️ Implementation Steps

### 1. Launch EC2 Instance
- Launched an Amazon Linux EC2 instance.
- Configured the required Security Group.
- Allowed HTTP traffic on port 80.

### 2. Install Apache Web Server

Executed the following commands:

```bash
sudo dnf install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 3. Create a Website

Created an HTML webpage inside:

```text
/var/www/html/index.html
```

Tested the website using:

```bash
curl http://localhost
```

### 4. Configure Security Groups

**ALB Security Group (alb-sg)**

- HTTP — Port 80
- Source — 0.0.0.0/0

**EC2 Security Group (ec2-web-sg)**

- HTTP — Port 80
- Source — ALB Security Group
- SSH — Port 22
- Source — My IP

### 5. Create Target Group
- Created a Target Group.
- Selected EC2 instance as the target.
- Configured HTTP on port 80.
- Configured health check path as `/`.

### 6. Create Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured HTTP listener on port 80.
- Forwarded requests to the Target Group.

### 7. Verify Target Health

Checked the Target Group health status.

**Expected status: Healthy**

### 8. Access the Website

Copied the Application Load Balancer DNS name and accessed the website through a browser.

## ✅ Project Result

Successfully deployed and accessed a website using:

- Amazon EC2
- Apache Web Server
- Application Load Balancer
- Target Group Health Checks

The website was successfully accessed through the ALB DNS endpoint.

## 📚 Key Learnings

- Understanding Amazon EC2 instances.
- Installing and configuring Apache.
- Configuring AWS Security Groups.
- Understanding Application Load Balancer.
- Registering EC2 instances with Target Groups.
- Understanding ALB health checks.
- Using Git and GitHub for version control.

## 🚀 Future Enhancements

- Add multiple EC2 instances.
- Demonstrate traffic distribution across multiple servers.
- Configure EC2 Auto Scaling.
- Implement HTTPS using an SSL/TLS certificate.
- Automate infrastructure provisioning using Terraform.

---

**Project Status:** Successfully Completed ✅

**Author:** Hari Haran
