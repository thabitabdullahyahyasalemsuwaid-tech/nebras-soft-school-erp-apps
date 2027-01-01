# Nebras Soft — Multi-Tenant Offline-First School ERP (5-App Ecosystem)

A lightweight, **Zero-Trust**, **Offline-First** School Management Ecosystem engineered to operate reliably in low-connectivity environments with intermittent electricity and internet access. Built as single-file HTML5/CSS3/Vanilla JS clients packaged into native Android APKs, backed by a zero-cost serverless architecture (**Google Apps Script**, **Firebase Realtime Database**, and a **Termux WhatsApp Automation Bridge**).

> **Backend & Automation Repository:** *(Link your Backend GitHub repository here)*

---

## Real-World Multi-Tenant Deployments

Architected with strict tenant isolation (`SCHOOL_ID` and dedicated API endpoints), this single codebase is actively deployed in production across two private schools in Al-Hudaydah Governorate, Yemen:

1. **Al-Salaam Private School (Zabid):** Full electronic school administration deployment, student records protection, and automated parent notifications.
2. **Ismail Haniyeh Private School (Al-Tuhayta):** End-to-end digital school management deployment, attendance/grading digitization, and automated WhatsApp alerts.

---

## Ecosystem Architecture (5 Role-Isolated Android Clients)

To enforce strict Role-Based Access Control (RBAC) and eliminate privilege escalation risks, each operational role is isolated into its own dedicated Android client:

| # | Application | Directory | Core Responsibilities | Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **Principal & Vice Principal App** | `principal-app/` | Executive dashboard, full staff/student/parent CRUD & soft-delete archiving, class & subject assignment, dual-lock control sheet approval, PIN-protected financial approvals, announcements, and system locks (`423`). | ✅ **v1.7.0 (Production)** |
| 2 | **Teacher App** | `teacher-app/` | Fast offline daily attendance, monthly grade entry, and homework/behavior notes scoped strictly to assigned classes. | 🚧 In Progress |
| 3 | **Control Committee App** | `control-app/` | Exam grading, blind-number processing, and `headLocked` verification prior to principal release. | ⏳ Planned |
| 4 | **Accountant App** | `accountant-app/` | Tuition fees, payment receipts, discount/refund requests, and daily financial reconciliation. | ⏳ Planned |
| 5 | **Parent Portal App** | `parent-app/` | Read-only access to children's attendance, published exam results, fee statements, and school notices. | ⏳ Planned |

---

## Engineering & Security Architecture

- **Offline-First Sync Engine:** Local operation queue (`localStorage`) featuring `idempotencyKey` deduplication, `isSyncing` concurrency locks, and **Snapshot Merge** to prevent lost updates when new actions are queued during active synchronization.
- **Zero-Trust & Cross-User Isolation:** Every queued payload is bound to `ownerUser` and dynamically refreshed with the active `sessionToken`, preventing cross-account queue hijacking on shared devices.
- **Network & Server Resilience:** Hardened `fetch` requests with `AbortController` timeouts (15s), safe JSON parsing against captive portals/HTML error pages (`502`), and structured handling of `401` (Session Expired), `402` (License Expired), and `423` (System Vacation/Grade Lock).
- **XSS-Free & WebView-Safe UI:** 100% safe DOM rendering (`textContent` / `createElement` — zero `innerHTML`), custom HTML confirmation modals (preventing broken native `window.confirm` in Android WebView), and `Double-Submit` form guards.
- **Automated WhatsApp Delivery:** Integrated with a local **Termux** bridge featuring an `expiresAt` TTL (12 hours) to prevent delayed midnight broadcasts after extended offline outages.

---

## Deployment Configuration

Before packaging any client (`*/index.html`) into an Android APK for a school deployment, configure `APP_CONFIG`:

```javascript
const APP_CONFIG = {
  API_URL: "[https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec](https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec)",
  SCHOOL_ID: "YOUR_SCHOOL_ID",
  APP_ROLE: "PRINCIPAL",
  APP_VERSION: "1.7.0"
};
