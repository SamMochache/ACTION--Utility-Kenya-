# 🚀 Smart Utility & Services Platform

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-REST-green?logo=django)](https://www.django-rest-framework.org/)
[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-frontend-yellow?logo=vite)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue?logo=typescript)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-UI-38b2ac?logo=tailwind-css)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-containerized-2496ed?logo=docker)](https://www.docker.com/)
[![CI/CD](https://img.shields.io/github/actions/workflow/status/yourusername/yourrepo/ci.yml?label=CI%2FCD&logo=github)](https://github.com/yourusername/yourrepo/actions)
[![Deployment](https://img.shields.io/badge/Deployed-Vercel%20%2B%20Railway-black?logo=vercel)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A full-stack platform for managing **utility payments** and **service bookings** in Kenya.  
Built with **Django REST Framework**, **React + Vite + TypeScript**, **TailwindCSS**, and **MPESA Daraja API**.  

---

## 📸 Screenshots

> Replace with actual screenshots of your app once ready.

| Landing Page | Vendor Dashboard | Customer Dashboard |
|--------------|------------------|--------------------|
| ![Landing](screenshots/landing.png) | ![Vendor](screenshots/vendor-dashboard.png) | ![Customer](screenshots/customer-dashboard.png) |

---

## 🛠 Tech Stack

| Layer         | Technology |
|---------------|------------|
| **Frontend**  | React 18, Vite, TypeScript, TailwindCSS, shadcn/ui, React Router, React Query/Zustand |
| **Backend**   | Python 3.11, Django REST Framework, JWT (SimpleJWT), DRF Filters |
| **Database**  | PostgreSQL (with Docker), SQLite (dev mode) |
| **Payments**  | MPESA Daraja API (STK Push flow) |
| **Analytics** | Recharts / D3.js |
| **CI/CD**     | GitHub Actions |
| **Deployment**| Vercel (frontend), Railway/Render/DigitalOcean (backend) |
| **Dev Tools** | Docker, ESLint, Prettier, Black, Pytest |

---

## 🗓️ Project Roadmap

### ✅ Sprint 0 — Setup (1–2 days)
**Goal:** Prepare environment & repositories.  
**Tasks:**
- [x] Set up GitHub repo (frontend + backend in monorepo or separate repos).
- [x] Initialize Django project (`django-admin startproject`).
- [x] Initialize React + Vite + TypeScript project.
- [x] Setup Docker (`docker-compose` for backend + frontend).
- [x] Setup linting & formatting (**Black** for Python, **ESLint + Prettier** for TypeScript).
- [x] Add GitHub Actions workflow (lint/test/build).

---

### 🟦 Sprint 1 — Backend Foundation (1 week)
**Goal:** Build backend structure with authentication & base models.  
**Tasks:**
- Install **Django REST Framework**.
- Configure **JWT authentication** (`djangorestframework-simplejwt`).
- Create core models:
  - `User` (roles: Admin, Vendor, Customer).
  - `Service` (title, description, price, vendor, availability).
  - `Transaction` (user, service, amount, status).
- Setup serializers & viewsets for CRUD.
- Add search & filtering (DRF filters).
- Write basic unit tests (**Pytest**).

---

### 🟩 Sprint 2 — Frontend Foundation (1 week)
**Goal:** Build base UI & authentication flow.  
**Tasks:**
- Setup **React + Vite + TailwindCSS + shadcn/ui**.
- Implement routing (**React Router**).
- Authentication flow (login/signup with JWT).
- Global state management (**React Query** or **Zustand**).
- Navbar + basic dashboard shell (role-based: Customer vs Vendor).
- Landing page with CTA: *"Pay bills / Book service"*.

---

### 🟧 Sprint 3 — Payments & Services (2 weeks)
**Goal:** Implement MPESA + booking system.  
**Tasks:**
- Integrate **MPESA Daraja API** in Django backend (STK Push flow).
- Store transaction logs (success/fail).
- Create booking flow:
  - Customer selects service.
  - Picks time/date.
  - Confirms & pays via MPESA.
- Vendor dashboard: list of bookings + payment status.
- Customer dashboard: history of bookings & payments.

---

### 🟨 Sprint 4 — Analytics & Vendor Features (2 weeks)
**Goal:** Add value with dashboards & reporting.  
**Tasks:**
- Vendor analytics (monthly revenue, customers served).
- Expense tracker for customers (visualize spending).
- Graphs with **Recharts** or **D3.js**.
- Export reports (CSV / PDF).
- Notifications (email or SMS on successful booking).

---

### 🟪 Sprint 5 — Polish & Deployment (1 week)
**Goal:** Make it portfolio-ready.  
**Tasks:**
- Add **PWA support** (offline access).
- Improve UI/UX (responsive, mobile-first).
- Add proper error handling (toast notifications).
- Deploy backend (**Railway / Fly.io / Render / DigitalOcean**).
- Deploy frontend (**Vercel / Netlify**).
- Setup custom domain (`yourname.dev`).
- Add **CI/CD pipeline** (auto deploy from GitHub).

---

### 🟫 Sprint 6 — Showcasing (3–4 days)
**Goal:** Market the project.  
**Tasks:**
- Write blog post: *“Building a Kenyan Smart Utility Platform with Django & React”*.
- Record 5-min demo video (walkthrough).
- Update **LinkedIn** & **Twitter/X** with project link.
- Create polished GitHub **README** with:
  - Screenshots
  - Features
  - Tech stack
  - Setup guide

---

## 🎯 Final Deliverables
- 🌍 **Live deployed app** (accessible online).  
- 📂 **GitHub repo** with clean docs.  
- 🎥 **Demo video** & blog post.  
- 💼 **Polished portfolio piece** (shows problem-solving, full-stack mastery, and relevance to Kenya).  

---
