# Nebras Soft — Role-Isolated School ERP Android Clients

[العربية (Arabic Version)](./README.ar.md)

Offline-first, single-file HTML/CSS/JS Android client applications engineered for the **Nebras Soft Multi-Tenant School ERP** ecosystem. Designed for private schools operating in environments with intermittent electricity and internet connectivity.

> **Backend Repository:** [nebras-soft-school-erp-backend](https://github.com/thabitabdullahyahyasalemsuwaid-tech/nebras-soft-school-erp-backend)

## Architecture Highlights

* **Role-Isolated Applications:** Instead of a monolithic app with hidden tabs, each operational role receives a dedicated, lightweight Android APK to minimize attack surface and simplify daily workflows.
* **Zero-Trust Client Model:** Clients act strictly as untrusted presentation layers. All authentication, RBAC verification, tenant isolation, PIN checks, and data validation are enforced server-side.
* **Offline-First Sync Queue:** Field operations (attendance, grades, fee receipts) are queued locally in browser storage (`localStorage` / `IndexedDB`) and synchronized safely in batches with server-side idempotency keys once connectivity returns.
* **Zero-Build Portability:** Built with vanilla HTML5, CSS3, JavaScript (ES6+), and inline SVG—eliminating heavy build pipelines and enabling direct Android WebView/APK packaging.

## Applications Directory

| Directory | Target Role | Core Responsibilities |
| :--- | :--- | :--- |
| `principal-app/` | School Owner, Principal & Vice Principal | School setup, staff/class management, announcements, dual-lock exam approvals, financial oversight, and system locks. |
| `teacher-app/` | Teachers | Daily attendance recording, monthly grade entry for assigned classes/subjects, homework, and student notes. |
| `accountant-app/` | School Accountant | Tuition fee collection, installment tracking, PIN-protected refunds/discounts, payroll, and daily financial reports. |
| `control-app/` | Exam Control Committee | Blind grading sheets, secret seating numbers, exam result compilation, and dual-lock (`headLocked`) verification. |
| `parent-app/` | Parents / Guardians | Read-only portal for linked children (`linkedStudentIds`): attendance logs, grades, exam results, fee balances, and school notices. |

## Security & Data Handling

* **No Hardcoded Secrets:** API endpoints and school identifiers are configured per deployment; session tokens are managed securely with server-side expiration and revocation.
* **Strict Ownership Boundaries:** Even if a client request is intercepted or modified, the backend rejects unauthorized cross-tenant, cross-class, or cross-student access attempts.
* **Automated Notifications:** Critical events (attendance alerts, fee receipts, published grades) trigger automated WhatsApp/SMS notifications via the backend's Termux bridge.

## Deployment & Packaging

Each application resides in its own directory as a self-contained web bundle ready to be packaged into an Android APK (via WebView wrapper) or hosted as a lightweight Progressive Web App (PWA).

## Author

**Thabit Abdullah Yahya Salem Suwaid**  
*Creator & Sole Developer (Nebras Soft)*  
GitHub: [@thabitabdullahyahyasalemsuwaid-tech](https://github.com/thabitabdullahyahyasalemsuwaid-tech)
