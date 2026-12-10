# Basic Portfolio Template for Students

**Live:** [basic-portfolio-for-my-students.vercel.app](https://basic-portfolio-for-my-students.vercel.app)

**A responsive personal portfolio built with plain HTML, CSS and JavaScript, created as a teaching example for students in my Front-End Development course.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Overview

This project shows students how a complete, single-developer portfolio fits together without any framework or build step. It uses my own details as sample content; students fork it and replace the text, images and project links with their own to publish a portfolio in a day.

It covers the fundamentals a beginner needs: semantic page sections, responsive layout with media queries, a mobile navigation menu, CSS cards, a contact form and a few lightweight libraries loaded from a CDN.

## Features

- **Animated hero** with a typewriter headline (Typed.js)
- **About, Education, Projects and Contact** sections on a single page
- **Education table** listing qualifications, grades and percentages
- **Project cards** with screenshots and live-demo links, plus a separate `projects/projects.html` page for small JavaScript projects (unit converters, word counter)
- **Scroll animations** on cards with AOS (Animate On Scroll)
- **Responsive design** with breakpoints at 768 px and 600 px and a toggleable mobile menu
- **Contact form** (name, mobile, message) that leads to a simple `success.html` confirmation page
- Font Awesome 6 icons

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | Custom CSS3 (Flexbox, media queries) |
| Behaviour | Vanilla JavaScript |
| Libraries (CDN) | Typed.js 2.1, AOS, Font Awesome 6.6 |

## Project Structure

```
BasicPortfolioForMyStudents/
├── index.html              # Main portfolio page
├── success.html            # Shown after the contact form is submitted
├── css/style.css           # Layout, cards, responsive breakpoints
├── script/script.js        # Mobile navigation toggle
├── projects/
│   ├── projects.html       # Mini JavaScript projects page
│   └── project.css
└── assets/images/          # Profile photo, logo and project screenshots
```

## Getting Started

No installation or build tools are required; you only need a browser and a code editor.

```bash
git clone https://github.com/sulthanularief148/BasicPortfolioForMyStudents.git
cd BasicPortfolioForMyStudents
```

Open `index.html` in your browser, or use the **Live Server** extension in VS Code for automatic reloads.

## Make It Your Own (for students)

1. Replace `assets/images/arief.png` and `logo.png` with your own photo and logo.
2. Update the typewriter lines in the `Typed` script at the bottom of `index.html`.
3. Edit the About, Education and Projects sections with your details and links.
4. Change colours and spacing in `css/style.css`.
5. Publish it for free with GitHub Pages, Netlify or Vercel by deploying the repository root.

The contact form is front-end only. To receive messages, connect it to a form service (for example Formspree or Netlify Forms) or your own backend.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
