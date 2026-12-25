# Deveron Devs — Creative Platform

> **Potential Over Background.**
> Judge ideas by their depth, not the degree. Unlock hidden potential through real-world creative challenges.

A dark, modern landing page concept for **Deveron Devs** — a challenge-based platform where learners prove themselves through real work instead of credentials.

| Landing page | Login ("Enter the Core.") |
| --- | --- |
| ![Landing page](docs/screenshots/landing.webp) | ![Login page](docs/screenshots/login.webp) |

## ✨ Features

- **Animated hero** — "Potential Over Background." headline, gradient accent text and twin CTAs
- **Particle canvas background** — a subtle starfield / particle network drawn on `<canvas>` with a mouse-follow spotlight
- **Mission section** — "The Deveron Mission" with reveal-on-scroll animation
- **Rewards section** — what you can earn: Premium Courses, Tech Stipends, Mentorship, Cash Grants
- **Live comparisons & Hall of Fame** — social-proof sections highlighting top challengers
- **Login screen (`logi.html`)** — split layout with an orbital "Unlocking Potential" graphic, styled email/password fields and an "Initialize Session" button

## 🛠️ Built with

- **HTML5**
- **Tailwind CSS** (CDN, with a custom theme: indigo `#6366F1`, violet `#A855F7`, cyan `#22D3EE`, navy `#0B0F1A`, charcoal `#151b2b`)
- **Vanilla JavaScript** — particle canvas, mouse spotlight, scroll reveal (`IntersectionObserver`)
- **Google Fonts** — Manrope

## 📁 Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Main landing page |
| `logi.html` | Login / sign-up screen |
| `html.html` | Exact duplicate of the landing page (kept because the login page's "Home" link points here) |

## 🚀 Run it locally

```bash
# Option 1: just open it
xdg-open index.html

# Option 2: serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

> Tailwind and Google Fonts are loaded from CDNs, so an internet connection is needed for the full styling.

## 📝 Notes

- The landing page is a front-end concept; the login form and buttons are static (no backend yet).
- Minor known quirk: the "login or sign up" button uses `herf` instead of `href` in the HTML, so it doesn't navigate as expected — worth fixing in a later pass.

## 👤 Author

**Aryan** ([@KanpachiZaraki](https://github.com/KanpachiZaraki))
