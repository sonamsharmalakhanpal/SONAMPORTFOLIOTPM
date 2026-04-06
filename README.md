# Sonam — Portfolio Website

A professional, single-page portfolio for a **Product Owner / Technical Program Manager**, built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies, no build step.

## 🚀 Live Demo

> [https://yourgithubusername.github.io/SonamPortfolioTPM](https://yourgithubusername.github.io/SonamPortfolioTPM)

---

## ✨ Features

- **Dark & Modern** design with animated particle canvas
- **Typing animation** for role titles
- **Scroll-reveal** animations on every section
- **Fully responsive** — mobile, tablet, desktop
- **Zero dependencies** — plain HTML/CSS/JS only
- **SEO-ready** meta tags and Open Graph support
- **Fast** — no bundler, loads instantly on GitHub Pages

## 📁 Structure

```
SonamPortfolioTPM/
├── index.html    # All sections: Hero, About, Skills, Experience, Education, Projects, Contact
├── style.css     # Dark theme design system
├── script.js     # Typing effect, particles, scroll animations
└── README.md     # This file
```

## 🛠️ Sections

| Section | Description |
|---|---|
| **Hero** | Name, animated job titles, CTA buttons, particle background |
| **About Me** | Bio, key metrics, location, availability status |
| **Skills & Tech Stack** | Cards for PM, Agile, Tools, Technical, Analytics, Soft Skills |
| **Work Experience** | Vertical timeline with role, company, bullets, tags |
| **Education & Certs** | Degree + certifications grid |
| **Projects** | Featured project cards with links |
| **Contact** | Email link + social links (LinkedIn, GitHub, X) |

---

## 📋 How to Personalise

Search for `[` in any file — all placeholders are wrapped in square brackets.

Key things to update in `index.html`:
- `[Your City, Country]` → your location  
- `you@email.com` → your email  
- `yourhandle` → your LinkedIn / GitHub / X handles  
- Work experience entries (role, company, dates, bullets)  
- Education entries  
- Project cards  
- Fact numbers (years experience, projects shipped, teams led)  

---

## 🌐 Deploy to GitHub Pages

```bash
# 1. Create a new GitHub repo named: SonamPortfolioTPM
# 2. Push this folder to the repo
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOURUSERNAME/SonamPortfolioTPM.git
git push -u origin main

# 3. In GitHub repo → Settings → Pages → Source: Deploy from branch → main / root
# 4. Your site will be live at:
#    https://YOURUSERNAME.github.io/SonamPortfolioTPM
```

> **Tip:** Your GitHub username is also your personal GitHub Pages domain.  
> If you name the repo `YOURUSERNAME.github.io`, it will be available at `https://YOURUSERNAME.github.io` directly.

---

## 📸 Adding a Photo

Replace the avatar initials block in `index.html`:

```html
<!-- Replace this: -->
<div class="avatar-ring">
  <div class="avatar-initials">S</div>
</div>

<!-- With this: -->
<div class="avatar-ring">
  <img src="photo.jpg" alt="Sonam" style="width:100%;height:100%;border-radius:50%;object-fit:cover;" />
</div>
```

Then drop `photo.jpg` in the project root.

---

## 📄 License

MIT — free to use and adapt.
