# Portfolio Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page portfolio website for Gurman Singh Duklu to support a NatWest apprenticeship application.

**Architecture:** Single HTML file with linked CSS and JS — no build step, deployable to GitHub Pages. Six scrollable sections (Hero, About, Skills, Experience, Projects, Education) with sticky navigation and smooth scroll.

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox, grid), vanilla JS (scroll spy, mobile menu), Google Fonts (Inter)

---

## File Structure

- Create: `index.html` — full page markup
- Create: `styles.css` — all styles (variables, reset, layout, components, responsive)
- Create: `script.js` — sticky nav highlight, mobile hamburger menu, smooth scroll

---

### Task 1: Project scaffold

**Files:**
- Create: `index.html`
- Create: `styles.css`
- Create: `script.js`

- [ ] **Step 1: Create index.html with base structure**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gurman Singh Duklu — Junior Software Developer</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <!-- content goes here -->
  <script src="script.js"></script>
</body>
</html>
```

- [ ] **Step 2: Create empty styles.css**

```css
/* styles.css */
```

- [ ] **Step 3: Create empty script.js**

```js
// script.js
```

- [ ] **Step 4: Open index.html in browser to verify blank page loads without errors**

---

### Task 2: CSS design tokens and reset

**Files:**
- Modify: `styles.css`

- [ ] **Step 1: Add CSS variables and reset to styles.css**

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --blue: #1a56db;
  --blue-dark: #1342b5;
  --blue-light: #eff4ff;
  --grey-50: #f9fafb;
  --grey-100: #f3f4f6;
  --grey-200: #e5e7eb;
  --grey-400: #9ca3af;
  --grey-600: #4b5563;
  --grey-900: #111827;
  --white: #ffffff;
  --radius: 10px;
  --shadow: 0 1px 3px rgba(0,0,0,.08), 0 4px 16px rgba(0,0,0,.06);
  --shadow-hover: 0 4px 8px rgba(0,0,0,.10), 0 8px 24px rgba(0,0,0,.10);
  --transition: 0.2s ease;
  --max-width: 1000px;
  --font: 'Inter', system-ui, sans-serif;
}

html { scroll-behavior: smooth; }

body {
  font-family: var(--font);
  background: var(--white);
  color: var(--grey-900);
  line-height: 1.6;
  font-size: 16px;
}

a { color: var(--blue); text-decoration: none; }
a:hover { text-decoration: underline; }

img { max-width: 100%; display: block; }

ul { list-style: none; }

.container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 24px;
}

section { padding: 80px 0; }

.section-title {
  font-size: 1.75rem;
  font-weight: 700;
  margin-bottom: 40px;
  color: var(--grey-900);
  position: relative;
  display: inline-block;
}

.section-title::after {
  content: '';
  display: block;
  width: 48px;
  height: 4px;
  background: var(--blue);
  border-radius: 2px;
  margin-top: 8px;
}
```

---

### Task 3: Sticky navigation

**Files:**
- Modify: `index.html`
- Modify: `styles.css`
- Modify: `script.js`

- [ ] **Step 1: Add nav HTML inside body (before sections)**

```html
<header id="header">
  <nav class="container nav">
    <a href="#hero" class="nav-logo">GSD</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#experience">Experience</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#education">Education</a></li>
    </ul>
  </nav>
</header>
```

- [ ] **Step 2: Add nav styles to styles.css**

```css
#header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255,255,255,0.95);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--grey-200);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}

.nav-logo {
  font-weight: 700;
  font-size: 1.25rem;
  color: var(--blue);
  letter-spacing: -0.5px;
  text-decoration: none;
}

.nav-links {
  display: flex;
  gap: 32px;
}

.nav-links a {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--grey-600);
  text-decoration: none;
  transition: color var(--transition);
}

.nav-links a:hover,
.nav-links a.active {
  color: var(--blue);
}

.nav-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.nav-toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--grey-900);
  border-radius: 2px;
  transition: var(--transition);
}

@media (max-width: 640px) {
  .nav-toggle { display: flex; }

  .nav-links {
    display: none;
    position: absolute;
    top: 64px;
    left: 0;
    right: 0;
    background: var(--white);
    flex-direction: column;
    gap: 0;
    border-bottom: 1px solid var(--grey-200);
  }

  .nav-links.open { display: flex; }

  .nav-links a {
    display: block;
    padding: 16px 24px;
    border-bottom: 1px solid var(--grey-100);
  }
}
```

- [ ] **Step 3: Add scroll spy + mobile menu JS to script.js**

```js
// Mobile menu toggle
const toggle = document.querySelector('.nav-toggle');
const navLinks = document.querySelector('.nav-links');

toggle.addEventListener('click', () => {
  const open = navLinks.classList.toggle('open');
  toggle.setAttribute('aria-expanded', open);
});

// Close menu when a link is clicked
navLinks.querySelectorAll('a').forEach(link => {
  link.addEventListener('click', () => {
    navLinks.classList.remove('open');
    toggle.setAttribute('aria-expanded', false);
  });
});

// Scroll spy
const sections = document.querySelectorAll('section[id]');
const navAnchors = document.querySelectorAll('.nav-links a');

function onScroll() {
  const scrollY = window.scrollY + 80;
  sections.forEach(section => {
    if (scrollY >= section.offsetTop && scrollY < section.offsetTop + section.offsetHeight) {
      navAnchors.forEach(a => {
        a.classList.toggle('active', a.getAttribute('href') === '#' + section.id);
      });
    }
  });
}

window.addEventListener('scroll', onScroll, { passive: true });
```

---

### Task 4: Hero section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add hero HTML after `<header>`**

```html
<section id="hero">
  <div class="container hero">
    <div class="hero-content">
      <p class="hero-eyebrow">Junior Software Developer</p>
      <h1 class="hero-name">Gurman Singh Duklu</h1>
      <p class="hero-tagline">Python · DevOps · MLOps · AI</p>
      <p class="hero-bio">
        17-year-old developer passionate about AI agents, MLOps, and automation.
        Started coding at 12 — always pushing toward uncomfortable challenges.
      </p>
      <div class="hero-actions">
        <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener" class="btn btn-primary">GitHub</a>
        <a href="https://linkedin.com/in/gurman-singh-duklu" target="_blank" rel="noopener" class="btn btn-outline">LinkedIn</a>
      </div>
    </div>
    <div class="hero-badge">
      <span>Open to<br/>Apprenticeships</span>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add hero styles**

```css
#hero {
  background: linear-gradient(135deg, var(--blue-light) 0%, var(--white) 60%);
  padding: 100px 0 80px;
}

.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
}

.hero-eyebrow {
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  color: var(--blue);
  margin-bottom: 12px;
}

.hero-name {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  line-height: 1.1;
  color: var(--grey-900);
  margin-bottom: 8px;
}

.hero-tagline {
  font-size: 1.1rem;
  color: var(--grey-600);
  margin-bottom: 20px;
}

.hero-bio {
  font-size: 1rem;
  color: var(--grey-600);
  max-width: 480px;
  margin-bottom: 32px;
  line-height: 1.7;
}

.hero-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  border-radius: var(--radius);
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all var(--transition);
  text-decoration: none;
}

.btn-primary {
  background: var(--blue);
  color: var(--white);
  border: 2px solid var(--blue);
}

.btn-primary:hover {
  background: var(--blue-dark);
  border-color: var(--blue-dark);
  text-decoration: none;
}

.btn-outline {
  background: transparent;
  color: var(--blue);
  border: 2px solid var(--blue);
}

.btn-outline:hover {
  background: var(--blue-light);
  text-decoration: none;
}

.hero-badge {
  flex-shrink: 0;
  width: 140px;
  height: 140px;
  border-radius: 50%;
  background: var(--blue);
  color: var(--white);
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-weight: 700;
  font-size: 0.9rem;
  line-height: 1.4;
  box-shadow: 0 8px 32px rgba(26,86,219,0.3);
}

@media (max-width: 640px) {
  .hero { flex-direction: column; text-align: center; }
  .hero-bio { max-width: 100%; }
  .hero-actions { justify-content: center; }
  .hero-badge { width: 100px; height: 100px; font-size: 0.8rem; }
}
```

---

### Task 5: About section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add about HTML after hero section**

```html
<section id="about">
  <div class="container">
    <h2 class="section-title">About Me</h2>
    <div class="about-grid">
      <div class="about-text">
        <p>
          I'm a 17-year-old developer with a keen interest in DevOps, MLOps, and AI. I started
          coding at the age of 12, and since then I've built a strong foundation across multiple
          languages and technologies. I thrive on pushing myself to the edge of discomfort — it's
          where the deepest learning happens.
        </p>
        <p>
          I'm actively exploring AI agents and automation, and I'm particularly excited about how
          agentic AI will shape software engineering in the years ahead. My goal is to build a
          career in MLOps, AI, or NLP — staying at the forefront of innovation as technology evolves.
        </p>
      </div>
      <div class="about-stats">
        <div class="stat-card">
          <span class="stat-num">5+</span>
          <span class="stat-label">Years coding</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">10</span>
          <span class="stat-label">Week industry placement</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">25+</span>
          <span class="stat-label">Python challenges</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">4</span>
          <span class="stat-label">Certifications</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add about styles**

```css
#about { background: var(--grey-50); }

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: start;
}

.about-text p {
  color: var(--grey-600);
  margin-bottom: 16px;
  line-height: 1.8;
}

.about-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.stat-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 24px;
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-num {
  font-size: 2rem;
  font-weight: 700;
  color: var(--blue);
  line-height: 1;
}

.stat-label {
  font-size: 0.8rem;
  color: var(--grey-400);
  font-weight: 500;
}

@media (max-width: 768px) {
  .about-grid { grid-template-columns: 1fr; }
}
```

---

### Task 6: Skills section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add skills HTML**

```html
<section id="skills">
  <div class="container">
    <h2 class="section-title">Skills</h2>
    <div class="skills-grid">

      <div class="skill-group">
        <h3 class="skill-group-title">Languages</h3>
        <div class="pill-list">
          <span class="pill pill-strong">Python</span>
          <span class="pill pill-strong">SQL</span>
          <span class="pill pill-strong">HTML</span>
          <span class="pill">C++</span>
          <span class="pill">CSS</span>
          <span class="pill">JavaScript</span>
        </div>
      </div>

      <div class="skill-group">
        <h3 class="skill-group-title">Frameworks & Platforms</h3>
        <div class="pill-list">
          <span class="pill pill-strong">PostgreSQL</span>
          <span class="pill">FastAPI</span>
          <span class="pill">Django</span>
          <span class="pill">React</span>
          <span class="pill">TypeScript</span>
          <span class="pill">Azure DevOps</span>
        </div>
      </div>

      <div class="skill-group">
        <h3 class="skill-group-title">Tools & DevOps</h3>
        <div class="pill-list">
          <span class="pill pill-strong">GitHub</span>
          <span class="pill pill-strong">VS Code</span>
          <span class="pill">Docker</span>
          <span class="pill">Kubernetes</span>
          <span class="pill">Linux</span>
          <span class="pill">Tableau</span>
          <span class="pill">Jira</span>
        </div>
      </div>

      <div class="skill-group">
        <h3 class="skill-group-title">AI / ML</h3>
        <div class="pill-list">
          <span class="pill">Langchain</span>
          <span class="pill">HuggingFace</span>
          <span class="pill">PyTorch</span>
          <span class="pill">Pandas</span>
          <span class="pill">NumPy</span>
          <span class="pill">Ollama</span>
          <span class="pill">NLP</span>
          <span class="pill">AgenticAI</span>
          <span class="pill">Weights & Biases</span>
        </div>
      </div>

      <div class="skill-group">
        <h3 class="skill-group-title">Engineering Practices</h3>
        <div class="pill-list">
          <span class="pill">CI/CD Pipelines</span>
          <span class="pill">Git Workflows</span>
          <span class="pill">Code Review</span>
          <span class="pill">pytest / unittest</span>
          <span class="pill">Agile / Scrum</span>
          <span class="pill">Virtual Environments</span>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 2: Add skills styles**

```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.skill-group {
  background: var(--white);
  border-radius: var(--radius);
  padding: 24px;
  box-shadow: var(--shadow);
  transition: box-shadow var(--transition);
}

.skill-group:hover { box-shadow: var(--shadow-hover); }

.skill-group-title {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--grey-400);
  margin-bottom: 16px;
}

.pill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.pill {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 500;
  background: var(--grey-100);
  color: var(--grey-600);
}

.pill-strong {
  background: var(--blue-light);
  color: var(--blue);
}
```

---

### Task 7: Experience section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add experience HTML**

```html
<section id="experience">
  <div class="container">
    <h2 class="section-title">Experience</h2>
    <div class="exp-card">
      <div class="exp-header">
        <div>
          <h3 class="exp-role">Junior Software Developer</h3>
          <p class="exp-company">Lloyds Banking Group</p>
        </div>
        <span class="exp-duration">10-Week Placement</span>
      </div>
      <ul class="exp-bullets">
        <li>Developed 2 live web pages for BM Mortgages using TypeScript and React with Lloyds' in-house Cancara styling framework to ensure brand consistency.</li>
        <li>Managed development workflow using Jira for ticket tracking and Azure DevOps for version control (branching, committing, merging) within an Agile team.</li>
        <li>Utilised VS Code for development, Git for local testing, and Confluence for documentation and design guidelines.</li>
        <li>Collaborated with a global team using Microsoft Teams to enhance teamwork and communication.</li>
      </ul>
      <div class="exp-tags">
        <span class="pill">TypeScript</span>
        <span class="pill">React</span>
        <span class="pill">Azure DevOps</span>
        <span class="pill">Jira</span>
        <span class="pill">Agile</span>
        <span class="pill">Git</span>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add experience styles**

```css
#experience { background: var(--grey-50); }

.exp-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 32px;
  box-shadow: var(--shadow);
  border-left: 4px solid var(--blue);
}

.exp-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 20px;
}

.exp-role {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--grey-900);
}

.exp-company {
  font-size: 1rem;
  color: var(--blue);
  font-weight: 600;
  margin-top: 2px;
}

.exp-duration {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--grey-400);
  background: var(--grey-100);
  padding: 4px 12px;
  border-radius: 999px;
  white-space: nowrap;
}

.exp-bullets {
  list-style: disc;
  padding-left: 20px;
  margin-bottom: 20px;
}

.exp-bullets li {
  color: var(--grey-600);
  margin-bottom: 10px;
  line-height: 1.7;
}

.exp-tags { display: flex; flex-wrap: wrap; gap: 8px; }
```

---

### Task 8: Projects section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add projects HTML**

```html
<section id="projects">
  <div class="container">
    <h2 class="section-title">Projects</h2>
    <div class="projects-grid">

      <div class="project-card">
        <div class="project-header">
          <h3 class="project-title">FinBERT Financial Sentiment Analysis</h3>
          <span class="project-tag">LLM Fine-Tuning</span>
        </div>
        <p class="project-desc">
          Fine-tuned a BERT-based model for financial sentiment analysis using Hugging Face
          Transformers. Integrated Weights & Biases for experiment tracking and applied PyTorch
          for model training with accuracy, precision, recall, and F1 evaluation.
        </p>
        <div class="project-stack">
          <span class="pill">Python</span>
          <span class="pill">HuggingFace</span>
          <span class="pill">PyTorch</span>
          <span class="pill">Weights & Biases</span>
          <span class="pill">SQL</span>
        </div>
        <div class="project-links">
          <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener" class="btn btn-outline btn-sm">GitHub →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h3 class="project-title">CS50x Final Project: News Aggregator</h3>
          <span class="project-tag">Full Stack</span>
        </div>
        <p class="project-desc">
          Comprehensive news aggregator website built as the CS50x final project, demonstrating
          computer science fundamentals across multiple languages and paradigms.
        </p>
        <div class="project-stack">
          <span class="pill">Python</span>
          <span class="pill">C</span>
          <span class="pill">SQL</span>
          <span class="pill">JavaScript</span>
          <span class="pill">HTML/CSS</span>
        </div>
        <div class="project-links">
          <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener" class="btn btn-outline btn-sm">GitHub →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h3 class="project-title">Pomodoro Timer Website</h3>
          <span class="project-tag">Collaborative</span>
        </div>
        <p class="project-desc">
          Collaborative website featuring timers, stopwatches, countdowns, and world clocks
          to help manage time effectively.
        </p>
        <div class="project-stack">
          <span class="pill">HTML</span>
          <span class="pill">JavaScript</span>
          <span class="pill">CSS</span>
        </div>
        <div class="project-links">
          <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener" class="btn btn-outline btn-sm">GitHub →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-header">
          <h3 class="project-title">Python Problems Repository</h3>
          <span class="project-tag">Algorithms</span>
        </div>
        <p class="project-desc">
          A collection of 25+ Python coding challenges showcasing problem-solving skills,
          algorithms, and logical thinking.
        </p>
        <div class="project-stack">
          <span class="pill">Python</span>
        </div>
        <div class="project-links">
          <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener" class="btn btn-outline btn-sm">GitHub →</a>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 2: Add project styles**

```css
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
}

.project-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 28px;
  box-shadow: var(--shadow);
  transition: box-shadow var(--transition), transform var(--transition);
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.project-card:hover {
  box-shadow: var(--shadow-hover);
  transform: translateY(-2px);
}

.project-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}

.project-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--grey-900);
  line-height: 1.3;
}

.project-tag {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--blue);
  background: var(--blue-light);
  padding: 3px 10px;
  border-radius: 999px;
  white-space: nowrap;
}

.project-desc {
  font-size: 0.9rem;
  color: var(--grey-600);
  line-height: 1.7;
  flex: 1;
}

.project-stack { display: flex; flex-wrap: wrap; gap: 6px; }

.project-links { margin-top: auto; }

.btn-sm {
  padding: 8px 16px;
  font-size: 0.8rem;
}
```

---

### Task 9: Education & Certifications section

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add education HTML**

```html
<section id="education">
  <div class="container">
    <h2 class="section-title">Education & Certifications</h2>
    <div class="edu-grid">

      <div class="edu-card">
        <div class="edu-icon">🎓</div>
        <div class="edu-body">
          <h3 class="edu-title">Harvard University — CS50x</h3>
          <p class="edu-sub">Completed at age 15</p>
          <p class="edu-desc">Comprehensive coursework covering computer science fundamentals, data structures, algorithms, programming, and software engineering.</p>
        </div>
      </div>

      <div class="edu-card">
        <div class="edu-icon">📚</div>
        <div class="edu-body">
          <h3 class="edu-title">T-Level Digital Production Digital Design</h3>
          <p class="edu-sub">Current — College</p>
          <p class="edu-desc">Relevant coursework in Computer Science, Programming, Hardware, and Mathematics.</p>
        </div>
      </div>

      <div class="edu-card">
        <div class="edu-icon">🐍</div>
        <div class="edu-body">
          <h3 class="edu-title">Python PCEP</h3>
          <p class="edu-sub">Certified Entry-Level Python Programmer — Current</p>
          <p class="edu-desc">Fundamental Python programming including functions, modules, and exceptions.</p>
        </div>
      </div>

      <div class="edu-card">
        <div class="edu-icon">🤖</div>
        <div class="edu-body">
          <h3 class="edu-title">Claude Certified Architect</h3>
          <p class="edu-sub">Current</p>
          <p class="edu-desc">Certified in designing and building AI systems with Claude.</p>
        </div>
      </div>

      <div class="edu-card">
        <div class="edu-icon">⚡</div>
        <div class="edu-body">
          <h3 class="edu-title">Udemy — C++ Course</h3>
          <p class="edu-sub">Completed</p>
          <p class="edu-desc">Foundational knowledge in C++ programming.</p>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 2: Add education styles**

```css
#education { background: var(--grey-50); }

.edu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.edu-card {
  background: var(--white);
  border-radius: var(--radius);
  padding: 24px;
  box-shadow: var(--shadow);
  display: flex;
  gap: 16px;
  align-items: flex-start;
  transition: box-shadow var(--transition);
}

.edu-card:hover { box-shadow: var(--shadow-hover); }

.edu-icon {
  font-size: 1.75rem;
  flex-shrink: 0;
  line-height: 1;
}

.edu-title {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--grey-900);
  margin-bottom: 4px;
}

.edu-sub {
  font-size: 0.8rem;
  color: var(--blue);
  font-weight: 600;
  margin-bottom: 8px;
}

.edu-desc {
  font-size: 0.85rem;
  color: var(--grey-600);
  line-height: 1.6;
}
```

---

### Task 10: Footer

**Files:**
- Modify: `index.html`
- Modify: `styles.css`

- [ ] **Step 1: Add footer HTML before closing `</body>`**

```html
<footer>
  <div class="container footer-inner">
    <p class="footer-name">Gurman Singh Duklu</p>
    <div class="footer-links">
      <a href="https://github.com/GurmanSinghDuklu" target="_blank" rel="noopener">GitHub</a>
      <a href="https://linkedin.com/in/gurman-singh-duklu" target="_blank" rel="noopener">LinkedIn</a>
    </div>
    <p class="footer-copy">© 2026 Gurman Singh Duklu</p>
  </div>
</footer>
```

- [ ] **Step 2: Add footer styles**

```css
footer {
  background: var(--grey-900);
  color: var(--grey-400);
  padding: 40px 0;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  text-align: center;
}

.footer-name {
  font-weight: 700;
  color: var(--white);
  font-size: 1rem;
}

.footer-links {
  display: flex;
  gap: 24px;
}

.footer-links a {
  color: var(--grey-400);
  font-size: 0.9rem;
  text-decoration: none;
  transition: color var(--transition);
}

.footer-links a:hover { color: var(--white); }

.footer-copy {
  font-size: 0.8rem;
}
```

---

### Task 11: Final polish and verify

- [ ] Open `index.html` in a browser
- [ ] Check all 6 sections render correctly
- [ ] Verify sticky nav highlights correct section on scroll
- [ ] Test mobile view at 375px width (hamburger menu opens/closes)
- [ ] Verify all external links (GitHub, LinkedIn) point to correct URLs
- [ ] Verify smooth scroll works for all nav links
