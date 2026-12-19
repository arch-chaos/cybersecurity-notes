<div align="center">

<!-- Header Banner (Replace URL or add your own ./assets/banner.png) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:003b46,100:00ff88&height=200&section=header&text=Cybersecurity%20Notes&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Hands-on%20Wargames,%20CTFs,%20Web%20Security%20%26%20Linux%20Methodology&descAlignY=58&descSize=16" width="100%" alt="Cybersecurity Notes Banner"/>

<br/>

<!-- Status & Tech Badges -->
<p>
  <img src="https://img.shields.io/badge/Focus-Offensive%20%26%20AppSec-00ff88?style=for-the-badge&logo=kalilinux&logoColor=black" alt="Focus"/>
  <img src="https://img.shields.io/badge/Environment-Cygwin%20%2F%20Linux-24292e?style=for-the-badge&logo=linux&logoColor=white" alt="Environment"/>
  <img src="https://img.shields.io/badge/Scripting-Python%20%7C%20Bash-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Scripting"/>
  <img src="https://img.shields.io/badge/Spoilers-None%20(Clean)-ff4444?style=for-the-badge&logo=shieldsdotio&logoColor=white" alt="No Spoilers"/>
</p>

<p>
  <strong>A personal, spoiler-free knowledge base documenting my journey through Linux fundamentals, wargames, web application security, and CTFs.</strong>
</p>

<p>
  <a href="#-about">About</a> •
  <a href="#-progress-tracker">Progress</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-tools--environment">Tools</a> •
  <a href="#-disclaimer">Disclaimer</a>
</p>

</div>

---

## 📌 About

This repository serves as a structured log of **methodologies, commands, and takeaways** collected while solving hands-on cybersecurity challenges without paywalls. Rather than dumping raw flags or passwords, every note focuses on:

- **The Problem:** What vulnerability, misconfiguration, or Linux mechanic is being tested.
- **The Approach:** Exact commands, pipelines, or scripts used to solve it.
- **The Takeaway:** Why the technique works and how it applies to real-world systems.

---

## 📊 Progress Tracker

| Platform | Track / Category | Focus Area | Status | Notes |
| :--- | :--- | :--- | :---: | :---: |
| **OverTheWire** | **Bandit** (0–32) | Linux CLI, SSH, Permissions, Cron, Git | ![In Progress](https://img.shields.io/badge/In%20Progress-5%2F33-yellow?style=flat-square) | [View Notes](./overthewire-bandit/README.md) |
| **OverTheWire** | **Natas** | Server-side Web Security (PHP, SQLi, XSS) | ![Planned](https://img.shields.io/badge/Planned-0%2F33-lightgrey?style=flat-square) | `Coming Soon` |
| **picoCTF** | **General / Web / Crypto** | Automation, Forensics, Python Scripting | ![Planned](https://img.shields.io/badge/Planned-Up%20Next-lightgrey?style=flat-square) | `Coming Soon` |
| **PortSwigger** | **Web Security Academy** | OWASP Top 10, Burp Suite, AppSec Labs | ![Planned](https://img.shields.io/badge/Planned-Up%20Next-lightgrey?style=flat-square) | `Coming Soon` |
| **UnderTheWire** | **PowerShell Wargames** | Windows CLI & Active Directory Basics | ![Planned](https://img.shields.io/badge/Planned-Later-lightgrey?style=flat-square) | `Coming Soon` |

---

## 🗂️ Repository Structure

```text
cybersecurity-notes/
├── README.md                      # You are here
├── overthewire-bandit/
│   ├── README.md                  # Bandit 0–32 methodology & terminal logs
│   └── screenshots/               # Proof-of-concept CLI screenshots
├── overthewire-natas/             # (Planned) Server-side web write-ups
├── picoctf/                       # (Planned) Python solve scripts & notes
└── portswigger-academy/           # (Planned) Web security lab summaries
```

---

## 🛠️ Tools & Environment

<p>
  <img src="https://img.shields.io/badge/Terminal-Windows%20Terminal%20%2B%20Cygwin-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Terminal"/>
  <img src="https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash"/>
  <img src="https://img.shields.io/badge/Networking-OpenSSH%20%7C%20Netcat%20%7C%20Nmap-000000?style=flat-square" alt="Networking"/>
  <img src="https://img.shields.io/badge/Web-Burp%20Suite%20Community-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Version%20Control-Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
</p>

- **Primary Setup:** `3855v@NadAvailable` (Windows Terminal running Cygwin)
- **Core Utilities:** `find`, `grep`, `strings`, `xxd`, `openssl`, `nc`, `git`, `diff`, `tr`

---

## ⚖️ Disclaimer

In accordance with **OverTheWire** and other wargame platform guidelines, **no passwords, flags, or direct spoilers** are published in this repository. All notes are strictly for educational purposes and personal documentation.

---

<div align="center">
  <sub>Built and maintained by <strong>3855v</strong> • Always learning, one shell at a time.</sub>
</div>