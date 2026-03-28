# 🔐 SSH Brute Force Detection Lab (SOC Simulation)

## 📌 Overview

In this project, I simulated a **real-world brute-force attack on an SSH service** and analyzed how such activity appears in system logs.

The goal was not just to run tools, but to understand **how attacks are detected, validated, and interpreted** like a SOC analyst.

---

## 🎯 Objectives

* Simulate an SSH brute-force attack using Hydra
* Collect and analyze authentication logs
* Detect suspicious behavior using pattern analysis
* Validate whether the attack resulted in compromise
* Understand real-world SOC response approach

---

## 🧪 Lab Environment

* OS: Kali Linux (Attacker)
* OS: Ubuntu Server (Target)
* Service: SSH (Port 22)

### Tools Used:

* Hydra (attack simulation)
* journalctl (log collection)
* grep / awk / sort (analysis)

---

## ⚔️ Attack Simulation

A brute-force attack was simulated using Hydra against the local SSH service.

```bash
hydra -l testuser -P passwords.txt ssh://127.0.0.1
```

The password list contained commonly used weak passwords.

**Result:**

* Multiple login attempts were generated
* No valid password was found during the attack

👉 This confirms that the attack **did not successfully compromise the system**

---

## 📂 Log Collection

Authentication logs were collected using:

```bash
journalctl -u ssh
```

Filtered failed login attempts:

```bash
journalctl -u ssh | grep "Failed password"
```

---

## 📊 Log Analysis

Key observations:

* Repeated failed login attempts
* Same IP (`127.0.0.1`) targeting the system
* High-frequency requests in a short time

### Detection Output:

```
108 127.0.0.1
```

👉 This confirms **108 failed login attempts from a single source**

---

## 📸 Evidence

### 🔴 Attack Execution

![Hydra Attack](screenshots/hydra_bruteforce_attack.png)

---

### 📊 Failed Login Attempts

![Failed Attempts](screenshots/failed_login_attempts.png)

---

### 📈 IP Frequency Analysis

![IP Analysis](screenshots/ip_frequency_analysis.png)

---

### 🔍 Successful Login Check

![Success Check](screenshots/successful_login_check.png)

Only one successful login was recorded, which was manually performed during SSH setup.

---

## 🔍 Detection Logic

The attack was identified based on:

* Multiple failed login attempts within a short time window
* Repeated attempts from a single IP
* High frequency of authentication failures

### 🚨 Detection Rule

* More than **10 failed attempts within 1 minute → Suspicious**

---

## ⚠️ False Positive Consideration

High login failures may also occur due to:

* Incorrect user passwords
* Misconfigured scripts
* Automated retries

To confirm an attack, the following were validated:

* High frequency
* Same source IP
* Timeline correlation

---

## 🛡️ Real-World Response

If detected in a real environment:

* Block source IP (firewall / iptables)
* Deploy Fail2Ban for automated protection
* Monitor for further suspicious activity
* Escalate incident to SOC team

---

## ⚠️ Limitations

* Controlled lab environment
* Single attacker IP
* No SIEM integration
* Limited dataset

---

## 🔄 Future Improvements

* Automate detection using scripts
* Integrate with SIEM tools (Splunk / ELK)
* Simulate distributed attacks
* Implement real-time alerts
* Add automated blocking (Fail2Ban)

---

## 🧠 What I Learned During This Project

Initially, I assumed that a high number of failed login attempts would indicate a successful attack.

However, after analyzing the logs:

* The only successful login was manually performed during setup
* No successful login occurred during the attack

This helped me understand:

* Detection requires **context and timeline correlation**
* Suspicious activity ≠ successful compromise
* Logs must be interpreted, not just read

---

## 📌 Conclusion

This project demonstrates how brute-force attacks can be detected using simple log analysis techniques.

It reflects a real SOC workflow:

**Observe → Detect → Validate → Respond**

---
