# Rahul - UI/UX Designer Portfolio

A modern, minimal, and visually captivating personal portfolio website designed for a UI/UX Designer and CSE student. The site embraces an "Apple-inspired" aesthetic, clean typography (Inter font), soft glow effects, glassmorphism, and smooth scroll animations.

## ✨ Features
- **Video Background Hero Section**: A fullscreen hero showcasing an animated gradient overlay designed over an MP4 video background.
- **Glassmorphic Navbar**: A sticky navigational bar that adapts and blurs seamlessly as you scroll down.
- **Modern Project Cards**: "Apple-inspired" layouts using sleek dark-mode backgrounds, glowing hover states, and smooth scaling transitions.
- **Reveal Animations**: Leveraging the JavaScript Intersection Observer API to effortlessly slide and fade elements into view on scroll.
- **Responsive Layout**: Perfectly scales down to tablet and mobile, keeping navigation and readability intact.
- **No Heavy Frameworks**: Hand-coded purely in HTML5, CSS3, and vanilla JavaScript.

## 🚀 Getting Started

To view the portfolio locally:

1. **Clone or Download** the project files to your computer.
2. **Add Your Video Asset**: 
   - Place your background MP4 video file inside the `/assets` folder.
   - Rename the file to `background.mp4`.
   *(If you skip this step, a dark multi-colored overlay will act as a fallback)*
3. **Open `index.html`** in any modern web browser to view the site. No local development server or compilation required.

## 🛠 Tech Stack
- **HTML5**: Semantic web structure
- **CSS3**: Custom design system, CSS variables, Flexbox/Grid layouts, Glassmorphism via `backdrop-filter`, and CSS transitions
- **Vanilla JavaScript**: DOM manipulation, Scroll events, Intersection Observer

## 🎨 Modifying Styles & Colors
The project utilizes CSS Variables for rapid design tweaking. You can easily modify the foundational styling in `style.css`:
```css
:root {
    --bg-color: #050505;
    --text-primary: #ffffff;
    --text-secondary: #a1a1aa;
    --accent-color: #6366f1;
    --accent-glow: rgba(99, 102, 241, 0.6);
}
```

---
*Created for Rahul | UI/UX Designer & CSE Student*
