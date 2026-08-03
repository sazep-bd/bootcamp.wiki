# 2.5 Project: Portfolio Page

## Overview

In this project, you'll build a responsive personal portfolio page using everything from Section 2. This is a real project you can use as your online presence.

**What you'll build:**
- Header with navigation
- Hero section with your introduction
- Skills/technologies section
- Projects section (placeholders for now)
- Contact section with a form
- Footer

---

## Setup

```bash
cd ~/projects/bootcamp/section-02-html-css
mkdir portfolio
cd portfolio
touch index.html styles.css
code .
```

---

## Step 1: HTML Structure

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Portfolio</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Navigation -->
    <header class="header">
        <div class="container">
            <a href="#" class="logo">YN</a>
            <nav class="nav">
                <a href="#about">About</a>
                <a href="#skills">Skills</a>
                <a href="#projects">Projects</a>
                <a href="#contact">Contact</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="about">
        <div class="container">
            <p class="hero-greeting">Hi, I'm</p>
            <h1 class="hero-name">Your Name</h1>
            <p class="hero-title">Aspiring Full Stack Developer</p>
            <p class="hero-description">
                I'm learning to build web applications from scratch.
                Currently working through a full stack bootcamp covering
                HTML, CSS, JavaScript, React, Node.js, and AWS.
            </p>
            <div class="hero-links">
                <a href="#contact" class="btn btn-primary">Get in Touch</a>
                <a href="#projects" class="btn btn-secondary">View Projects</a>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="skills" id="skills">
        <div class="container">
            <h2 class="section-title">Skills & Technologies</h2>
            <div class="skills-grid">
                <div class="skill-card">
                    <h3>Frontend</h3>
                    <ul>
                        <li>HTML5</li>
                        <li>CSS3</li>
                        <li>JavaScript</li>
                        <li>React</li>
                    </ul>
                </div>
                <div class="skill-card">
                    <h3>Backend</h3>
                    <ul>
                        <li>Node.js</li>
                        <li>Express.js</li>
                        <li>PostgreSQL</li>
                        <li>REST APIs</li>
                    </ul>
                </div>
                <div class="skill-card">
                    <h3>Tools</h3>
                    <ul>
                        <li>Git & GitHub</li>
                        <li>VS Code</li>
                        <li>Docker</li>
                        <li>AWS</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="projects" id="projects">
        <div class="container">
            <h2 class="section-title">Projects</h2>
            <div class="projects-grid">
                <article class="project-card">
                    <div class="project-image"></div>
                    <div class="project-info">
                        <h3>Portfolio Website</h3>
                        <p>A responsive portfolio built with HTML and CSS. You're looking at it!</p>
                        <div class="project-tags">
                            <span class="tag">HTML</span>
                            <span class="tag">CSS</span>
                            <span class="tag">Responsive</span>
                        </div>
                        <div class="project-links">
                            <a href="#">Live Demo</a>
                            <a href="#">GitHub</a>
                        </div>
                    </div>
                </article>
                <article class="project-card">
                    <div class="project-image"></div>
                    <div class="project-info">
                        <h3>Coming Soon</h3>
                        <p>More projects will appear here as I progress through the bootcamp.</p>
                        <div class="project-tags">
                            <span class="tag">In Progress</span>
                        </div>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title">Get In Touch</h2>
            <p class="contact-description">
                I'm always open to learning opportunities and collaborations.
                Feel free to reach out!
            </p>
            <form class="contact-form" action="#" method="POST">
                <div class="form-group">
                    <label for="name">Name</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" name="message" rows="5" required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2025 Your Name. Built during the Full Stack Bootcamp.</p>
        </div>
    </footer>
</body>
</html>
```

---

## Step 2: CSS Styling

Create `styles.css`:

```css
/* ===== Reset & Base ===== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
                 Oxygen, Ubuntu, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    background-color: #fff;
}

img {
    max-width: 100%;
    display: block;
}

a {
    text-decoration: none;
    color: inherit;
}

ul {
    list-style: none;
}

/* ===== Utilities ===== */
.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 24px;
}

.section-title {
    font-size: 2rem;
    text-align: center;
    margin-bottom: 48px;
    color: #1a1a1a;
}

.btn {
    display: inline-block;
    padding: 12px 28px;
    border-radius: 6px;
    font-weight: 600;
    font-size: 1rem;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
    border: none;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.btn-primary {
    background-color: #2563eb;
    color: white;
}

.btn-secondary {
    background-color: transparent;
    color: #2563eb;
    border: 2px solid #2563eb;
}

/* ===== Header ===== */
.header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background-color: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    z-index: 100;
    border-bottom: 1px solid #eee;
}

.header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 64px;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: #2563eb;
}

.nav {
    display: flex;
    gap: 32px;
}

.nav a {
    font-weight: 500;
    color: #555;
    transition: color 0.2s;
}

.nav a:hover {
    color: #2563eb;
}

/* ===== Hero ===== */
.hero {
    padding: 160px 0 80px;
    min-height: 100vh;
    display: flex;
    align-items: center;
}

.hero-greeting {
    font-size: 1.25rem;
    color: #2563eb;
    font-weight: 500;
    margin-bottom: 8px;
}

.hero-name {
    font-size: 3.5rem;
    font-weight: 800;
    color: #1a1a1a;
    margin-bottom: 8px;
}

.hero-title {
    font-size: 1.5rem;
    color: #555;
    margin-bottom: 24px;
}

.hero-description {
    font-size: 1.1rem;
    color: #666;
    max-width: 600px;
    margin-bottom: 32px;
}

.hero-links {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
}

/* ===== Skills ===== */
.skills {
    padding: 80px 0;
    background-color: #f8f9fa;
}

.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 24px;
}

.skill-card {
    background: white;
    padding: 32px;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

.skill-card h3 {
    font-size: 1.25rem;
    margin-bottom: 16px;
    color: #2563eb;
}

.skill-card li {
    padding: 6px 0;
    color: #555;
    border-bottom: 1px solid #f0f0f0;
}

.skill-card li:last-child {
    border-bottom: none;
}

/* ===== Projects ===== */
.projects {
    padding: 80px 0;
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 32px;
}

.project-card {
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 16px rgba(0,0,0,0.08);
    transition: transform 0.2s;
}

.project-card:hover {
    transform: translateY(-4px);
}

.project-image {
    height: 200px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.project-info {
    padding: 24px;
}

.project-info h3 {
    font-size: 1.25rem;
    margin-bottom: 8px;
}

.project-info p {
    color: #666;
    margin-bottom: 16px;
}

.project-tags {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 16px;
}

.tag {
    background-color: #e8f0fe;
    color: #2563eb;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 500;
}

.project-links {
    display: flex;
    gap: 16px;
}

.project-links a {
    color: #2563eb;
    font-weight: 500;
}

.project-links a:hover {
    text-decoration: underline;
}

/* ===== Contact ===== */
.contact {
    padding: 80px 0;
    background-color: #f8f9fa;
}

.contact-description {
    text-align: center;
    color: #666;
    max-width: 500px;
    margin: -24px auto 40px;
}

.contact-form {
    max-width: 500px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: 20px;
}

.form-group label {
    display: block;
    margin-bottom: 6px;
    font-weight: 500;
    color: #333;
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: 12px 16px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 1rem;
    font-family: inherit;
    transition: border-color 0.2s;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: #2563eb;
    box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

/* ===== Footer ===== */
.footer {
    padding: 32px 0;
    text-align: center;
    color: #888;
    border-top: 1px solid #eee;
}

/* ===== Responsive ===== */
@media (max-width: 768px) {
    .nav {
        gap: 16px;
    }

    .hero-name {
        font-size: 2.5rem;
    }

    .hero-title {
        font-size: 1.25rem;
    }

    .hero {
        padding: 120px 0 60px;
    }
}

@media (max-width: 480px) {
    .header .container {
        flex-direction: column;
        height: auto;
        padding: 12px 24px;
        gap: 8px;
    }

    .nav {
        gap: 12px;
        font-size: 0.9rem;
    }

    .hero-name {
        font-size: 2rem;
    }

    .hero-links {
        flex-direction: column;
    }

    .btn {
        text-align: center;
    }
}
```

---

## Step 3: Personalize It

Replace the placeholder content:

1. Change "Your Name" to your actual name
2. Update the "YN" logo to your initials
3. Rewrite the hero description
4. Update skills to reflect what you actually know (or are learning)
5. Add a real project description for the portfolio itself

---

## Step 4: Test Responsiveness

1. Open the page in your browser (use Live Server)
2. Open DevTools (`F12`)
3. Click the device toggle icon (responsive mode)
4. Test at different widths: 375px (phone), 768px (tablet), 1024px (desktop)
5. Make sure nothing overflows or looks broken

---

## Step 5: Deploy to GitHub Pages (Bonus)

Push this to GitHub and host it for free:

1. Create a new repo on GitHub called `portfolio`
2. Push your code:
   ```bash
   cd ~/projects/bootcamp/section-02-html-css/portfolio
   git init
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin git@github.com:YOUR-USERNAME/portfolio.git
   git push -u origin main
   ```
3. On GitHub: Settings → Pages → Source → "main" branch → Save
4. Your site will be live at: `https://YOUR-USERNAME.github.io/portfolio/`

---

## What You've Learned

In Section 2 you've covered:

- ✅ How browsers and servers communicate
- ✅ HTML structure, tags, semantic elements, and forms
- ✅ CSS selectors, box model, and common properties
- ✅ Flexbox and Grid for layout
- ✅ Media queries for responsive design
- ✅ Built and (optionally) deployed a real portfolio

---

## What's Next?

In Section 3, you'll learn **JavaScript** — the programming language that brings websites to life with interactivity, logic, and dynamic behavior.

---

**Next:** [3.1 Variables and Data Types →](03-01-Variables-and-Data-Types)
