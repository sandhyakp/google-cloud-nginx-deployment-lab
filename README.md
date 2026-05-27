# Google Cloud Compute Engine + NGINX Deployment Lab

## Project Overview

This project demonstrates how to deploy a basic web infrastructure on Google Cloud Platform using Compute Engine, Persistent Disk, Cloud Storage, and NGINX.

The project was completed as part of the Google Skills Boost Challenge Lab (ARC120).

The objective of this project was to simulate real-world Cloud/DevOps infrastructure tasks using Google Cloud services.

---

# Technologies Used

- Google Cloud Platform (GCP)
- Compute Engine
- Cloud Storage
- Persistent Disk
- Debian GNU/Linux 12
- NGINX
- SSH
- Linux Commands

---

# Project Objectives

The following tasks were completed during the lab:

- Create a Cloud Storage bucket
- Create a Compute Engine VM instance
- Configure Debian Linux boot disk
- Enable HTTP firewall access
- Create and attach a persistent disk
- Install and configure NGINX
- Test public web server access

---

# Architecture

```text
User Browser
      |
      v
External IP Address
      |
Google Compute Engine VM
      |
NGINX Web Server
      |
Persistent Disk Attached
      |
Cloud Storage Bucket
```

---

# Environment Configuration

| Configuration | Value |
|---|---|
| Machine Series | E2 |
| Machine Type | e2-medium |
| Region | us-west1 |
| Zone | us-west1-a |
| Operating System | Debian GNU/Linux 12 (bookworm) |
| Boot Disk Type | Balanced Persistent Disk |
| Boot Disk Size | 10 GB |
| Additional Disk | 200 GB Persistent Disk |
| Firewall Rule | Allow HTTP Traffic |

---

# Step-by-Step Implementation

## 1. Create Cloud Storage Bucket

### Navigation

```text
Google Cloud Console
→ Cloud Storage
→ Buckets
→ Create
```

### Bucket Configuration

```text
Bucket Name:
qwiklabs-gcp-03-3352537e72ae-bucket

Location Type:
Multi-region

Location:
US
```

---

# 2. Create Compute Engine VM

### Navigation

```text
Compute Engine
→ VM Instances
→ Create Instance
```

### VM Configuration

| Setting | Value |
|---|---|
| Name | my-instance |
| Region | us-west1 |
| Zone | us-west1-a |
| Series | E2 |
| Machine Type | e2-medium |

---

# 3. Configure Boot Disk

### OS and Storage Settings

| Setting | Value |
|---|---|
| Operating System | Debian |
| Version | Debian GNU/Linux 12 (bookworm) |
| Disk Type | Balanced Persistent Disk |
| Size | 10 GB |

---

# 4. Enable HTTP Firewall

### Networking Configuration

```text
Allow HTTP Traffic = Enabled
```

This allows the NGINX web server to be publicly accessible.

---

# 5. Create Persistent Disk

### Navigation

```text
Compute Engine
→ Disks
→ Create Disk
```

### Disk Configuration

| Setting | Value |
|---|---|
| Disk Name | mydisk |
| Region | us-west1 |
| Zone | us-west1-a |
| Size | 200 GB |

---

# 6. Attach Persistent Disk to VM

### Navigation

```text
Compute Engine
→ VM Instances
→ my-instance
→ Edit
→ Additional Disks
→ Attach Existing Disk
```

Attached Disk:

```text
mydisk
```

---

# 7. SSH Into VM

### Navigation

```text
Compute Engine
→ VM Instances
→ SSH
```

---

# 8. Install NGINX Web Server

## Update Linux Packages

```bash
sudo apt update
```

---

## Install NGINX

```bash
sudo apt install nginx -y
```

---

## Verify NGINX Status

```bash
systemctl status nginx
```

Expected Output:

```text
active (running)
```

---

# 9. Test Web Server

Open browser:

```text
http://EXTERNAL_IP
```

Expected Output:

```text
Welcome to nginx!
```

---

# Challenges Faced

## 1. 400 Login Error

### Cause
- Multiple Google account conflicts
- Session handling issue

### Solution
- Used Incognito mode
- Logged in only with temporary student credentials

---

## 2. 500 Internal Server Error

### Cause
- Compute Engine API propagation delay

### Solution
- Waited a few minutes after enabling API
- Reloaded Cloud Console

---

## 3. Boot Disk Architecture Error

### Error

```text
This boot disk's architecture must be x86/64
```

### Solution
- Selected Debian GNU/Linux 12 (bookworm)
- Used E2 machine series
- Selected Public Images correctly

---

## 4. “Image is Required” Error

### Cause
- Wrong tab selected while configuring boot disk

### Solution
- Switched to:
Public Images → Debian 12

---

# Skills Learned

- Google Cloud Console navigation
- VM provisioning
- Linux administration
- Cloud Storage management
- Persistent Disk attachment
- Public firewall configuration
- SSH access
- NGINX deployment
- Troubleshooting cloud infrastructure errors

---

# Commands Used

```bash
sudo apt update

sudo apt install nginx -y

systemctl status nginx
```

---

# Real-World Relevance

This project demonstrates beginner-level Cloud and DevOps skills used in:

- Web hosting
- Cloud infrastructure deployment
- Linux server administration
- Compute Engine management
- Infrastructure troubleshooting

---

# Outcome

Successfully deployed a public NGINX web server on a Google Cloud Compute Engine VM with attached persistent storage and cloud-based infrastructure configuration.
