# socl2_path_thm
Hi, in this repository i will be sharing the most important notes i took from tryhackme's SOC l2 path
# 🛡️ TryHackMe: SOC Level 2 Learning Path Notes

This repository documents my hands-on progress and key takeaways from the **TryHackMe SOC Level 2 (L2)** path, focusing on advanced alert triage, incident handling, detection engineering, reporting standards, executive communication, and modern threat trends.

 ##📌 Module 1: SOC Level 2 Role & Responsibilities

Transitioning from SOC L1 to L2 shifts the focus from routine queue monitoring to deeper investigation, engineering, and leadership.

 🚀 Core Focus Areas
- Incident Handling & Deep Investigations:** Moving beyond SIEM-only triage to on-host forensics, network/malware analysis, and OSINT using EDR and CLI tools. Investigating complex threats bypassed by prevention tools (infostealers, supply chain attacks, insider threats, Active Directory intrusions).
- Detection Engineering & Automation:** Simulating attacks to build and tune SIEM detection rules, understanding internal SIEM/EDR mechanics, and automating repetitive workflows.
- Cross-Team Operations:** Collaborating with IT on vulnerability patching, hardening policies, and securing public services, alongside exposure to AppSec, DevOps, compliance, and pentesting.
- Leadership & Mindset:** Taking ownership, mentoring L1 analysts, and driving cross-functional communication.
https://tryhackme.com/room/seniorsecanalystintro?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-11&sharerId=691b40652fd35fcada8b6311
---

##🔍 Module 2: Hands-On Alert Triage (L2 Workflow)

Unlike L1 triage—which focuses on quick false-positive filtering and initial escalation—L2 triage requires deep root-cause analysis and full incident scoping.

 🛠️ Key Triage Takeaways
- Context & Correlation:** Enriching escalated alerts across multiple data sources (SIEM logs, EDR telemetry, network traffic, and threat intelligence) to build a complete attack timeline.
- Scoping the Impact:** Identifying patient zero, tracking lateral movement, checking persistence mechanisms, and determining all affected hosts and user accounts.
- Containment & Remediation:** Executing response actions such as host isolation, malicious process termination, blocking IOCs, cleaning malware, and rotating compromised credentials.
- Documentation:** Maintaining clear, chronological investigation notes to support incident response (IR) handoffs and post-incident reviews.
https://tryhackme.com/room/socl2alerttriage?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-11&sharerId=691b40652fd35fcada8b6311


## 📝 Module 3: Incident Reporting & Quality Assurance

Accurate reporting ensures clients, stakeholders, and IR teams can act without confusion or delay.

 🎯 Core Reporting Standards
- Eliminate Ambiguity:** Write clearly and precisely so findings cannot be misinterpreted by clients or technical teams.
- Use Concrete Timestamps:** Document exact, standardized time details (e.g., UTC timestamps for initial access, lateral movement, and containment) to establish an indisputable timeline.
- Automate with Human Oversight:** Leverage templates, scripts, and AI tools to speed up repetitive report drafting, **but never rely blindly on AI for critical reasoning, root-cause validation, or final verification**.
https://tryhackme.com/room/reportwritingsocl2?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-11&sharerId=691b40652fd35fcada8b6311
---

## 💼 Module 4: C-Level Communication

As an L2 analyst, bridging the gap between deep technical findings and business risk is critical when reporting major incidents to executives.

 🗣️ Key Communication Principles
- Translate Tech into Business Impact:** Executives care about operational downtime, financial loss, data exposure, and regulatory compliance—not raw hashes, CVEs, or packet captures.
- BLUF (Bottom Line Up Front):** Lead with the most critical facts: *What happened? Is it contained? What is the business impact? What do we need from leadership?*
- Clarity Over Jargon:** Keep updates concise, structured, and free of unnecessary technical minutiae while remaining accurate and transparent about what is known vs. under investigation.
- Actionable Recommendations:** Present clear options, resource needs, and next steps to support executive decision-making during active incidents.
https://tryhackme.com/room/defensivesecuritytrends?utm_campaign=social_share&utm_medium=social&utm_content=share-completed-room&utm_source=copy&share_date=2026-12-11&sharerId=691b40652fd35fcada8b6311
---
 # 📈 Module 5: Defensive Security Trends

Modern intrusions move faster and rely heavily on legitimate credentials and administrative software rather than noisy exploits alone.

  🌐 Key Threat Landscape Takeaways
- Surge in RMM Abuse (+240% YoY): Threat actor abuse of legitimate Remote Monitoring and Management (RMM) tools (e.g., AnyDesk, ScreenConnect) grew **240% year-over-year** in system intrusion incidents to blend in with normal IT administration.
- Infostealer-to-Ransomware Pipeline: Infostealer malware harvests corporate credentials and session tokens from infected endpoints; **Initial Access Brokers (IABs)** filter these logs and most commonly sell VPN access to ransomware affiliates.
- **Valid Accounts & Supply Chain Risk:** Compromised valid accounts remain a primary intrusion vector (39% of incidents in the 2026 Verizon DBIR), alongside compromised developer packages and extensions.
- **Speed & Containment:** With rapid breakout times, SOC workflows must prioritize immediate automated containment (EDR isolation/SOAR) before completing deep root-cause analysis.

---

## ✅ Progress Checklist
- [x] Senior Security Analyst Intro
- [x] SOC L2 Alert Triage
- [x] Report Writing for SOC L2
- [x] C-Level Communication
- [x] Defensive Security Trends
- [ ] Advanced Splunk / Elastic & Threat Hunting *(Up Next)*
