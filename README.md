<div align="center">
  <img src="AUMLogo.jpg" alt="Atharva University Logo" width="120" />
  <h1>UniAttendance — Faculty Attendance & Smart QR System</h1>
  <p><strong>Atharva University, Mumbai</strong></p>
  <p>A real-time, anti-proxy faculty attendance management and smart QR projection platform powered by Firebase Firestore.</p>

  <p>
    <a href="https://uniattendance-lbrj.onrender.com" target="_blank">
      <img src="https://img.shields.io/badge/🚀_Live_Demo-Open_Website-4F46E5?style=for-the-badge" alt="Live Demo" />
    </a>
  </p>

  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
</div>

---

## 🌐 Live Demo

Try out the deployed faculty dashboard directly in your browser:

👉 **[Open UniAttendance Live Demo](https://uniattendance-lbrj.onrender.com)**

*(Replace `https://YOUR-LIVE-DEMO-URL.com` with your actual GitHub Pages / Firebase Hosting / Vercel / Netlify URL.)*

---

## 📌 Overview

**UniAttendance** is a lightweight, zero-build web application designed to streamline classroom attendance management for faculty at **Atharva University**. Synced in real time via **Firebase Firestore**, it enables faculty to manage classroom rosters, project dynamic anti-proxy QR codes, handle leave/OD approvals, review device reset requests, and export detailed Excel/CSV reports.

---

## ✨ Key Features

- **Faculty Authentication Gate**: Secure login using Faculty Code and Teacher Employee ID verified against Firestore.
- **Synced Timetable & Auto-Match**: Dynamically reads the weekly master timetable (`timetableApp/mainState`) and auto-selects the active lecture based on the current clock time. Supports proxy/substitution detection.
- **Dynamic Anti-Proxy QR Projection**:
  - Generates a crisp, fullscreen-ready QR code (`UNIQ|TOKEN|CLASS_ID`) that automatically refreshes every **7 seconds**.
  - **Live Check-In Feed**: Real-time headcount progress bar, animated recent-scan ticker, and audio chime on new check-ins.
- **Classroom Roster & Lab Batch Filtering**:
  - Automatically splits merged streams into sequential lab batches (24 students per batch) when a `[Batch ...]` lab slot is active.
  - One-click manual status overrides (`P` Present, `L` Late, `A` Absent, `↺` Reset) and bulk marking.
- **Immutable Override Audit Trail**: Editing closed sessions, QR scans, or changing Absent to Present/Late triggers a mandatory reason prompt logged permanently to Firestore `auditLogs`.
- **Student Enrollment & Multi-Sheet Bulk Import**:
  - Add/edit/remove single students (restricted to assigned Class Teachers).
  - Import multi-sheet `.xlsx` / `.xls` / `.csv` workbooks using **SheetJS** with interactive **Class Merge Constraints** (combine 2–3 branches into a single merged roster).
- **Approval Queues**:
  - **Leave & On-Duty (OD) Queue**: Review student applications with attached medical certificates/documents and auto-update attendance statuses upon approval.
  - **Device Reset Requests Queue**: Approve or reject student requests when switching phones.
- **Analytics & Reporting**:
  - Real-time attendance pie chart powered by **Chart.js**.
  - Export **Single Class CSV**, **Low Attendance Defaulters (<85%) CSV**, or a **Multi-Branch Excel Workbook (`.xlsx`)** filtered by academic year (FY–BE) with a Summary sheet.
- **Adaptive UI**: Built-in Dark and Light mode toggle.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN) |
| **Icons & Typography** | Lucide Icons, Google Fonts (`Inter`) |
| **QR Generation** | `QRCode.js` (v1.0.0) |
| **Data Visualization** | `Chart.js` (v4.4.1) |
| **Excel / CSV Export & Import** | `SheetJS` (`xlsx` v0.20.2) |
| **Backend & Database** | Firebase v10 Compat SDK (Authentication & Cloud Firestore) |
| **Security** | Google reCAPTCHA Enterprise, 7s Rotating QR Tokens |

---

## 📂 Project Structure

```text
├── AUMLogo.jpg              # Atharva University official emblem
├── UniAttendance.html       # Faculty Dashboard & Live QR Projection
└── README.md                # Project documentation
