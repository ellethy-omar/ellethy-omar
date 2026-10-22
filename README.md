# Oh you're finally awake, let me introduce myself

**Software Engineering Student | Full-Stack Developer**
I build things that work — and when something breaks, I fix it.

---

## About Me
- Hands-on experience across **telecom, banking, and IT** sectors
- Skilled in **Spring Boot, TypeScript, Node.js/Express, React, MySQL, MongoDB, Docker**
- Strong background in **REST APIs, WebSockets, CI/CD pipelines, and system integration**
- Published a **browser extension with 800+ active users** on Chrome & Firefox
- Led backend teams and managed production systems with real-world uptime standards
- Open to collaboration and exciting software engineering opportunities

---

## My Projects


<a href="https://wawebdesigner.com" target="_blank">
  <h3>WhatsApp Web Designer — Extension + Community Gallery &nbsp;<img src="WhatsApp_icon-128.png" alt="" width="36" align="center"/></h3>
</a>

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Web%20Store-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/whatsapp-web-designer/hdkdhbdempmjlhbdinealjgoeakmadbl)
[![Firefox Add-on](https://img.shields.io/badge/Firefox-Add--on-FF7139?logo=firefox&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/whatsapp-web-designer/)
[![Gallery](https://img.shields.io/badge/Marketplace-Gallery-722F37)](https://gallery.wawebdesigner.com)
[![Rating](https://img.shields.io/badge/Rating-4.3%20⭐-yellow)](https://addons.mozilla.org/en-US/firefox/addon/whatsapp-web-designer/reviews/)
[![Users](https://img.shields.io/badge/Active%20Users-1K%2B-brightgreen)]()
[![Crowdin](https://badges.crowdin.net/whatsapp-web-designer/localized.svg)](https://crowdin.com/project/whatsapp-web-designer)

A **cross-browser extension** (Chrome & Firefox) that gives users full control over WhatsApp Web's look and feel, plus a **full-stack marketplace** where the community shares what they make with it.

**The extension**
- 🎨 Apply preset themes or build your own from scratch
- 🖼️ Custom backgrounds for chats, the contact list & welcome screen
- 🔊 Custom sounds for incoming messages · 📐 resizable contacts sidebar
- 📤 Import/export themes and "moods" (theme + backgrounds + fonts + sound in one file)
- 🌍 Community-translated on [Crowdin](https://crowdin.com/project/whatsapp-web-designer)

**The marketplace** — creators upload an extension export; everyone else previews it on a live WhatsApp Web mockup, likes it, and downloads it back into the extension.
- **Upload pipeline:** browser validates the export (schema + magic-byte checks) → direct upload to a Cloudflare Worker / R2 → AWS Lambda security scan → admin moderation. The UI polls the status and shows each stage live.
- **Security:** httpOnly-cookie JWTs, TOTP 2FA, and step-up 2FA before editing or deleting published content. Eight separate token secrets, Argon2id, layered rate limits.
- **Backend engineering:** Postgres full-text and trigram search, a Redis cache that keeps serving from the database when Redis is down, with stampede locks. Email is spread across four providers based on remaining quota, with automatic failover.
- **Admin console:** moderation queue, user/theme bans, reports, and a platform-usage dashboard (R2, Cloudinary, email quotas).
- **Ops:** native ARM64 Docker builds on GitHub Actions, zero-downtime blue/green deploys behind Caddy on an Oracle Ampere VM, one-click rollback.

**Tech:**
Extension — `JavaScript (ES6)` · `IndexedDB` · `WebExtension APIs` · `MVC
Web` — `Next.js 16` · `React 19` · `TypeScript` · `TanStack Query` · `Tailwind 4` · `Zod
API` — `NestJS 11` · `Prisma` · `PostgreSQL 17` · `Redis` · `Cloudflare R2/Workers` · `AWS Lambda` · `Docker`


---

### 🎵 Beatza — SoundCloud Clone

[![GitHub](https://img.shields.io/badge/GitHub-Repo-181717?logo=github)](https://github.com/SWE-S26/Backend-Team5)
[![Docs](https://img.shields.io/badge/Swagger-API%20Docs-85EA2D?logo=swagger&logoColor=black)](https://new-beatza-swagger.netlify.app/)

A full-featured music streaming platform inspired by SoundCloud, built with a
production-grade backend architecture.

**Role: Backend Team Lead** *(Team of 4)*
- Architected the backend following best practices and design patterns (Singleton, etc.)
- Built a CI/CD pipeline that achieved **99% uptime** with near-zero downtime across deployments
- Designed and documented **150+ REST API endpoints** (174 total) via Swagger
- Developed caching strategies and automated database backup solutions
- Resolved production incidents and maintained system stability under real-world load

**Integrations:**
- 💳 **Stripe** — payment processing
- 🔔 **Firebase** — push notifications
- 🔐 **OAuth & QR Login** — frictionless authentication flows
- 🖼️ **Cloudinary** — image asset management
- 🎵 **Publitio** — audio file storage and streaming

**Tech Stack:** `Node.js` · `REST API` · `CI/CD` · `Firebase` · `Stripe` · `Cloudinary` · `Publitio`

---

### 🍔 QuickBite — Uber Eats Clone with AI Chat

[![GitHub](https://img.shields.io/badge/GitHub-Repo-181717?logo=github)](https://github.com/ellethy-omar/QuickBite)

A **solo-built**, full-scale food delivery backend inspired by Uber Eats —
covering the entire platform from order lifecycle to real-time tracking and AI support.

**Highlights:**
- Designed a **multi-role system** (Customer · Driver · Restaurant · Admin)
  with role-specific permissions and flows across **80+ REST API endpoints**
- Built **real-time order tracking and live chat** using WebSockets —
  updates pushed instantly to all relevant parties
- Integrated an **AI chatbot (Grok)** to handle customer queries,
  reducing the need for manual support flows
- Architected entirely solo — from data modeling to API design

**Tech Stack:** `Node.js` · `Express.js` · `MongoDB` · `WebSockets` · `Grok AI`

---


## 📫 Connect with Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-omar--el--lethy-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omar-el-lethy/)
[![Email](https://img.shields.io/badge/Email-ellethyomar2004%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:ellethyomar2004@gmail.com)
[![WAW Designer](https://img.shields.io/badge/Live-wawebdesigner.com-722F37)](https://wawebdesigner.com)

---
*"Code is like humor. When you have to explain it, it’s bad."*  
