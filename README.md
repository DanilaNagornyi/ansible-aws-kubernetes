# ⚙️ Ansible Exercises — Configuration Management Bootcamp

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible"/>
  <img src="https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle"/>
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>
  <img src="https://img.shields.io/badge/Sonatype_Nexus-1B1C30?style=for-the-badge&logo=sonatype&logoColor=white" alt="Nexus"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
</p>

---

## 📖 Overview

A hands-on collection of **Ansible playbooks** built as part of a DevOps Bootcamp module on **Configuration Management with Ansible**.  
The project covers the full DevOps lifecycle — from building and deploying a Java application to provisioning cloud infrastructure on AWS and deploying workloads to Kubernetes.

---

## 📁 Project Structure

```
ansible-exercises/
├── 1-build-and-deploy.yaml        # Build JAR locally & deploy to remote server
├── 2-push-to-nexus.yaml           # Build JAR & publish artifact to Nexus
├── 3-provision-jenkins-ec2.yaml   # Provision Jenkins EC2 instance on AWS
├── 3-install-jenkins.yaml         # Install & configure Jenkins + Docker on EC2
├── ec2/
│   ├── 6-1-provision-ansible-server.yaml  # Provision VPC + Ansible control node
│   ├── 6-2-configure-ansible-server.yaml  # Configure the Ansible server
│   ├── 6-3-provision-web-db.yaml          # Provision Web + DB EC2 instances
│   └── 6-4-configure-web-db.yaml          # Configure Web and DB servers
├── kubernetes/
│   ├── playbook.yaml              # Deploy Java app + MySQL to Kubernetes via Helm
│   └── k8s/                       # Raw Kubernetes manifests (Deployment, Service, Ingress)
├── inventory/
│   └── group_vars/                # Variable files per host group
├── roles/
│   └── geerlingguy.mysql          # Community role for MySQL installation
└── src/                           # Spring Boot Java application source code
```

---

## 🚀 Playbooks

### 1️⃣ Build & Deploy Java App (`1-build-and-deploy.yaml`)
- Builds a **Spring Boot** JAR using **Gradle** on localhost
- Creates a dedicated Linux user on the remote server
- Copies and starts the JAR artifact on the **app server**

### 2️⃣ Push Artifact to Nexus (`2-push-to-nexus.yaml`)
- Builds the JAR with **Gradle**
- Uploads the artifact to a **Sonatype Nexus** repository via REST API

### 3️⃣ Provision Jenkins EC2 (`3-provision-jenkins-ec2.yaml`)
- Creates an AWS **security group** for Jenkins
- Provisions an **EC2 instance** and waits for SSH availability

### 3️⃣ Install Jenkins (`3-install-jenkins.yaml`)
- Installs **Java 17**, **Jenkins**, **Docker**, **Node.js** on an EC2 instance
- Adds Jenkins user to Docker group
- Starts and enables both **Jenkins** and **Docker** services

### 6️⃣ Provision Ansible Control Server (`ec2/6-1-provision-ansible-server.yaml`)
- Creates a full **AWS VPC** with public subnet, internet gateway, and route table
- Provisions an **EC2 instance** to serve as the Ansible control node

### 6️⃣ Provision Web & DB Servers (`ec2/6-3-provision-web-db.yaml`)
- Creates private subnet, **NAT Gateway**, and private route table
- Provisions a **Web server** (public subnet) and **DB server** (private subnet)
- Configures dedicated security groups for web (port 8080) and DB (port 3306)

### 7️⃣ Deploy to Kubernetes (`kubernetes/playbook.yaml`)
- Creates a **Kubernetes namespace**
- Deploys **MySQL** via **Bitnami Helm chart**
- Applies `Deployment`, `Service`, and `Ingress` manifests for the Java application

---

## 🛠️ Technologies Used

| Technology        | Purpose                                      |
|-------------------|----------------------------------------------|
| **Ansible**       | Configuration management & orchestration     |
| **AWS EC2 / VPC** | Cloud infrastructure provisioning            |
| **Java / Spring Boot** | Application being deployed              |
| **Gradle**        | Build tool for Java artifact                 |
| **Jenkins**       | CI/CD server                                 |
| **Sonatype Nexus**| Artifact repository                          |
| **Docker**        | Container runtime on Jenkins server          |
| **Kubernetes**    | Container orchestration platform             |
| **Helm**          | Kubernetes package manager (MySQL chart)     |
| **MySQL**         | Relational database                          |

---

## ▶️ Prerequisites

- Ansible `2.12+`
- AWS credentials configured (`~/.aws/credentials` or env vars)
- SSH key pair for EC2 access
- `kubernetes.core` and `amazon.aws` Ansible collections installed:

```bash
ansible-galaxy collection install amazon.aws kubernetes.core
```

---

## 📜 License

This project is for educational purposes as part of a **DevOps Bootcamp** course.
