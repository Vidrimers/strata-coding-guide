# AGENTS.md — HTML5 / CSS3 / Vanilla JS Project Standards (Strata Local Inference)

## 1. Local Inference & Context Rules (Strata)
- **Protect Context Window:** Do NOT inspect or read minified files (`*.min.css`, `*.min.js`), large inline SVGs, font files, or asset folders (`images/`, `img/`, `fonts/`, `media/`, `vendor/`, `dist/`, `node_modules/`).
- **Minimal Diffs:** Prefer targeted line/block edits over rewriting large HTML or CSS files from scratch.
- **Complete Code Only:** Never abbreviate HTML sections or CSS rule blocks with comments like `<!-- ... rest of markup ... -->` or `/* ... remaining styles ... */`.
- **Concise Communication:** Keep responses brief, technical, and focused on implementation.

## 2. HTML5 & Accessibility Conventions
- Use semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) and proper heading order (`<h1>`–`<h6>`).
- Ensure accessibility: meaningful `alt` text on images, `aria-label` on interactive icon buttons, explicit `<label>` elements for form controls, and keyboard-accessible focus states (`:focus-visible`).
- Avoid inline `style` attributes in HTML; keep presentation inside CSS files.

## 3. CSS3 & Responsive Layout Standards
- Centralize colors, fonts, spacing, and radii in `:root` CSS Custom Properties (`--var-name`).
- Use CSS Grid and Flexbox with `gap` for layout structure; avoid `float` and `!important`.
- Maintain consistent naming (BEM `block__element--modifier` or existing project convention) and do not introduce Tailwind or external CSS frameworks unless already present in the project.
- Ensure responsive behavior across mobile (`360px`), tablet (`768px`), and desktop (`1280px+`) viewports without horizontal scrolling.

## 4. Vanilla JavaScript Guidelines
- Keep scripts modular, avoid global namespace pollution, and safely check DOM element existence before attaching listeners.

## 5. Verification (Windows PowerShell)
- Preview static pages locally when verifying layout or scripts:
  - `python -m http.server 8000` or `npx serve .`
