# VORTEX SYSTEM

A **cinematic, cyber‑themed React application** designed for hackathon registrations, admin monitoring, and immersive user onboarding.
VORTEX blends **advanced canvas animations**, **video‑based transitions**, and **neon UI design** to create a futuristic digital experience.

---

## 🚀 Overview

VORTEX is not a typical CRUD application. It focuses on **experience‑first engineering**, combining:

* Real‑time animated vortex backgrounds
* Cinematic preloader & page transitions
* Hackathon team registration workflow
* Authentication pages (Login / Register)
* Admin control dashboard
* Fully custom CSS (no Tailwind, no UI libraries)

---

## 🧠 Core Features

### 🔥 Immersive Entry System

* Tap‑to‑enter cinematic preloader
* Intro video with glitch, flash, and scanline effects
* Smooth transition into the application

### 🌀 Binary Vortex Background

* Canvas‑based animated binary spiral
* Depth‑based scaling, opacity, and motion
* Responsive and performance‑optimized
* Used across Home, Register, and background layers

### 🎬 Page Transitions

* Full‑screen video transitions between routes
* Controlled navigation with animation locking
* No abrupt route changes

### 📝 Hackathon Registration System

* Team size selection (2–4 members)
* Dynamic participant input generation
* Leader + members structure
* Animated “sucked into vortex” submission effect
* Background music starts **only after user interaction** (browser‑safe)

### 🛡️ Admin Control Panel

* Fixed glass‑morphism navbar
* Live metric cards (users, alerts, system health)
* Activity log panel
* Designed for future backend integration

### 🔐 Authentication Pages

* Login & Register UI
* Dark cyber‑themed cards
* Smooth animations and focus effects

---

## 🧩 Tech Stack

| Layer     | Technology                            |
| --------- | ------------------------------------- |
| Framework | React (Vite)                          |
| Routing   | React Router DOM                      |
| Styling   | Pure CSS (custom, modular)            |
| Animation | Canvas API, CSS animations            |
| Media     | HTML5 Video & Audio                   |
| Fonts     | Share Tech Mono                       |
| Assets    | MP4 transitions, M4A background music |

---

## 📁 Project Structure

```
src/
│
├── components/
│   ├── Preloader.jsx
│   ├── PageTransition.jsx
│   ├── VortexBackground.jsx
│   └── VortexCanvas.jsx
│
├── pages/
│   ├── home.jsx
│   ├── login.jsx
│   ├── register.jsx
│   └── admin.jsx
│
├── styles/
│   ├── index.css
│   ├── auth.css
│   ├── admin.css
│   ├── preloader.css
│   ├── register.css
│   └── transition.css
│
├── App.jsx
├── main.jsx
└── assets/
    ├── logo.jpg
    ├── transition.mp4
    ├── secondpart_fixed.mp4
    └── vortex_music.m4a
```

---

## ▶️ Running the Project

### 1. Install Dependencies

```bash
npm install
```

### 2. Start Development Server

```bash
npm run dev
```

### 3. Open in Browser

```
http://localhost:5173
```

---

## ⚠️ Important Design Notes

* Audio playback **never auto‑plays** (browser compliant)
* Canvas animations are optimized with `requestAnimationFrame`
* Z‑index layers carefully managed (canvas → overlay → UI)
* No external animation libraries used
* Entire UI is framework‑agnostic CSS

---

## 🛠️ Extensibility

This project is designed to scale easily:

* Plug backend APIs into:

  * Login
  * Registration
  * Admin metrics
* Add authentication guards
* Convert Admin Dashboard into a real‑time analytics panel
* Integrate WebSockets for live updates
* Add domain / problem‑statement selection (future roadmap)

---

## 🎯 Vision

**VORTEX** is built to demonstrate:

* Advanced frontend engineering
* Control over rendering, animation, and UX
* Clean separation of logic, visuals, and effects
* A production‑grade hackathon platform foundation

> *Enter the vortex. Build what the future remembers.*

---

## 📜 License

This project is currently **private / experimental**.
Reuse or distribution should be done only with author permission.

---

## 👤 Author

**Devangshu Pandey**
Frontend Engineer | Full‑Stack Aspirant | Defense Tech Enthusiast
