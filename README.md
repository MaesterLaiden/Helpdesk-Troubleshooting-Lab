# 🖥️ Helpdesk Troubleshooting Lab – Case Study Project  

**Date:** 2025  
**Type:** Self-Directed Lab Project  
**Focus:** Active Directory, Office 365, MFA, Printer Support, Malware Escalation  

---

## 📌 Overview  
This project was designed to simulate the **day-to-day workflow of a Tier 1 IT Helpdesk Analyst**.  
I created a lab environment using Windows Server 2019 (Domain Controller) and Windows 10 client machines to replicate a small-business IT setup.  
The goal was to practice **ticket triage, troubleshooting, documentation, and escalation** for the most common helpdesk issues.  

---

## 🛠️ Lab Environment  

- **Virtualization:** Oracle VirtualBox  
- **Server OS:** Windows Server 2019 (configured as Domain Controller)  
- **Client OS:** Windows 10 Pro (2x user workstations joined to the domain)  
- **Directory Services:** Active Directory Users and Computers (ADUC)  
- **User Accounts:**  
  - Alice (HR Staff)  
  - Bob (Finance Staff)  
  - John (Intern)  
- **Other Services:**  
  - Office 365 (cloud login simulation)  
  - Network Printer (shared from server)  
  - Windows Defender (malware simulation)  

---

## 🔍 Case Studies  

### **Case 1: Office 365 Login Issue (Account Lockout)**  

**Ticket ID:** HD-1001  
**User:** Alice (HR Staff)  
**Problem Statement:**  
Alice reported via email that she was **unable to log into Office 365** despite entering her password correctly.  

**Diagnostic Steps:**  
1. Checked **Active Directory Users and Computers (ADUC)** → account showed “locked.”  
2. Verified account lockout policy → triggered after 5 failed attempts.  
3. Opened **Event Viewer** on the Domain Controller to confirm lockout events (Event ID 4740).  
4. Reset Alice’s password in ADUC and checked **“User must change password at next login.”**  
5. Verified **MFA status** in the Office 365 admin portal → re-enrolled user in MFA.  
6. Tested login with Alice on client workstation.  

**Resolution:**  
- Login successful after reset and MFA confirmation.  
- Documented root cause: repeated failed attempts due to stored old password in Outlook desktop app.  
- Added KB entry: *“Resolving Office 365 lockouts caused by cached credentials.”*  

---

### **Case 2: Printer Connectivity Issue**  

**Ticket ID:** HD-1015  
**User:** Bob (Finance Staff)  
**Problem Statement:**  
Bob reported that his **printer was not appearing in “Devices and Printers.”**  

**Diagnostic Steps:**  
1. Verified printer was powered on and connected to the network (ping test to printer IP).  
2. Checked printer drivers on Bob’s workstation → not installed.  
3. Downloaded drivers from manufacturer’s site and installed them.  
4. Added printer manually by IP address using *“Add a Printer → TCP/IP Port.”*  
5. Assigned printer permissions via Group Policy to the Finance group.  
6. Printed a test document (PDF invoice).  

**Resolution:**  
- Printer successfully added and functional.  
- Logged issue as “resolved” and documented setup steps for Finance group printers.  
- Escalation not required.  

---

### **Case 3: Malware Alert Simulation**  

**Ticket ID:** HD-1020  
**User:** John (Intern)  
**Problem Statement:**  
Windows Defender flagged a suspicious file (`invoice_update.exe`) downloaded from email.  

**Diagnostic Steps:**  
1. Isolated the workstation from the network (disabled NIC).  
2. Quarantined the file via Windows Defender.  
3. Ran **Windows Defender Full Scan** → detected no further infections.  
4. Collected logs and created an incident escalation report.  
5. Escalated to Tier 2 for deeper malware analysis.  

**Resolution:**  
- File quarantined and removed.  
- Workstation reconnected to the network after Tier 2 review.  
- KB entry created: *“Steps to isolate and escalate malware incidents.”*  

---

## 📑 Deliverables  

- **Ticket Reports:** Each case documented with Ticket ID, problem, diagnostics, resolution.  
- **Knowledge Base Articles:**  
  - Resolving O365 lockouts (cached credentials).  
  - Adding network printers via IP.  
  - Malware isolation and escalation workflow.  
- **Escalation Report:** Malware incident documented for Tier 2 review with logs and timestamps.  

---

## 📈 Skills Practiced  

- Active Directory user and group management  
- Office 365 login + MFA troubleshooting  
- Network printer configuration (manual + GPO)  
- Malware response (quarantine, escalation)  
- Ticket lifecycle management (triage → resolution → escalation → closure)  
- Knowledge base article writing  

---

## 📌 Key Takeaways  

This project helped me gain **practical experience with the most common Tier 1 Helpdesk issues**. By simulating account lockouts, printer connectivity, and malware alerts, I practiced real troubleshooting methods, professional ticket documentation, and escalation workflows.  

These case studies mirror what an **IT Helpdesk Analyst or Junior SOC Analyst** would encounter daily, strengthening my readiness for an entry-level IT support role.  
