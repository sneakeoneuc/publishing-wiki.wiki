## Objectives

- Create an automated CI/CD pipeline.
- Implement Infrastructure as Code (IaC) for consistent provisioning.
- Enable configuration management and automation.
- Establish version control and collaboration using GitHub.

---

## 1. Architecture Design

### 1.1 Architecture Diagram

- **Components**:
  1. Developers pushing code to GitHub.
  2. Jenkins triggering the CI/CD pipeline.
  3. Terraform provisioning Azure infrastructure.
  4. Ansible configuring servers.
  5. Docker managing containerized applications.
  6. Azure hosting the infrastructure.

*Use tools like Draw.io or Lucidchart to create a visual representation.*

---

## 2. High-Level Design

### 2.1 Components Overview

1. **GitHub**: Central repository for version control and collaboration.
2. **Jenkins**: CI/CD pipeline tool to automate builds and deployments.
3. **Ansible**: Configuration management for automated server provisioning.
4. **Terraform**: IaC tool for managing Azure resources.
5. **Docker**: Containerization for application deployment.
6. **Azure Cloud**: Cloud platform for hosting infrastructure.

---

## 3. Setup Guide

### 3.1 Prerequisites

- **Azure account**.
- **Ubuntu Linux server** with sudo privileges.
- Installed tools: Git, Docker, Jenkins, Terraform, and Ansible.
- Domain or public IP for Jenkins (Optional).

---

### 3.2 Installing and Configuring Components

#### 3.2.1 Install Docker on Ubuntu

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

#### 3.2.2 Install and Configure Jenkins

1. **Install Java**:
   ```bash
   sudo apt install -y openjdk-11-jdk
   ```
2. **Add Jenkins Repository**:
   ```bash
   curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee    /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]    https://pkg.jenkins.io/debian binary/ | sudo tee    /etc/apt/sources.list.d/jenkins.list > /dev/null
   sudo apt update
   sudo apt install -y jenkins
   ```
3. **Start Jenkins**:
   ```bash
   sudo systemctl start jenkins
   sudo systemctl enable jenkins
   ```

#### 3.2.3 Install and Configure Ansible

```bash
sudo apt update
sudo apt install -y ansible
```

- Create an inventory file (`/etc/ansible/hosts`) and test connectivity to Azure resources.

#### 3.2.4 Install Terraform

1. **Download Terraform**:
   ```bash
   wget https://releases.hashicorp.com/terraform/$(curl -s    https://checkpoint-api.hashicorp.com/v1/check/terraform | jq -r '.current_version')/terraform_$(curl -s    https://checkpoint-api.hashicorp.com/v1/check/terraform | jq -r '.current_version')_linux_amd64.zip
   ```
2. **Extract and Move Binary**:
   ```bash
   unzip terraform*.zip
   sudo mv terraform /usr/local/bin/
   terraform --version
   ```

#### 3.2.5 Connect Terraform to Azure

1. **Install Azure CLI**:
   ```bash
   curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
   ```
2. **Login**:
   ```bash
   az login
   ```
3. **Set Terraform Azure Authentication**:
   - Generate a service principal:
     ```bash
     az ad sp create-for-rbac --name "terraform" --role Contributor      --scopes /subscriptions/<subscription-id> --sdk-auth
     ```
   - Save output for Terraform provider configuration.

#### 3.2.6 Configure GitHub

- Create a repository for the project.
- Add SSH keys to Jenkins for automated GitHub access.

#### 3.2.7 Setup Jenkins CI/CD Pipeline

1. Install required Jenkins plugins: **Git, Terraform, Docker, Ansible**.
2. Create a new pipeline project and define `Jenkinsfile`:
   ```groovy
   pipeline {
       agent any
       stages {
           stage('Checkout') {
               steps {
                   git branch: 'main', url: 'git@github.com:your-repo.git'
               }
           }
           stage('Terraform Apply') {
               steps {
                   sh 'terraform init && terraform apply -auto-approve'
               }
           }
           stage('Ansible Provision') {
               steps {
                   ansiblePlaybook playbook: 'site.yml', inventory: 'hosts'
               }
           }
           stage('Docker Build & Deploy') {
               steps {
                   sh 'docker build -t app:latest . && docker run -d -p 80:80 app:latest'
               }
           }
       }
   }
   ```

---

## 4. Integration Instructions

### 4.1 Integrate Jenkins with GitHub

- Add a webhook in GitHub to trigger builds on push events.

### 4.2 Integrate Terraform with Jenkins

- Add Terraform provider details in the Jenkins pipeline or a configuration file.

### 4.3 Integrate Ansible with Jenkins

- Use Jenkins' `Ansible` plugin for executing playbooks.

---

## 5. Security Best Practices

- Restrict access to Jenkins with a strong admin password.
- Use HTTPS for all connections.
- Store secrets in Azure Key Vault and integrate with Terraform.
- Implement role-based access control (RBAC) in Azure.

---

## 6. Expected Outcomes

1. **Automated CI/CD Pipeline**:
   - Code changes trigger Jenkins, provisioning infrastructure, and deploying applications.
2. **Scalable Infrastructure**:
   - Using Terraform for resource provisioning ensures scalability.
3. **Documented Setup**:
   - Comprehensive setup and maintenance documentation.
4. **Enhanced Security**:
   - Integration of security practices throughout the pipeline.

---

## Final Notes

- Test the setup in a non-production environment before scaling.
- Use monitoring tools like Azure Monitor for proactive maintenance.
- Regularly update dependencies and configurations for reliability.