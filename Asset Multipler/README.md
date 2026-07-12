# AssetFlow — Enterprise Asset & Resource Management System

> A production-ready, role-based ERP platform for tracking, allocating, and maintaining physical assets across departments.

---

## 🚀 Live Demo

Deployed on Vercel: *your-project-url.vercel.app* (update after first deploy)

---

## 🧩 Features

| Module | Capabilities |
|--------|-------------|
| **Dashboard** | KPI overview, overdue alerts, recent activity |
| **Organization Setup** | Departments, asset categories, user management (Admin only) |
| **Asset Directory** | Register, search, filter, edit assets · CSV Import & Export |
| **Allocation & Transfer** | Allocate assets, conflict detection, transfer request workflow |
| **Resource Booking** | Daily slot-view, conflict detection, shared resource calendar |
| **Maintenance** | 5-column Kanban (Pending → Approved → Technician Assigned → In Progress → Resolved) |
| **Audit Workbench** | Physical audit cycles, per-asset verification, auto discrepancy report · CSV Export |
| **Reports & Analytics** | Utilization charts, most-used/idle assets, nearing retirement, full CSV export |
| **Notifications** | All / Alerts / Approvals / Bookings tabs with real-time badge updates |

---

## 👥 Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@assetflow.com` | `Admin@123` |
| Asset Manager | `manager@assetflow.com` | `Manager@123` |
| Dept. Head | `head@assetflow.com` | `Head@123` |
| Employee | `emp@assetflow.com` | `Emp@123` |

---

## 🛠 Tech Stack

- **Frontend:** Vanilla HTML5 + CSS3 + JavaScript (ES6+)
- **Icons:** Lucide Icons (CDN)
- **Charts:** Chart.js (CDN)
- **Storage:** Browser `localStorage` (relational schema with CRUD factory)
- **Build:** Zero-build — pure static files, deploys anywhere
- **Hosting:** Vercel (static deployment)

---

## 📁 Project Structure

```
Asset Multipler/
├── index.html              # SPA entry point
├── vercel.json             # Vercel deployment config
├── .gitignore
├── README.md
├── css/
│   └── style.css           # Global design system + component styles
└── js/
    ├── db.js               # localStorage relational DB layer + seed data
    ├── engine.js           # Business logic, state machines, KPI helpers
    ├── rbac.js             # Role-based access control + navigation
    ├── auth.js             # Login / session management
    ├── app.js              # SPA shell (sidebar, topbar, routing, modals)
    ├── helpers.js          # Shared utility functions
    └── views/
        ├── dashboard.js
        ├── orgSetup.js
        ├── assetDirectory.js   # + CSV Import/Export
        ├── allocations.js
        ├── booking.js
        ├── maintenance.js
        ├── audit.js            # + CSV Export
        ├── analytics.js
        └── notifications.js
```

---

## ⚡ Local Development

No build step required — just open `index.html` in any modern browser:

```bash
# Option 1: Direct open
start index.html

# Option 2: VS Code Live Server
# Right-click index.html → Open with Live Server
```

---

## 🌐 Deploy to Vercel via GitHub

### Step 1 — Initialize Git & Push to GitHub

Open a terminal/PowerShell in your project folder and run:

```bash
git init
git add .
git commit -m "Initial commit — AssetFlow ERP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/assetflow.git
git push -u origin main
```

> Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and log in (or sign up free)
2. Click **Add New Project**
3. Click **Import** next to your `assetflow` GitHub repo
4. Vercel auto-detects it as a **Static Site** — no framework settings needed
5. Click **Deploy** 🎉

### Auto-Deploy (CI/CD)

Every `git push` to the `main` branch automatically triggers a new deployment on Vercel.

---

## 📋 CSV Import Format (Assets)

```csv
Name,Category,Serial No.,Location,Acquisition Cost (Rs),Acquisition Date (YYYY-MM-DD),Condition,Shared Resource
Dell Latitude 7420,Laptops & Computers,SN-DL7420-001,IT Dept Floor 2,62000,2024-01-15,Good,No
Conference Room A,Rooms & Spaces,,Building B Floor 1,,2023-06-01,Excellent,Yes
```

Download the template from **Assets → Template** inside the app.

---

## 📄 License

Built for the AssetFlow Hackathon. All rights reserved.
