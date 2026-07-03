# ElectraPay
# ⚡ ElectraPay — Enterprise Smart Electricity Bill Management Portal

**ElectraPay** is a frameworkless, hyper‑optimized electricity management engine built with pure HTML5, CSS3, and Vanilla JavaScript. It delivers a premium glassmorphic UI, real‑time reactive state synchronization, advanced tiered billing, anomaly detection, and a GPU‑accelerated circuit canvas — all without any external libraries or frameworks.

---

## ✨ Key Features

### 🧠 Non‑Linear Reactive Architecture
- **Proxy‑based global state engine** with automatic `localStorage` persistence.
- **Custom event bus** (`coreStateEngineRefresh`) updates all open tabs on data changes.
- 13 interconnected workspaces (pages) sharing a single reactive data tree.

### ⚡ Advanced Tiered Billing Engine
- Industrial‑grade consumption tiers (0‑200 / 201‑500 / 501+ kWh) with per‑unit rate escalation.
- Automatic calculation of **Fuel Adjustment Charges**, **Electricity Duty**, and **Tax**.
- Safe floating‑point operations with `toFixed(2)` to avoid rounding bugs.
- **Anomaly detection** using statistical Z‑score analysis on historical readings (alerts for load surges or voltage drops).

### 🎨 Premium Cyber‑Glassmorphism UI
- GPU‑composited `transform: translate3d()` and `opacity` for 60 FPS animations.
- Neon glow borders (`drop-shadow`), frosted glass cards with `backdrop-filter: saturate(200%)`.
- Animated circuit‑line background canvas with `requestAnimationFrame` loop (low‑overhead, 50 dynamic lines).

### 🔐 Security & XSS Protection
- **No `innerHTML`** — all dynamic content uses `textContent` to prevent injection attacks.
- Payment card fields scrubbed into obfuscated token IDs (`TXN‑XXXXXXXX`).
- Input sanitization via regex stripping of dangerous tags and event handlers.

### 💳 Mock Payment Gateway
- Demo payment flow supporting UPI, Debit/Credit Card, and Net Banking.
- Generates printable digital receipts with transaction IDs and QR code placeholders.

### 📈 Usage Analytics & Complaint Center
- Interactive Canvas‑drawn bar chart of monthly consumption.
- Anomaly flagging directly on the chart.
- Complaint registration with status tracking (Open / In Progress / Resolved).

### 📱 Fully Responsive
- Fluid grid layouts adapt from widescreen monitors to mobile phones.
- Sticky navigation bar with dynamic link visibility based on auth state.

---

## 🚀 Live Demo

Open `index.html` in any modern browser. No installation, no build step, no server required.

> **Demo Account**  
> Consumer ID: `EP-994821-X`  
> Password: `demo`

---

## 🛠️ Technology Stack

| Layer                | Technology                           |
| -------------------- | ------------------------------------ |
| **Markup**           | Semantic HTML5                       |
| **Styling**          | CSS3 Custom Variables, GPU Compositing |
| **Scripting**        | Vanilla JavaScript (ES6+)            |
| **State Management** | Proxy‑based Reactive Store           |
| **Persistence**      | Browser `localStorage`               |
| **Charts**           | Native Canvas API                    |
| **Animations**       | `requestAnimationFrame`, CSS Transforms |

> Zero dependencies: no Bootstrap, Tailwind, React, Angular, or jQuery.

---

## 📂 Project Structure
