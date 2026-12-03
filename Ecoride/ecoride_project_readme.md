# 🚲 Ecoride — Bicycle Rental & Fleet Management System

**Academic Documentation & Client-Side Web Engineering Prototype**  
**Institution:** Bharati Vidyapeeth (Deemed to be University), Institute of Management and Entrepreneurship Development (IMED), Pune  
**Programme:** Master of Computer Applications (MCA) — Class / Division A | Roll No: 6  
**Submitted by:** Anish Samadhan Shinde  
**Submitted to:** Dr. Swati Desai  
**Academic Year:** 2026 – 2027  

---

## 📋 Overview

This repository/archive contains two primary deliverables for the **Client-Side Web Technology** coursework:

1. **Project Synopsis & Technical Report (`ecoride_anish_v2.docx`)**: A 16-page structured academic report covering the project homepage showcase, synopsis, feasibility study, SRS, multi-portal architecture, UI/UX design, module specifications, validation/security rules, 12 manual test cases, limitations, future scope, and user guide.
2. **Web Application Prototype (`Integrated_linked_v2.zip`)**: A multi-portal front-end web application built for a Pune-based smart bicycle-sharing platform. It unifies three role-specific interfaces—a **Public Discovery & Onboarding Portal**, a **Rider Dashboard**, and an **Admin Control Panel**—into a cohesive client-side architecture.

---

## ✨ Key Features

### 1. Public Discovery & Onboarding Portal (`Main/HTML/Index/`)
* **Landing Page (`index.html`)**: Sticky glassmorphic navigation bar, mobile hamburger drawer (`#menuBtn`), two-column hero banner (`Now live in Pune`), platform impact metrics, and live FC Road Station availability preview.
* **How It Works (`Work.html`)**: Step-by-step 4-stage rental onboarding guide (*Find a Station → Scan QR Code → Start Riding → Return Anywhere*).
* **Station Finder (`Stations.html`)**: Interactive split-screen station directory displaying available bikes, empty docking slots, distance, and status badges across Pune hubs (FC Road, Deccan Gymkhana, Koregaon Park, Shivajinagar, Kothrud, etc.).
* **Pricing & FAQ (`Pricing.html`)**: Transparent subscription tiers (**Pay As You Ride**, **Daily Pass @ ₹99/day**, **Monthly Pass @ ₹999/month**) paired with collapsible HTML5 `<details>` FAQ accordions.
* **Company & Support (`about_us.html`, `contact_us.html`)**: Mission overview and structured rider support contact form.
* **User Registration & Login (`register.html`, `Login.html`)**:
  * Client-side regex validation for full name ($\ge 3$ chars), email format, 10-digit Indian mobile numbers (`^[6-9]\d{9}$`), password length ($\ge 6$ chars), password confirmation match, and terms acceptance.
  * Password visibility toggle (`#showPassword`) and asynchronous `fetch()` authentication hook targeting `http://localhost:5000/login`.

### 2. Rider Dashboard Portal (`Main/HTML/User_Dashboard/`)
* **SPA-Style Dynamic View Switching (`Dashboard.html` + `Dashboard.js`)**: Uses `showPage(page)` to inject views into `#content` without full page reloads:
  * **Dashboard Overview**: Ride KPIs (25 Total Rides, 5 Favourite Stations, 120 KM Total Distance).
  * **Ride History**: Tabulated trip dates, origin/destination stations, ride durations, and fares (`₹`).
  * **Payment**: Saved payment methods, Add Card, and UPI options.
  * **Favourites**: Quick-access saved Pune docking stations.
  * **Profile & Settings**: Rider profile details and preferences (Notifications, Dark Mode, Location Services).

### 3. Admin Control Panel (`Main/HTML/Admin_Dashboard/`)
* **8-Module Operational Suite**: `index.html`, `users.html`, `bicycles.html`, `stations.html`, `rides.html`, `payments.html`, `maintenance.html`, and `analytics.html`.
* **Fleet & Revenue KPIs**: Real-time overview of Total Users (`10,248`), Total Cycles (`250` — 180 Available, 55 In Use, 15 Maintenance), and Cumulative Revenue (`₹4,82,450`).
* **Interactive Fleet Controls (`admin.js`)**:
  * Live table search filtering on docking stations (`searchStations()`).
  * Modal dialog workflow for adding new stations (`openStationModal()` / `closeStationModal()`).
  * One-click cycle servicing resolution (`markFixed()`) updating status badges to `fixed`.

---

## 🛠️ Tech Stack

* **Markup:** HTML5 (Semantic tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<details>`)
* **Styling:** CSS3 (Custom variables, Flexbox, CSS Grid, Glassmorphism) & **Bootstrap 5.2.3** (locally bundled)
* **Scripting:** Vanilla JavaScript (ES6) — DOM manipulation, Regex validation, Event handling, Fetch API
* **Typography & Icons:** Google Fonts (`Plus Jakarta Sans`, `Poppins`, `Bricolage Grotesque`), Google Material Symbols, and 38 local UI icons/media assets

---

## 📁 Project Directory Structure

```text
Integrated_linked_v2/
└── Main/
    ├── HTML/
    │   ├── Index/                  # 9 Public & Onboarding pages (index, Work, Stations, Pricing, about_us, contact_us, Login, register, Users)
    │   ├── User_Dashboard/         # Dashboard.html (Rider SPA workspace)
    │   └── Admin_Dashboard/        # 8 Admin pages (index, users, bicycles, stations, rides, payments, maintenance, analytics)
    ├── CSS/                        # 8 modular stylesheets (style.css, style_a.css, admin.css, Stations.css, Works.css, registers.css, Login.css, Dashboard.css)
    ├── JavaScript/                 # Modular ES6 scripts (script.js, Dashboard.js, admin.js)
    ├── bootstrap-5.2.3-dist/       # Local Bootstrap 5.2.3 CSS & JS bundles
    └── Icons Library/              # 38 local UI icons, logos, and demo media assets
```

---

## 🚀 Getting Started (Quick User Guide)

1. **Extract the Archive**  
   Extract `Integrated_linked_v2.zip` to a local directory while keeping the `Integrated_linked_v2/Main/` folder hierarchy intact so all relative CSS, JS, and asset paths resolve properly.

2. **Launch the Public Portal**  
   Open `Main/HTML/Index/index.html` directly in any modern browser (Chrome, Edge, Firefox, or Brave), or serve the `Main/` directory using **VS Code Live Server**.

3. **Explore Rider & Admin Portals**
   * **Public Pages:** Use the sticky top navigation bar to browse *Home*, *How It Works*, *Stations*, *Pricing*, *About*, *Contact*, *Login*, and *Get Started (Register)*.
   * **Rider Dashboard:** Open `Main/HTML/User_Dashboard/Dashboard.html` (or click **Dashboard** in the footer *Account* column) to test dynamic view switching.
   * **Admin Panel:** Open `Main/HTML/Admin_Dashboard/index.html` (or click **Admin** in the footer *Account* column) to test station search, the Add Station modal, and maintenance status updates.

---

## 📄 Technical Report Structure (`ecoride_anish_v2.docx`)

| Section | Contents |
| :--- | :--- |
| **Cover Page & TOC** | Academic metadata, evaluator details, and linked Table of Contents |
| **Part A: Project Home Page** | Annotated screenshot (`Figure 1`) and UI breakdown of the landing portal |
| **Part B: Project Synopsis** | Abstract, Problem Statement, Proposed Solution, and Keywords |
| **Part C: Sections 1 – 4** | Introduction, Objectives & Scope, Feasibility & Work Plan, Hardware/Software SRS |
| **Part C: Sections 5 – 8** | Multi-Portal Architecture (`Figure 2`), Data Flow, UI Design, Functional Modules & Implementation |
| **Part C: Sections 9 – 12** | Interaction Workflow (`Figure 3`), Regex Validation & Error Handling, 12 Test Cases (`TC-01` to `TC-12`), Results, Future Scope, User Guide & References |

---

## ⚠️ Prototype Notes & Future Scope

* **Current Scope:** All station counts, ride logs, and fleet metrics use structured client-side demonstration datasets. `Login.html` includes graceful offline error handling when no local Node.js/Express or Python/Flask server is running on port `5000`.
* **Planned Enhancements:** Full-stack REST API & MySQL/MongoDB integration, `localStorage` state persistence for offline demo edits, live Leaflet.js / Google Maps geolocation pins, and WebRTC QR code camera scanning.