# 3-Tier-Application-using-Docker-Containers-on-AWS-EC2
Frontend (Apache, port 80), Backend (Node.js, port 3000), and Database (MySQL, port 3306). Demonstrates container linking, Dockerfiles, and deployment on AWS with verification screenshots.
# Intermediate Virtualization – 3-Tier App using Containers on AWS

##  Overview
This project demonstrates deploying a **3-Tier Application** using **Docker containers** on an **AWS EC2 instance**.  
The architecture includes:  
- **Frontend:** Apache (Port 80)  
- **Backend:** Node.js (Port 3000)  
- **Database:** MySQL (Port 3306)  

The project highlights containerization, networking, and integration of multiple tiers in a cloud environment.

---

##  Equipment & Tools
- Windows PC with VMware + SSH client  
- AWS Account with EC2 (Ubuntu 22.04) instance  
- Docker Engine installed on EC2  
- Node.js + npm for backend development  
- Apache httpd container for frontend  
- MySQL container for database  

---

##  Implementation Steps

### **1. Database – MySQL**
- Ran MySQL container with environment variables:  
```bash
docker run --name mysql-container \
-e MYSQL_ROOT_PASSWORD=root_password \
-e MYSQL_DATABASE=mydb \
-p 3306:3306 -d mysql:latest
