# Dadi Kavya Sri | Personal Portfolio

A modern, responsive personal portfolio website built to showcase my skills, projects, experience, and certifications. Designed with a clean UI, smooth interactions, and a fully data-driven structure so content can be updated easily.

**Live Demo:** https://my-portfolio-omega-rust-96.vercel.app

---

## Features

- **Responsive design** that works across mobile, tablet, and desktop
- **Hero section** with a quick introduction and a downloadable resume
- **About, Skills, Experience, Projects, and Certifications** sections
- **Contact section** for easy communication
- **Scroll progress indicator** and **cursor glow effect** for a polished feel
- **Smooth navigation** with a sticky navbar
- **Centralized content file** (`src/data/content.js`) to update all portfolio data in one place
- **Fast build and hot reload** powered by Vite

---

## Tech Stack

| Category | Technologies |
| --- | --- |
| Frontend | React, JavaScript (JSX) |
| Styling | Tailwind CSS, PostCSS |
| Build Tool | Vite |
| Version Control | Git, GitHub |

---

## Project Structure

```
Portfolio/
├── public/
│   ├── images/
│   ├── avatar-placeholder.svg
│   ├── favicon.svg
│   └── resume.pdf
├── src/
│   ├── components/
│   │   ├── common/
│   │   ├── About.jsx
│   │   ├── Certifications.jsx
│   │   ├── Contact.jsx
│   │   ├── CursorGlow.jsx
│   │   ├── Experience.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   ├── Projects.jsx
│   │   ├── ScrollProgress.jsx
│   │   └── Skills.jsx
│   ├── context/
│   ├── data/
│   │   └── content.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Dadikavyasri/PORTFOLIO.git
   ```

2. **Navigate to the project folder**

   ```bash
   cd PORTFOLIO
   ```

3. **Install dependencies**

   ```bash
   npm install
   ```

4. **Start the development server**

   ```bash
   npm run dev
   ```

5. Open the URL shown in the terminal (usually `http://localhost:5173`) in your browser.

### Build for Production

```bash
npm run build
```

The optimized output is generated in the `dist/` folder. To preview the production build locally:

```bash
npm run preview
```

---

## Customization

All portfolio content (personal details, skills, projects, experience, certifications, and social links) is managed in:

```
src/data/content.js
```

Update this file to change the content without touching the components. To update the resume, replace `public/resume.pdf` with your latest version.

---

## Deployment

This project can be deployed easily on platforms such as **Vercel**, **Netlify**, or **GitHub Pages**.

**Vercel / Netlify settings:**

- Build command: `npm run build`
- Output directory: `dist`

---

## Contact

**Dadi Kavya Sri**

- GitHub: https://github.com/Dadikavyasri
- LinkedIn: https://www.linkedin.com/in/kavya-sri-dadi-257849325/
- Email: dadikavyasri7@gmail.com

---

If you like this project, consider giving it a star on GitHub.
