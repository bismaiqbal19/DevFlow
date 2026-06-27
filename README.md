# DevFlow — Ship Projects, Not Chaos

> A modern SaaS project management tool for engineering teams. Built as a final frontend development project.

![DevFlow](https://img.shields.io/badge/React-18-blue?logo=react) ![Vite](https://img.shields.io/badge/Vite-5-purple?logo=vite) ![Tailwind](https://img.shields.io/badge/Tailwind-3-cyan?logo=tailwindcss) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-pink)

---

## 🌟 Live Demo

Deploy to Netlify or Vercel in minutes (see guide below).

---

## 📸 Pages

| Page | Route | Description |
|------|-------|-------------|
| Home | `/` | Hero, stats counter, features, testimonials, CTA |
| Features | `/features` | Tabbed deep-dive, integrations grid |
| Pricing | `/pricing` | Monthly/annual toggle, plan cards, FAQ accordion |
| Dashboard | `/dashboard` | Interactive Kanban, overview stats, activity feed |
| Contact | `/contact` | Form with full validation via react-hook-form |
| 404 | `*` | Friendly not-found page |

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/yourusername/devflow.git
cd devflow

# 2. Install
npm install

# 3. Run dev server
npm run dev

# 4. Build for production
npm run build
```

---

## 📁 Folder Structure

```
devflow/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.jsx       ← Sticky nav with mobile menu
│   │   │   ├── Footer.jsx       ← Multi-column footer
│   │   │   └── PageWrapper.jsx  ← Animated page transitions
│   │   └── ui/
│   │       └── index.jsx        ← Badge, StatCard, FeatureCard, Avatar, Spinner
│   ├── data/
│   │   └── appData.js           ← ALL content in one file (easy to update)
│   ├── hooks/
│   │   └── useCounter.js        ← Animated counter + useLocalStorage + useDebounce
│   ├── pages/
│   │   ├── HomePage.jsx         ← Hero, stats, features, testimonials, CTA
│   │   ├── FeaturesPage.jsx     ← Tabbed features, integrations
│   │   ├── PricingPage.jsx      ← Plans, FAQ accordion
│   │   ├── DashboardPage.jsx    ← Kanban board with add/move tasks
│   │   ├── ContactPage.jsx      ← Form with validation
│   │   └── NotFoundPage.jsx     ← 404
│   ├── App.jsx                  ← Router + AnimatePresence
│   ├── index.css                ← Tailwind + custom components
│   └── main.jsx                 ← Entry point
├── index.html                   ← SEO meta tags, Google Fonts
├── vite.config.js
├── tailwind.config.js
├── netlify.toml                 ← SPA redirects for Netlify
└── vercel.json                  ← SPA redirects for Vercel
```

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary | `#25a268` (brand-500) |
| Background | `#0a0f0d` (surface-900) |
| Card | `bg-white/5 + border white/10` (glassmorphism) |
| Display font | Plus Jakarta Sans |
| Body font | Inter |
| Mono font | JetBrains Mono |

---

## ✨ Features Implemented

- **Multi-page routing** with React Router v6 + animated transitions (Framer Motion)
- **Interactive Kanban** — move tasks between columns, add new tasks via modal
- **Animated counter** — IntersectionObserver triggers count-up on scroll
- **Form validation** — react-hook-form with per-field error messages
- **Pricing toggle** — monthly/annual billing with animated switch
- **FAQ accordion** — animated expand/collapse
- **Feature tabs** — animated panel switching
- **Mobile-first** responsive design (hamburger menu, responsive grid)
- **Glassmorphism** design throughout
- **SEO** — meta tags, OG tags, semantic HTML
- **Custom scrollbar**, focus styles, reduced-motion friendly

---

## 🌐 Deployment

### Netlify (recommended)

```bash
# Option 1: Netlify CLI
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=dist

# Option 2: Netlify Dashboard
# 1. Push to GitHub
# 2. Go to app.netlify.com → New site from Git
# 3. Build command: npm run build
# 4. Publish directory: dist
# netlify.toml handles SPA redirects automatically ✅
```

### Vercel

```bash
# Option 1: Vercel CLI
npm install -g vercel
vercel --prod

# Option 2: Vercel Dashboard
# 1. Push to GitHub
# 2. Go to vercel.com → New Project → Import repo
# 3. Framework: Vite (auto-detected)
# vercel.json handles SPA redirects automatically ✅
```

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 18 | UI library |
| Vite | 5 | Build tool |
| Tailwind CSS | 3 | Utility-first styling |
| Framer Motion | 11 | Animations |
| React Router DOM | 6 | Client-side routing |
| React Hook Form | 7 | Form validation |

---

## 📝 Customization

All content lives in `src/data/appData.js`. To update:
- Change pricing → edit `PRICING_PLANS`
- Change features → edit `FEATURES`
- Change testimonials → edit `TESTIMONIALS`
- Change kanban tasks → edit `KANBAN_INITIAL`

---

Built with ❤️ as a final frontend development project.
