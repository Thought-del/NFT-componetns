# 🖼️ NFT Preview Card Component

![Preview](design/preview.jpg)

A responsive NFT preview card component.  
This project was built to practice **CSS effects**, **responsive design**, and **micro-interactions**.

[🔗 Live Demo](https://thought-del.github.io/NFT-componetns/) | [📄 Frontend Mentor Challenge](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U)

---

## ✨ Features

- ✅ **Responsive design** — mobile-first approach with fluid layout
- ✅ **Hover effect** — view icon appears with cyan overlay
- ✅ **Depth and shadows** — soft shadows for card elevation
- ✅ **Clean typography** — Outfit font (300, 400, 600)
- ✅ **Accessibility** — semantic HTML, descriptive alt texts
- ✅ **CSS variables** — easy color customization

---

## 🛠 Technologies

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic markup |
| **CSS3** | Flexbox, variables, pseudo-elements, transitions |
| **Google Fonts** | Outfit (300, 400, 600) |

---

## 🧩 Project Structure

```
nft-preview-card/
├── index.html
├── css/
│   ├── main.css              # Main stylesheet
│   ├── variables.css         # Colors, fonts, spacing
│   ├── reset.css             # CSS reset
│   ├── layout.css            # Grid, containers
│   └── components/
│       └── card.css          # Card styles
├── images/                   # Images, icons
└── README.md
```

---

## 🎨 Color Scheme

```css
--color-soft-blue: hsl(215, 51%, 70%);
--color-cyan: hsl(178, 100%, 50%);
--color-dark-blue-main: hsl(217, 54%, 11%);
--color-dark-blue-card: hsl(216, 50%, 16%);
--color-dark-blue-line: hsl(215, 32%, 27%);
--color-white: hsl(0, 0%, 100%);
```

---

## 🧠 Key CSS Techniques

### Hover Effect:
```css
.image-container {
    position: relative;
    border-radius: var(--border-radius-lg);
    overflow: hidden;
    cursor: pointer;
}

.image-container img {
    display: block;
    width: 100%;
    height: auto;
    transition: opacity 0.3s ease;
}

.image-container:hover img {
    opacity: 0.5;
}

.image-container .overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 255, 255, 0.5);
    opacity: 0;
    transition: opacity 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
}

.image-container:hover .overlay {
    opacity: 1;
}

.view-icon {
    width: 48px;
    height: 48px;
}
```

### Ethereum Icon with Text:
```css
.ethereum-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 1rem 0;
}

.price {
    color: var(--color-cyan);
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.time-left {
    color: var(--color-soft-blue);
    display: flex;
    align-items: center;
    gap: 0.5rem;
}
```

### Author Section:
```css
.author {
    display: flex;
    align-items: center;
    gap: 1rem;
    border-top: 1px solid var(--color-dark-blue-line);
    padding-top: 1rem;
}

.author img {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    border: 1px solid var(--color-white);
}

.author-name {
    color: var(--color-white);
    font-weight: 300;
}

.author-name span {
    color: var(--color-soft-blue);
}
```

---

## 📱 Responsive Design

| Device | Width | Layout |
|--------|-------|--------|
| Mobile | < 48em | Full-width card with side padding |
| Desktop | ≥ 48em | Centered card with fixed width (350px) |

---

## 🧪 Testing

- [x] Chrome, Firefox, Safari
- [x] Mobile devices
- [x] Hover effects on desktop
- [x] Responsive layout
- [x] Touch interactions on mobile

---

## 🔍 Key Implementation Details

### Font Import
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600&display=swap" rel="stylesheet">
```

### Card Container
```css
.card {
    max-width: 350px;
    margin: 2rem auto;
    padding: 1.5rem;
    background-color: var(--color-dark-blue-card);
    border-radius: 1rem;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);
}
```

---

## 💡 Lessons Learned

- **Overlay positioning** — using relative/absolute with nested elements
- **Smooth transitions** — `opacity` for fade effects
- **Color contrast** — ensuring text meets accessibility standards
- **Mobile-first approach** — starting with small screens and scaling up

---

## 💬 Contact

- GitHub: [@Thought-del](https://github.com/Thought-del)
- Frontend Mentor: [@Thought-del](https://www.frontendmentor.io/profile/Thought-del)

---

**⭐ If you like this project — please give it a star!**