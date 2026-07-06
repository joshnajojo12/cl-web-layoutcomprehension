# cl-web-layoutcomprehension

A modern, responsive, and visually stunning Landing Page designed with **HTML5 and CSS3** (Vanilla CSS) to demonstrate **Fundamental CSS Layout** concepts. This project contains no JavaScript, Bootstrap, Tailwind CSS, or other frameworks.

This landing page was built as part of the µLearn web layout comprehension task: `#cl-web-layoutcomprehension`.

## 🚀 Theme & Visuals

The page features a cohesive purple-and-blue gradient design system with smooth interactive micro-animations, premium modern typography, and a mobile-first responsive layout.

## 🛠️ Key CSS Layout Concepts Demonstrated

1. **CSS Flexbox**:
   - Navigation links alignment in the sticky header.
   - Two-column horizontal layout for the **Hero Section** (collapsing on mobile).
   - Two-column horizontal layout for the **About Section** (collapsing to a single-column layout on mobile devices).
   - Equal-width, horizontally aligned statistics cards in the **Statistics Section**.
   - Centering and column alignments in the **Call To Action (CTA) Section**.
   - Alignment and layout structure in the **Footer**.

2. **CSS Grid**:
   - Three-column grid layout for the **Features Section** using `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` to auto-flow and scale based on viewport size.
   - Explicit gap management using `gap` and `row-gap`.

3. **CSS Positioning**:
   - `position: sticky` on the `<header>` element for a sleek top-scrolling navigation bar.
   - `position: relative` and `position: absolute` for overlay text, button icons, card transitions, and decorative elements.

4. **Responsive Media Queries**:
   - Tailored breakpoints at `1024px` (tablets) and `768px` (mobile screens) adjusting margins, padding, column structures, and font sizes.

5. **Box Model, Spacing & Sizing**:
   - Intentional use of margins, paddings, responsive heights/widths (`100vh`, `%`, `rem`, `em`), and flexible content wrappers.

---

## 📁 Project Structure

```text
cl-web-layoutcomprehension/
│
├── index.html
├── style.css
├── images/
│   ├── hero.jpg
│   ├── feature1.jpg
│   ├── feature2.jpg
│   ├── feature3.jpg
│   └── .gitkeep
├── README.md
└── LICENSE
```

---

## 🎨 Theme & Typography

- **Colors**: Premium Purple & Blue Gradient theme.
  - Primary Accent: Gradient `linear-gradient(135deg, #7c3aed, #2563eb)` (Purple to Blue)
  - Dark Primary Text / Bg: `#0f172a` (Slate / Navy)
  - Light Backgrounds: `#f8fafc` (Light Slate/Gray) & `#f5f3ff` (Soft Purple)
  - White Base: `#ffffff`
- **Fonts**: **Outfit** & **Inter** (imported from Google Fonts) for a modern, tech-oriented look.
- **Visuals**: Modern card shadows (`box-shadow`), beautiful card border radii, and custom-styled hover actions.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
