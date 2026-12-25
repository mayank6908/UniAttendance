<div align="center">
  <img src="AUMLogo.jpg" alt="Atharva University Logo" width="120" />
  <h1>UniAttendance — Smart QR Attendance System</h1>
  <p><strong>Atharva University, Mumbai</strong></p>
  <p>A real-time, anti-proxy, dual-portal attendance management and smart QR check-in platform powered by Firebase Firestore.</p>

  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
</div>

---

## 📌 Overview

**UniAttendance** is a lightweight, zero-build web application designed to streamline classroom attendance for **Atharva University**. It consists of two tightly integrated portals synced in real time via **Firebase Firestore**:

1. **Faculty Command Center (`UniAttendance.html`)**: Manage classroom rosters, project dynamic anti-proxy QR codes, handle leave/OD approvals, review device reset requests, and export detailed Excel/CSV reports.
2. **Student Smart Check-In Portal (`UniStudentPortal.html`)**: Authenticate with single-device hardware binding, scan live classroom QR codes with last-bench zoom controls, track subject-wise 85% eligibility, and apply for Leave/OD.

---

## ✨ Key Features

### 👨‍🏫 Faculty Portal (`UniAttendance.html`)
* **Faculty Authentication Gate**: Secure login using Faculty Code and Teacher Employee ID verified against Firestore.
* **Synced Timetable & Auto-Match**: Dynamically reads the weekly master timetable (`timetableApp/mainState`) and auto-selects the active lecture based on the current clock time. Supports proxy/substitution detection.
* **Dynamic Anti-Proxy QR Projection**:
  * Generates a crisp, fullscreen-ready QR code (`UNIQ|TOKEN|CLASS_ID`) that automatically refreshes every **7 seconds**.
  * **Live Check-In Feed**: Real-time headcount progress bar, animated recent-scan ticker, and audio chime on new check-ins.
* **Classroom Roster & Lab Batch Filtering**:
  * Automatically splits merged streams into sequential lab batches (24 students per batch) when a `[Batch ...]` lab slot is active.
  * One-click manual status overrides (`P` Present, `L` Late, `A` Absent, `↺` Reset) and bulk marking.
* **Immutable Override Audit Trail**: Editing closed sessions, QR scans, or changing Absent to Present/Late triggers a mandatory reason prompt logged permanently to Firestore `auditLogs`.
* **Student Enrollment & Multi-Sheet Bulk Import**:
  * Add/edit/remove single students (restricted to assigned Class Teachers).
  * Import multi-sheet `.xlsx` / `.xls` / `.csv` workbooks using **SheetJS** with interactive **Class Merge Constraints** (combine 2–3 branches into a single merged roster).
* **Approval Queues**:
  * **Leave & On-Duty (OD) Queue**: Review student applications with attached medical certificates/documents and auto-update attendance statuses upon approval.
  * **Device Reset Requests Queue**: Approve or reject student requests when switching phones.
* **Analytics & Reporting**:
  * Real-time attendance pie chart powered by **Chart.js**.
  * Export **Single Class CSV**, **Low Attendance Defaulters (<85%) CSV**, or a **Multi-Branch Excel Workbook (`.xlsx`)** filtered by academic year (FY–BE) with a Summary sheet.
* **Adaptive UI**: Built-in Dark and Light mode toggle.

### 🎓 Student Portal (`UniStudentPortal.html`)
* **Single-Device Security Lock**: Binds a student's Roll No/PRN to a unique hardware ID (`deviceLocks` collection) to prevent proxy logins. Includes a built-in **Request Device Reset** workflow.
* **Optimized Mobile QR Scanner**:
  * Powered by `html5-qrcode` with native hardware `BarcodeDetector` support, continuous autofocus, exposure compensation, and a manual **Refocus** button.
  * **Last-Bench Zoom Controls**: Slider and preset buttons (`1× Front`, `2× Mid`, `3× Back`) for scanning projector screens from afar.
* **Weighted Slot Tracking & 85% Target Calculator**:
  * Automatically credits multi-hour lab slots based on session duration.
  * Live **85% Eligibility Warning Banner** calculating the exact number of consecutive lectures needed to reach the university threshold.
* **Subject-Wise Scores & Multi-Lecture Calendar**:
  * Individual subject progress cards showing `P / L / A` counts and percentages.
  * Toggle between a **Daily List** and an interactive color-coded **Multi-Lecture Calendar** with a slide-down daily lecture drawer.
* **Leave / OD Applications**: Submit, edit, or withdraw Medical/OD requests with file attachments (images/PDF up to 3MB).
* **Faculty Directory & CSV Export**: Searchable directory decoding short faculty codes into full names and subjects, plus one-click personal attendance CSV export.
* **Responsive Mobile Navigation**: Focused slide-out sidebar drawer on mobile viewports (`< 768px`) alongside a full multi-card dashboard on desktop.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN) |
| **Icons & Typography** | Lucide Icons, Google Fonts (`Inter`) |
| **QR Generation & Scanning** | `QRCode.js` (v1.0.0), `html5-qrcode` |
| **Data Visualization** | `Chart.js` (v4.4.1) |
| **Excel / CSV Export & Import** | `SheetJS` (`xlsx` v0.20.2) |
| **Backend & Database** | Firebase v10 Compat SDK (Authentication & Cloud Firestore) |
| **Security** | Google reCAPTCHA Enterprise, Device Hardware Binding, 7s Rotating QR Tokens |

---

## 📂 Project Structure

```text
├── AUMLogo.jpg              # Atharva University official emblem
├── UniAttendance.html       # Faculty Dashboard & Live QR Projection
├── UniStudentPortal.html    # Student Check-In Portal & Analytics
└── README.md                # Project documentation
