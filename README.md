```markdown
# 🖼️ NFT Preview Card Component

![Preview](design/preview.jpg)

Адаптивный компонент карточки для предпросмотра NFT.  
Проект для отработки **CSS-эффектов**, **адаптивной верстки** и **микроанимаций**.

[🔗 Демо]() | [📄 Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U)

---

## ✨ Возможности

- ✅ **Адаптивный дизайн** — mobile-first, резиновая верстка
- ✅ **Эффект при наведении** — появление иконки просмотра, голубой оверлей
- ✅ **Тени и глубина** — мягкие тени для карточки
- ✅ **Чистая типографика** — шрифт Outfit (300, 400, 600)
- ✅ **Доступность** — семантическая разметка, alt-тексты
- ✅ **CSS-переменные** — легкая кастомизация цветов

---

## 🛠 Технологии

| Технология | Назначение |
|------------|------------|
| **HTML5** | Семантическая разметка |
| **CSS3** | Flexbox, переменные, псевдоэлементы, transition |
| **Google Fonts** | Шрифт Outfit (300, 400, 600) |

---

## 🧩 Структура проекта

```
nft-preview-card/
├── index.html
├── css/
│   ├── main.css              # Сборщик стилей
│   ├── variables.css         # Цвета, шрифты, отступы
│   ├── reset.css             # Сброс стилей
│   ├── layout.css            # Сетка, контейнеры
│   └── components/
│       └── card.css          # Стили карточки
├── images/                    # Картинки, иконки
└── README.md
```

---

## 🎨 Цветовая схема

```css
--color-soft-blue: hsl(215, 51%, 70%);
--color-cyan: hsl(178, 100%, 50%);
--color-dark-blue-main: hsl(217, 54%, 11%);
--color-dark-blue-card: hsl(216, 50%, 16%);
--color-dark-blue-line: hsl(215, 32%, 27%);
--color-white: hsl(0, 0%, 100%);
```

---

## 🧠 Ключевые CSS-фишки

### Эффект при наведении:
```css
.image-container {
    position: relative;
    border-radius: var(--border-radius-lg);
    overflow: hidden;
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

---

## 📱 Адаптивность

| Устройство | Ширина | Особенности |
|------------|--------|-------------|
| Mobile | < 48em | Карточка на всю ширину с отступами |
| Desktop | ≥ 48em | Центрированная карточка фиксированной ширины |

---

## 🧪 Тестирование

- [x] Chrome, Firefox, Safari
- [x] Мобильные устройства
- [x] Hover-эффекты на десктопе
- [x] Адаптивность

---

## 💬 Контакты

- GitHub: [@Thought-del](https://github.com/Thought-del)
- Frontend Mentor: [@Thought-del](https://www.frontendmentor.io/profile/Thought-del)

---

**⭐ Если проект понравился — поставь звезду!**
```