# Codexa Command

> **Multi-industry operations dashboard SaaS** — adapts dynamically across 14+ service industries with one click.

🌐 **Live Demo:** [command.codexa.site](https://command.codexa.site)  
🏢 **Built by:** [Codexa](https://www.codexa.site) — *Where Code Meets Innovation*

---

## 🚀 What is Codexa Command?

Codexa Command is a production SaaS platform that gives service businesses a complete operational dashboard out of the box. Instead of building separate tools for each industry, Command uses a configurable system that **adapts the entire UI and workflows across 14+ industries** — transportation, cleaning, dental, auto glass, medical, barber shops, real estate, and more.

One codebase. One product. Many industries.

---

## ✨ Key Features

- **Multi-industry adaptation** — switch industry at login and the whole dashboard reconfigures (terminology, fields, workflows)
- **Real-time job updates** — staff and admins see job status changes live
- **Staff Portal & Admin Panel** — role-based access with separate experiences for staff and admins
- **Activity Log & Reports** — full audit trail of every action across the platform
- **Stripe-powered subscriptions** — live mode billing with checkout, webhooks, customer portal, and a payout flow
- **Staff invite system** — invite team members via email with secure password setup
- **Notifications dropdown** — in-app notifications for important events
- **PWA support** — installable on mobile/desktop, works offline
- **Row-Level Security (RLS)** — sensitive tables protected at the database level

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React, Vite, JavaScript, HTML, CSS |
| **Backend / Database** | Supabase (PostgreSQL, Auth, Row-Level Security) |
| **Serverless Functions** | Netlify Functions (5 production functions) |
| **Hosting / CI/CD** | Netlify (auto-deploy from GitHub) |
| **Payments** | Stripe (live mode — checkout sessions, webhooks, customer portal) |
| **Email** | SMTP via custom support@codexa.site domain |
| **Other** | PWA, Service Workers, real-time subscriptions |

---

## 🏗️ Architecture Highlights

- **Industry configuration system** — a single `industryConfig.js` defines terminology, default workflows, and field labels for each industry. Adding a new industry takes minutes, not days.
- **Five Netlify Functions** — staff invitation, password setup, admin operations, Stripe webhook handler, and payout webhook
- **Supabase RLS policies** — every sensitive table has row-level security so users can only see their own organization's data
- **Stripe live mode** — full subscription lifecycle handled via webhooks: checkout → active → updated → cancelled

---

## 📸 Screenshots

*Screenshots coming soon — see the live demo at [command.codexa.site](https://command.codexa.site)*

---

## 🔒 About this repo

This is a **public showcase repository**. The actual source code for Codexa Command is kept in a private repository because Command is an active SaaS product with real customers.

This README exists so engineers, recruiters, and collaborators can see what's been built without exposing proprietary code.

---

## 👋 About the Founder

I'm **Manhal Naji**, a full-stack developer based in Houston, TX, and the founder of [Codexa](https://www.codexa.site).

Codexa builds smart, modern digital products — web apps, SaaS platforms, mobile apps, and digital tools — for service businesses.

I'm currently open to **full-stack developer / software engineer roles** (Houston or remote).

📫 **Contact:** [manhal.isc@gmail.com](mailto:manhal.isc@gmail.com)  
💼 **LinkedIn:** [linkedin.com/in/manhal-naji-55024b148](https://www.linkedin.com/in/manhal-naji-55024b148)  
🌐 **Website:** [codexa.site](https://www.codexa.site)
