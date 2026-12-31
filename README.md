<div align="center">

<a href="./README.md"><img alt="English (current)" src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-Current-26A5E4?style=for-the-badge" /></a>
<a href="./README.fa.md"><img alt="فارسی" src="https://img.shields.io/badge/%F0%9F%87%AE%F0%9F%87%B7%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-View-6e7781?style=for-the-badge" /></a>

</div>

<div align="center">

<img src="assets/banner.jpg" alt="CyberGuard banner" width="640" />

<br/>

<img src="assets/logo.png" alt="CyberGuard logo" width="110" />

# CyberGuard

**Security Incident Management Web Application**

Bachelor's Capstone Project · Computer Science · Malayer University

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img alt="Automated Tests" src="https://img.shields.io/badge/Automated%20Tests-Passing-1BC4B8?style=for-the-badge&logo=checkmarx&logoColor=white" />
  <img alt="Private Source" src="https://img.shields.io/badge/Source-Private-6e7781?style=for-the-badge&logo=github&logoColor=white" />
</p>

<p>
  <a href="https://cyber-guard-blond-eight.vercel.app/"><img alt="Live Demo" src="https://img.shields.io/badge/Live%20Demo-cyber--guard--blond--eight.vercel.app-E2C582?style=for-the-badge&logo=vercel&logoColor=08111E" /></a>
</p>

<p><sub>Note: The live link shows the public login workspace only; demo credentials are not published here.</sub></p>

</div>

---

## Overview

**CyberGuard** is a web application for structured logging, tracking, and lifecycle management of security incidents. Built with Django and backed by PostgreSQL, it gives teams a clear, organized workspace to record incidents, follow their status over time, and review them through distinct access roles. The project was developed as a Bachelor's capstone in Computer Science at Malayer University and is presented here as a public showcase of its concept, capabilities, and engineering discipline.

---

## Key Highlights

| Highlight | Details |
|---|---|
| **Incident Lifecycle Management** | Structured logging, tracking, and lifecycle management of security incidents in one organized workspace |
| **Role-Based Access Concept** | Clear separation between administrative management, analyst review, and read-only viewing |
| **Maintainable Architecture** | Clean Django architecture backed by PostgreSQL, designed for reliability and long-term maintenance |
| **Verified Reliability** | Core behavior validated by a suite of Automated Tests |
| **Web Interface** | Clean HTML and CSS interface focused on clarity for everyday incident work |

---

## Scope & Engineering Discipline

**Honest scope boundary:** CyberGuard focuses on incident **management and tracking**. It does not perform live network packet monitoring or automatic attack blocking.

**Engineering discipline:**

- **Test-backed development:** Automated Tests verify the core workflows
- **Reliable data layer:** PostgreSQL with Django's data integrity and migration workflow
- **Prototyping path:** SQLite used in early prototyping, PostgreSQL for the full setup
- **Clear separation of concerns:** each access role has a well-defined responsibility
- **Academic grounding:** designed and documented as a Bachelor's capstone project, submitted to my supervisor, with the defense ahead

---

## High-Level Conceptual Workflow

```mermaid
flowchart LR
    U["User / Browser"] --> W["Role-Based Web Layer<br/>Django"]
    W --> I["Incident Workflow<br/>Log, Track, Manage"]
    I --> DB[("PostgreSQL<br/>Persistent Storage")]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python |
| **Web Framework** | Django |
| **Database** | PostgreSQL (SQLite during early prototyping) |
| **Frontend** | HTML / CSS |
| **Testing** | Automated tests |

---

## Future Vision & Roadmap

- **Analytics & Reporting:** enhanced analytics dashboards and executive reporting exports
- **Multi-Team Readiness:** workspace support for larger organizations
- **Notifications & Webhooks:** configurable notification and webhook integration pathways (planned)
- **Ecosystem Interoperability:** optional SIEM and external tooling interoperability (planned)
- **Deployment & Hardening:** containerized deployment and operational hardening

---

## About the Author

Built by **Fateme Hamdavi**, Computer Science student at Malayer University · Academic supervisor: Dr. Maryam Heydari · GitHub: [@FatemeHamdavi2001](https://github.com/FatemeHamdavi2001)

---

> **Note:** Source code and the full academic report are kept private. This repository serves as the public showcase and overview of CyberGuard.
