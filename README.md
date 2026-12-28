# Indian Banking & UPI Phishing Triage Playbook (L1 SOC / Fraud / IR)

A practical **L1 SOC Analyst triage playbook** and **threat analysis kit** documenting how to investigate, score, and escalate common **Indian banking, UPI, and utility brand-impersonation phishing campaigns**.

Designed to align with **SOC Operations**, **Fraud Prevention**, **Incident Response**, and **GRC/User Awareness** workflows.

---

## 🎯 Objectives
- Standardize L1 triage steps for phishing SMS (smishing), email, and UPI collect-request scams.
- Enrich suspicious indicators safely using open-source threat intelligence tools (**VirusTotal**, **urlscan.io**, **MXToolbox**).
- Map attacker tactics to the **MITRE ATT&CK** framework (`T1566 – Phishing`, `T1204 – User Execution`).
- Reduce escalation delays and improve True Positive vs. False Positive accuracy.

---

## 🔄 L1 Phishing Triage Workflow
1. **Alert / User Report Received** → Defang URLs and headers (replace `.` with `[.]`).
2. **Email or SMS/WhatsApp?**
   - *If Email:* Check SPF / DKIM / DMARC via **MXToolbox**.
   - *If SMS / WhatsApp:* Check Sender ID and urgency lure.
3. **Threat Intel Check** → Scan the defanged URL or domain via **VirusTotal** and **urlscan.io**.
4. **Decision:**
   - *If safe & legitimate sender:* Close as **False Positive** and document findings.
   - *If malicious or lookalike domain:* Assign Severity (**Low / Medium / High**), escalate to **Tier 2 / Fraud Team**, block domain & IOCs, notify the user, and log in the ticket/SIEM.

---

## 📊 Case Analysis: 5 Common Indian Phishing Scenarios

> **Safety Note:** All indicators below are sanitized/defanged (`[.]`). Never visit live phishing links directly.

| # | Scenario / Lure | Red Flags Identified | Triage Tools Used | MITRE ATT&CK | Verdict & Action |
|---|---|---|---|---|---|
| 1 | **Fake Bank KYC Update SMS** (*"Account blocked in 24 hrs"*) | Urgent threat, shortened/lookalike domain, unofficial sender header | `urlscan.io`, `VirusTotal` | `T1566.002` (Spearphishing Link) | **True Positive (High)** – Block URL, advise user to contact bank via official app/branch only. |
| 2 | **UPI Refund / Collect Request Scam** (*"Enter PIN to receive ₹2,000"*) | Social engineering (UPI PIN is only for *sending* money, never receiving) | `Manual Fraud Check`, `App Log Review` | `T1204` (User Execution) | **True Positive (High)** – Decline request, report UPI handle, flag fraud team. |
| 3 | **Electricity Bill Disconnection Warning** | Personal mobile number as sender, APK download or third-party payment link | `VirusTotal` (APK hash / URL check) | `T1566.002` / `T1475` | **True Positive (High)** – Block number/domain, alert SOC/awareness team. |
| 4 | **Fake Courier / India Post Delivery Hold** | Misspelled brand domain, small ₹10–₹50 "redelivery fee" card-harvesting form | `MXToolbox`, `urlscan.io` | `T1566.002` | **True Positive (Medium)** – Block domain, check if any internal users submitted card details. |
| 5 | **Corporate HR / Payroll Email Spoof** | Display name matches HR, Reply-To mismatch, SPF/DMARC **Fail** | `MXToolbox` (Header Analyzer) | `T1566.001` (Spearphishing Attachment/Link) | **True Positive (High)** – Quarantine email across mailbox, reset credentials if clicked. |

---

## 🛠️ Severity Scoring & Escalation Matrix
- **Low:** Suspicious unsolicited message, no click/interaction, unknown domain with low detections → *Log & monitor*.
- **Medium:** Confirmed lookalike domain, user clicked link but entered **no** credentials/OTP → *Block domain, monitor account activity*.
- **High:** User entered credentials, OTP, UPI PIN, or downloaded an APK → *Immediate account lock/password reset, escalate to Tier 2 IR / Fraud Desk, report on `cybercrime.gov.in` (1930)*.

---

## ✅ L1 Analyst Ticket Closure Checklist
- [ ] All URLs/IPs/domains defanged in ticket notes.
- [ ] Threat intel lookup results attached (`VirusTotal` / `urlscan.io` / `MXToolbox`).
- [ ] Affected user interaction confirmed (Ignored / Clicked / Submitted Data).
- [ ] IOCs submitted for firewall/proxy blocking (e.g., FortiGate web filter / SIEM watchlist).
- [ ] Ticket closed with clear verdict (**True Positive / False Positive**) and MITRE ATT&CK tag.

---

## 🧰 Tools & Frameworks Referenced
- **VirusTotal** – URL, domain, and file hash reputation
- **urlscan.io** – Safe webpage screenshot & redirect inspection
- **MXToolbox** – Email header, SPF, DKIM, and DMARC analysis
- **MITRE ATT&CK Framework** – Threat tactic mapping
- **FortiGate / Splunk (SIEM)** – IOC blocking & alert logging alignment

---
Built by **Jeevan K** 

---
## 📸 Triage Tool Verification Screenshots
- **VirusTotal URL Check:** ![VirusTotal](ScreenshotP1S1.png)
- **urlscan.io Domain Analysis:** ![urlscan.io](ScreenshotP1S2.png)
- **MXToolbox Header Analysis:** ![MXToolbox](ScreenshotP1S3.png)
-
