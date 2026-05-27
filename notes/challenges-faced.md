# Challenges Faced During the Project

## 1. 400 Login Error

### Issue
Received a 400 error while opening Google Cloud Console.

### Cause
- Multiple Google account conflicts
- Session authentication issue

### Resolution
- Used Incognito mode
- Logged in only with temporary student credentials

---

## 2. 500 Internal Server Error

### Issue
Received a temporary 500 server error during VM setup.

### Cause
- Compute Engine API propagation delay
- Temporary backend issue from Google Cloud

### Resolution
- Waited 2–3 minutes
- Reloaded Cloud Console
- Reopened VM creation page

---

## 3. Boot Disk Architecture Error

### Error Message

```text
This boot disk's architecture must be x86/64
```

### Cause
- Incorrect image architecture selected
- Wrong image tab selected accidentally

### Resolution
- Used Public Images tab
- Selected Debian GNU/Linux 12 (bookworm)
- Used E2 machine series

---

## 4. “Image is Required” Error

### Cause
- Custom Images tab selected accidentally

### Resolution
- Switched to:
Public Images → Debian GNU/Linux 12

---

## 5. VM Configuration Confusion

### Issue
Incorrect zone and operating system selected initially.

### Resolution
Corrected settings:
- Region: us-west1
- Zone: us-west1-a
- OS: Debian GNU/Linux 12

---

# Key Learning From Challenges

These troubleshooting scenarios helped improve:
- Google Cloud navigation
- VM configuration understanding
- Linux server deployment knowledge
- Cloud troubleshooting skills
- Infrastructure debugging confidence
