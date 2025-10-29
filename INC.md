---
date: 
incident_id:
  - Ticket ID or FortiSIEM Incident ID
related_alert:
  - Alert Name / Rule
---


#status/open #severity/low
## 🧭 Summary
**Description:**  
Short explanation of what the alert is and what triggered it.  
(e.g., “New computer account added to domain detected by Win-Security-4741.”)

**Initial Source:**  
- SIEM Rule / Partner SOC / FortiSIEM Alert  
- Timestamp: `Oct 13, 2025 @ 01:03:47 PM`
- Device(s) Involved: `DESKTOP-$`
- Log Source(s): Windows Security / FortiGate / Linux Syslog / FortiMail

---

## 📊 Evidence & Observations
| Field                    | Value / Note                                            |
| ------------------------ | ------------------------------------------------------- |
| **Event Type**           |                                                         |
| **User(s) / Account(s)** |                                                         |
| **IP Address(es)**       |                                                         |
| **Host(s)**              |                                                         |
| **Logon Type(s)**        |                                                         |
| **Additional Data**      | Any correlated process, network event, or timeline info |

### 🧩 Related Events
- [ ] Checked reputation of IP addresses
- [ ] Inquired network about firewall policies
- [ ] Blocked IP addresses

---

## 🚩 Analyst Notes / Concerns
- Replace Me

---

## ✅ Validation & Actions
**Actions Taken:**
- [x] Checked with Network team about firewall policy 
- [x] IP reputation checked → malicious   
- [x] No lateral movement detected 
- [x] IP addresses blocked on firewall
- [x] Ticket updated and documented  

**Departments Contacted:** Core  

---

## 🧠 Conclusion
Summarize clearly:
> This incident resulted in blocking external communication to the server and blocking all malicious IPs

---

## 🔗 References
- [MITRE Technique ID (if relevant)](https://attack.mitre.org/)
- [Related Past Case](obsidian://open?vault=SOC&file=2025-09-12-DC-Join-Incident)
- [Detection Rule / Sigma ID](https://sigmahq.io/)

---

## 🧰 Tags
#Investigation #Network #FortiSIEM #Recon #Port-Scan
