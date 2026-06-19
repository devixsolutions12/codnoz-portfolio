# 🖥️ Codnoz Portfolio — Personal Developer & Hacker Portfolio

A premium, dark-themed developer portfolio built with **HTML, CSS, JavaScript, GSAP animations**, and **Tailwind CSS**. Designed for developers, ethical hackers, and cybersecurity professionals who want a portfolio that looks as sharp as their code.

> **By [@ethicalcodnoz](https://instagram.com/ethicalcodnoz)**

---

## 📸 Preview

![Hero Section](screenshots/hero.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎨 **Dark Hacker Aesthetic** | Custom dark theme with green accents, terminal-style elements, and monospace typography |
| 🚀 **GSAP Animations** | Smooth scroll-triggered reveals, counter animations, parallax effects |
| 🖱️ **Custom Cursor** | Ring-follow cursor with hover interactions |
| 📊 **GitHub Activity Grid** | Simulated contribution graph with dynamic rendering |
| 🤖 **Bot Showcase** | Dedicated section for Telegram bots with feature tags |
| 💻 **Tech Stack Grid** | 30+ tools organized into 6 categories with hover effects |
| 📱 **Fully Responsive** | Mobile-first design, works on all screen sizes |
| ⚡ **Lenis Smooth Scroll** | Buttery smooth scrolling experience |
| 🔗 **Social Integration** | Telegram, X, GitHub, Instagram with branded icons |
| 🎯 **SEO Optimized** | Meta tags, semantic HTML, proper heading hierarchy |

---

## 🗂️ Structure

```
codnoz-portfolio/
├── index.html         # Main page
├── styles.css         # Full stylesheet (46KB)
├── script.js          # GSAP animations, interactions, activity grid
├── codnoz-logo.jpg    # Brand logo / avatar
├── logo.svg           # SVG logo
├── logo-mark.svg      # SVG logo mark
├── screenshots/       # Preview images
│   └── hero.png
└── README.md          # This file
```

---

## 🚀 Usage

### Quick Start
```bash
# Clone the repo
git clone https://github.com/ethicalcodnoz/codnoz-portfolio.git

# Open in browser
open index.html
# or
start index.html   # Windows
```

### Deploy to GitHub Pages
1. Go to repo **Settings → Pages**
2. Set source to **Deploy from branch → main**
3. Your site will be live at `https://ethicalcodnoz.github.io/codnoz-portfolio/`

### Deploy to Vercel
```bash
npx vercel --prod
```

---

## 🎨 Customization

### Change Personal Info
Edit `index.html` — search for `codnoz` and replace with your name/handle.

### Change Colors
Edit the CSS variables at the top of `styles.css`:
```css
:root {
  --green: #00ff88;    /* Accent color */
  --bg: #0a0a0a;      /* Background */
  --ink: #e0e0e0;     /* Text color */
}
```

### Add Your Own Bots/Projects
Copy any `.bot-card` block in the HTML and update the title, description, and link.

---

## 🧰 Built With

- **HTML5** — Semantic structure
- **CSS3** — Custom properties, grid, flexbox, animations
- **Tailwind CSS** — Utility classes via CDN
- **GSAP** — ScrollTrigger, timeline animations
- **Lenis** — Smooth scroll library
- **JetBrains Mono + Space Grotesk + Inter** — Typography

---

## 📄 License

MIT License — free to use, modify, and share with attribution.

---

## 👤 Author

**@ethicalcodnoz**
- Instagram: [@ethicalcodnoz](https://instagram.com/ethicalcodnoz)
- GitHub: [ethicalcodnoz](https://github.com/ethicalcodnoz)
- Telegram: [@codnoz](https://t.me/codnoz)

> 📌 *Star ⭐ this repo if you liked the design. Follow for more.*

---

*Exploit. Explain. Educate.*
