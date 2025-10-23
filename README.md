# 🌐 Google Cloud VPC – Task 3

## 🧩 Overview
This project demonstrates how to set up a **Virtual Private Cloud (VPC)** with both public and private subnets in Google Cloud Platform (GCP), and use **Cloud NAT** for secure internet access from private instances.

---

## 🏗️ Architecture
- **VPC Name:** `my-vpc`
- **Region:** `asia-south1`
- **Subnets:**
  - `public-subnet` → 10.0.1.0/24 (Public)
  - `private-subnet` → 10.0.2.0/24 (Private)
- **Cloud Router:** `nat-router`
- **Cloud NAT:** `nat-private`
- **VMs:**
  - `vm-public` → External IP enabled
  - `vm-private` → Internal IP only

---

## ⚙️ Steps Performed

### 1️⃣ Create VPC and Subnets
Created a custom VPC named `my-vpc` with two subnets (public and private).

### 2️⃣ Configure Routes
- Public subnet → Internet Gateway (0.0.0.0/0)
- Private subnet → Cloud NAT (0.0.0.0/0)

### 3️⃣ Setup Cloud Router & Cloud NAT
- Created **nat-router**
- Configured **nat-private** for outbound access from private subnet

### 4️⃣ Deploy VM Instances
- **vm-public** → SSH accessible
- **vm-private** → No external IP, connected internally through `vm-public`

### 5️⃣ Test NAT Connectivity
From private VM:
```bash
curl -I https://google.com
