<div align="right">
  <a href="README.ar.md">العربية</a> | <strong>English</strong>
</div>

# Nebras Soft — Multi-Tenant Offline-First School ERP (5-App Ecosystem)

![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-dc2626)
![Architecture](https://img.shields.io/badge/Architecture-Offline--First-10b981)
![Security](https://img.shields.io/badge/Security-Zero--Trust-0f172a)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20Vanilla%20JS%20%7C%20Android%20WebView-2563eb)

> *Nebras* (Arabic for "guiding light") is an independent educational software initiative designed and engineered from scratch by **Thabit Suwaid**.

A production-ready, **Zero-Trust**, **Offline-First** School Management Ecosystem engineered to operate reliably in low-connectivity environments with unstable internet access. Built as five role-isolated, single-file HTML5/CSS3/Vanilla JS clients packaged into lightweight Android APKs, backed by a zero-cost serverless infrastructure (**Google Apps Script**, **Firebase Realtime Database**, and a **Termux WhatsApp Automation Bridge**).

> **Backend & Automation Repository:** [`nebras-soft-school-erp-backend`](https://github.com/thabitabdullahyahyasalemsuwaid-tech/nebras-soft-school-erp-backend)  
> **Latest Official Release:** `v1.0.0` | **License:** All Rights Reserved (Academic Review Only)

---

## Problem Statement & Engineering Motivation

Schools in low-infrastructure regions face unstable mobile networks, frequent connection drops, and legacy Android hardware. Traditional cloud-dependent web ERPs fail under these conditions—dropping attendance records, duplicating financial receipts, or failing to render on older Android WebView engines.

**Nebras Soft** solves this by shifting execution to **Offline-First** mobile clients with strict cryptographic integrity, deterministic queue synchronization, and zero hosting overhead—enabling schools to digitize administration, grading, accounting, and parent communication without recurring server costs.

---

## Real-World Multi-Tenant Deployments

Architected with strict tenant isolation (`SCHOOL_ID` and dedicated API endpoints), this codebase is deployed in production across two private schools in Al-Hudaydah Governorate, Yemen:

1. **Al-Salaam Private School (Zabid):** Electronic school administration, student record protection, and automated parent notifications.
2. **Ismail Haniyeh Private School (Al-Tuhayta):** End-to-end digital school management, attendance/grading digitization, and automated WhatsApp alerts.

---

## Ecosystem Architecture (5 Role-Isolated Android Clients)

To enforce strict Role-Based Access Control (RBAC) and eliminate client-side privilege escalation, each operational role is isolated into its own dedicated Android application:

| # | Application | Directory | Core Responsibilities | Version & Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **Principal & Vice Principal App** | `principal-app/` | Executive dashboard, full staff/student/parent CRUD & soft-delete archiving, class & subject assignment, dual-lock control sheet approval, PIN-protected financial approvals, announcements, and system locks (`423`). | ✅ **v1.7.0 (Production)** |
| 2 | **Teacher App** | `teacher-app/` | Fast offline daily attendance with live summary, monthly & year-work grade entry (with exam-absent toggle), and homework/behavior notes scoped strictly to assigned classes. | ✅ **v1.1.1 (Production)** |
| 3 | **Control Committee App** | `control-app/` | Final exam grading, `CSPRNG` blind-number (secret code) processing, grade sheet verification, and Control Head lock (`headLocked`) prior to principal release. | ✅ **v1.1.3 (Production)** |
| 4 | **Accountant App** | `accountant-app/` | Tuition fee management, `CSPRNG` official payment receipts, PIN-guarded discount/refund requests with pending caps, and daily cash reconciliation. | ✅ **v1.1.2 (Production)** |
| 5 | **Parent Portal App** | `parent-app/` | Multi-child switching, daily attendance logs, dual-locked published exam results, fee statements & official receipts, school notices, and offline excuse submission. | ✅ **v1.1.1 (Production)** |

---

## Security & Distributed Systems Architecture

All five clients passed a strict line-by-line forensic audit across security, distributed offline resilience, and legacy WebView compatibility:

- **Zero-XSS & WebView-Safe DOM:** 100% free of `innerHTML`, `outerHTML`, `document.write`, `alert`, `confirm`, and `prompt`. All UI components and modals are constructed via safe DOM APIs (`createElement` / `textContent`), avoiding modern JS syntax (`??`, `?.`) that breaks older Android WebView engines.
- **Cryptographic Randomness (`CSPRNG`):** Uses `window.crypto.getRandomValues` to generate blind exam secret numbers, official receipt identifiers, and `idempotencyKey` tokens.
- **Tenant & Shared-Device Isolation:** Strict `SCHOOL_ID` and `ownerUser` scoping across `localStorage` caches and queues, paired with full `resetMemoryState()` cleanup (clearing credentials, banners, and in-memory state) on logout or session expiry (`401`).
- **Hardened Offline Sync Engine:**
  - **Strict FIFO & Snapshot Merge:** Preserves chronological operation order on network failure while preventing race-condition data loss when new operations are queued during active sync.
  - **Poison-Pill Protection:** Automatically isolates permanent server rejections (`400`, `403`, `404`, `422`, `423`) with rollback and clear user alerts so a single invalid request never blocks the queue.
  - **Sync-Before-Fetch:** Flushes pending local mutations before pulling fresh server state to prevent overwriting offline work.
- **Network & Server Resilience:** `AbortController` request timeouts (15s), safe JSON parsing against captive portals/HTML error pages (`502`), and structured handling of `401` (Session Expired), `402` (License Expired), and `423` (System/Grade Lock).
- **Precision Math & Data Integrity:** Fixed-point financial rounding (`roundMoney`), strict separation of zero (`0`) scores from ungraded (`null`) entries, and double-submit button guards (`guardButton`).
- **Smart WhatsApp TTL Protection:** Integrated with a local **Termux** bridge featuring a 12-hour `expiresAt` TTL that suppresses stale WhatsApp alerts upon late reconnection while preserving core academic and attendance records.

---

## Deployment Configuration

Before packaging any client (`*/index.html`) into an Android APK for a school deployment, configure `APP_CONFIG` at the top of the script:

```javascript
const APP_CONFIG = {
  API_URL: "[https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec](https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec)",
  SCHOOL_ID: "YOUR_SCHOOL_ID",
  APP_ROLE: "PRINCIPAL", // PRINCIPAL | TEACHER | CONTROL | ACCOUNTANT | PARENT
  APP_VERSION: "1.0.0",
  REQUEST_TIMEOUT_MS: 15000
};
```

---

## Author & Maintainer

**Thabit Abdullah Yahya Salem Suwaid**  
Independent Developer — Zabid, Al-Hudaydah, Yemen  
Focus: Computer Science, Cybersecurity, Offline-First Mobile Systems & Serverless Architectures.

---

## License & Intellectual Property

**All Rights Reserved © 2027 Thabit Abdullah Suwaid.**  
This repository is published strictly for **academic evaluation, scholarship committees, and portfolio review**. Copying, redistributing, modifying, or using this codebase (in whole or in part) for commercial or production purposes without explicit written permission from the author is strictly prohibited.
