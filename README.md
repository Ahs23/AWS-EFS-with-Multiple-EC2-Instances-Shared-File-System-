# AWS EFS with Multiple EC2 Instances (Shared File System)

## 📌 Project Overview
This project demonstrates how **Amazon Elastic File System (EFS)** can be mounted and shared across **multiple EC2 instances** to provide a **fully managed, scalable, and highly available shared file system**.

In this setup, two EC2 instances running in the same VPC and Availability Zone access the **same EFS file system** using **NFS (Network File System)**. Any file created on one instance is instantly visible on the other, proving real-time shared storage.

---

## 🏗 Architecture
- **2 EC2 instances (t3.micro)**
- **1 Amazon EFS file system**
- **NFSv4.1 protocol**
- **Same VPC & Security Group**
- **EFS Mount Targets enabled**

EC2 Instance 1 ───┐
├── Amazon EFS (Shared Storage)
EC2 Instance 2 ───┘

yaml
Copy code

---

## ⚙️ Services Used
- **Amazon EC2** – Compute instances
- **Amazon EFS** – Shared file storage
- **Amazon VPC** – Networking
- **NFS v4.1** – File system protocol
- **Linux (Amazon Linux / RHEL)** – OS

---

## 🔐 Security Configuration
- EC2 and EFS are in the **same VPC**
- Security Group allows:
  - **Inbound NFS (Port 2049)** from EC2 instances
- EFS is **encrypted at rest**

---

## 🛠 Implementation Steps

### 1️⃣ Launch EC2 Instances
- Launch two EC2 instances
- Install NFS utilities:
```bash
sudo yum install -y amazon-efs-utils nfs-utils
2️⃣ Create EFS File System
Create EFS in the same VPC

Enable mount targets

Attach correct security group

3️⃣ Mount EFS on EC2 Instances
On EC2 Instance 1
bash
Copy code
sudo mkdir /dir1
sudo mount -t nfs4 -o nfsvers=4.1 fs-<efs-id>.efs.us-east-2.amazonaws.com:/ /dir1
cd /dir1
touch file1
ls
On EC2 Instance 2
bash
Copy code
sudo mkdir /dir2
sudo mount -t nfs4 -o nfsvers=4.1 fs-<efs-id>.efs.us-east-2.amazonaws.com:/ /dir2
cd /dir2
ls
✅ file1 is visible on both instances, confirming shared storage.

📸 Screenshots Included
EC2 instances running

EFS mounted on both servers

Shared file visible across instances

EFS file system dashboard

🎯 Key Learnings
How EFS enables shared storage across multiple EC2 instances

Practical use of NFS v4.1

Importance of VPC and Security Groups

Real-world use case for microservices & distributed systems

🚀 Real-World Use Cases
Web applications with shared content

Microservices architecture

CMS platforms

Media processing pipelines

CI/CD shared build directories

📌 Author
Arman Shaikh
AWS Cloud & DevOps Enthusiast
