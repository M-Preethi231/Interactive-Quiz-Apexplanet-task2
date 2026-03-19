# Web Dev Project — 9-Day Challenge
HTML · CSS · JavaScript

## 📁 Project Structure

```
web-project/
│
├── index.html          ← Home page (CSS Grid layout + Flexbox nav)
├── contact.html        ← Task 01 & 02: Contact Form + JS Validation
├── todo.html           ← Task 03 & 04: Responsive Layout + Dynamic To-Do List
├── quiz.html           ← Task 05 & 06: Media Queries + Interactive Quiz & Carousel
│
├── css/
│   ├── style.css       ← Global styles, Flexbox nav, CSS Grid, media queries
│   ├── contact.css     ← Contact form & validation styles
│   ├── todo.css        ← To-do list styles
│   └── quiz.css        ← Quiz & carousel styles
│
└── js/
    ├── nav.js          ← Hamburger mobile menu
    ├── contact.js      ← Form validation (required fields, email regex, live feedback)
    ├── todo.js         ← DOM manipulation: add, complete, delete, filter tasks
    └── quiz.js         ← Quiz engine + image carousel
```

---

## 🚀 How to Run in VS Code

### Option A — Open directly in browser
1. Open the `web-project/` folder in VS Code
2. Right-click `index.html` → **Open with Live Server**
   *(Install the "Live Server" extension by Ritwick Dey if not installed)*

### Option B — Open file directly
Double-click any `.html` file in your file explorer to open it in your browser.

---

## ✅ Tasks Covered

| Task | Page | What it covers |
|------|------|----------------|
| 01 — Contact Form | `contact.html` | HTML form: text, email, select, textarea, checkbox inputs; CSS styling |
| 02 — JS Validation | `contact.html` | Required fields, email regex, real-time feedback, sidebar rule tracker |
| 03 — Responsive Layout | All pages | Flexbox navbar, CSS Grid (3→2→1 col), media queries at 960px & 600px |
| 04 — Dynamic To-Do List | `todo.html` | DOM: createElement, appendChild, remove, event listeners, filter, stats |
| 05 — Media Queries | All pages | Mobile-first adjustments for font sizes, layout, and navigation |
| 06 — Interactive Quiz + Carousel | `quiz.html` | 6-question quiz with timer, scoring, feedback + auto-advancing carousel |

---

## 🎯 Key Concepts Demonstrated

### HTML
- Semantic tags: `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`
- Input types: `text`, `email`, `tel`, `select`, `textarea`, `checkbox`
- Form attributes: `novalidate`, `required`, `maxlength`, `autocomplete`

### CSS
- **Flexbox** — Navbar layout (`display: flex`, `justify-content`, `align-items`, `gap`)
- **CSS Grid** — Content layout (`grid-template-columns`, responsive with media queries)
- **Media Queries** — `@media (max-width: 960px)` and `@media (max-width: 600px)`
- CSS Variables (`--accent`, `--bg`, `--text`, etc.)
- Transitions, animations (`@keyframes fadeIn`, `slideIn`)
- `:focus`, `:hover`, `:disabled` pseudo-classes

### JavaScript
- DOM selection: `getElementById`, `querySelector`, `querySelectorAll`
- DOM manipulation: `createElement`, `appendChild`, `classList`, `textContent`
- Event handling: `addEventListener('click')`, `('input')`, `('submit')`, `('keydown')`
- Form validation: regex (`/^[^\s@]+@[^\s@]+\.[^\s@]+$/`), live feedback
- Timer: `setInterval`, `clearInterval`
- Array methods: `push`, `filter`, `find`, `forEach`, `map`
- State management with plain JavaScript objects

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
|------------|--------|
| > 960px   | 3-column grid, full nav |
| 601–960px | 2-column grid, full nav |
| ≤ 600px   | 1-column grid, hamburger menu |
