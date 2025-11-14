## **📌 Project Summary**

This project automates the provisioning and targeted shutdown of AWS EC2 instances using **Ansible**, **Ansible Vault**, and **AWS modules**.
It includes secure credential management, modular playbooks, inventory grouping, and Git version control.

### **📂 Main Files & Folders**

* **vault.pass** — Vault password file (not committed)
* **group_vars/all/pass.yml** — Encrypted AWS credentials (Ansible Vault)
* **playbook/create_ec2.yaml** — Creates 2 Ubuntu + 1 Amazon Linux EC2 instances
* **playbook/shutdown_ec2.yaml** — Shuts down only Ubuntu instances
* **inventory/inventory.ini** — Host groups & SSH access settings
* **ansible-project.pem** — AWS keypair (stored locally only)

---

# **🚀 Sequence of Actions**

## **1. System Preparation**

* Updated system packages
* Installed **Python3**, **pip**, **boto**, **boto3**
  → Required for AWS modules and Ansible operation.

## **2. AWS CLI Installation & Configuration**

* Installed AWS CLI
* Ran `aws configure` to validate credentials
  → CLI used for verification and troubleshooting.

## **3. Ansible Vault Setup**

* Created **vault.pass** (strong random key)
* Created encrypted `group_vars/all/pass.yml` containing:

  * AWS Access Key
  * AWS Secret Key
  * Default region
    → Ensures credentials remain encrypted at rest.

## **4. Playbook Creation**

Playbooks placed inside the `playbook/` folder:

### **create_ec2.yaml**

* Uses **amazon.aws.ec2_instance**
* Creates:

  * 2 × Ubuntu instances
  * 1 × Amazon Linux instance
* Uses loops to avoid hardcoding
* Ensures idempotence

### **shutdown_ec2.yaml**

* Targets **only Ubuntu** hosts using group selection
* Automates in-OS shutdown

## **5. Install AWS Ansible Collection**

Installed `amazon.aws` for EC2 provisioning modules.

## **6. EC2 Provisioning**

Executed creation playbook with Vault authentication.
→ Automatically launched 3 EC2 instances.

## **7. Inventory Setup**

Created `inventory/inventory.ini` with groups:

* **[amazon_ec2]**
* **[ubuntu_ec2]**
  Included SSH users + PEM key paths
  → Enables Ansible host targeting.

## **8. Passwordless SSH Configuration**

* Added PEM into WSL
* Set permissions using `chmod 400`
* Accepted host fingerprints via SSH once
  → Fully passwordless, secure authentication.

## **9. Connectivity Verification**

Used **Ansible ping module** to confirm successful SSH communication.

## **10. Shutdown Automation**

Executed shutdown playbook targeting only Ubuntu EC2 instances.

---

# **🗄️ Git & GitHub Setup**

## **1. Initialize Git & GitHub CLI**

* Ran `git init`
* Installed **GitHub CLI (gh)**

## **2. Create `.gitignore`**

Included:

```
*.pem
vault.pass
__pycache__/
*.pyc
```

→ Prevents sensitive files and unnecessary clutter from entering repo.

## **3. Commit Files**

Added and committed all project files.

## **4. Create GitHub Repository via Terminal**

Created repo using:

```
gh repo create ansible-project --public
```

→ No EC2 login required.

## **5. Push to GitHub**

* Renamed branch to **main**
* Pushed entire project

---

# **ℹ️ Important Design Choices**

* **Vault + vault.pass** → secure, automated secret handling
* **WSL Linux filesystem for PEM** → avoids permission issues
* **Inventory grouping by OS** → safer targeting & cleaner automation
* **Ubuntu-only shutdown** → selective orchestration
* **Known_hosts acceptance** → required first-time SSH handshake

---

# **📘 Useful Commands (Cheat Sheet)**

### **Vault**

```
openssl rand -base64 2048 > vault.pass
ansible-vault create group_vars/all/pass.yml --vault-password-file vault.pass
```

### **Install AWS Collection**

```
ansible-galaxy collection install amazon.aws
```

### **Run Create Instances**

```
ansible-playbook -i inventory/inventory.ini playbook/create_ec2.yaml --vault-password-file vault.pass
```

### **Run Shutdown**

```
ansible-playbook -i inventory/inventory.ini playbook/shutdown_ec2.yaml --vault-password-file vault.pass
```

### **Test Connectivity**

```
ansible -i inventory/inventory.ini all -m ping
```

### **Fix PEM Permissions**

```
chmod 400 ~/ansible-project/ansible-project.pem
```
