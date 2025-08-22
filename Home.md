Butterfly CSS Framework Documentation
1. Introduction

Butterfly CSS is a lightweight, attribute-based CSS framework created by Amr Kilany.
It allows developers to style and build layouts, animations, shapes, and components just by writing HTML attributes.

2. Installation
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/AMR2010M/butterfly-css@latest/attributes.css">
<script src="https://cdn.jsdelivr.net/gh/AMR2010M/butterfly-css@latest/dark.js"></script>

3. Layout Utilities
Flexbox

flex-row → Horizontal flex layout, centered items.

flex-column → Vertical flex layout, centered items.

flex-auto → Responsive flex container:

Desktop (>800px): row layout, space-between, wrapping.

Mobile (≤800px): switches to column layout.

[flex-auto] {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
}

@media (max-width: 800px) {
  [flex-auto] {
    flex-direction: column;
  }
}

Responsive Grid (responsive)

The responsive attribute creates a responsive grid layout that adjusts the number of items per row based on screen size.

[responsive] {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  gap: 10px; /* space between items */
}

[responsive] div {
  flex: 1 1 30%;
  max-width: 30%;   /* 3 per row on desktop */
}

/* Tablet: 2 per row */
@media (max-width: 1200px) and (min-width: 768px) {
  [responsive] div {
    flex: 1 1 45%;
    max-width: 45%;
  }
}

/* Mobile: 1 per row */
@media (max-width: 767px) {
  [responsive] div {
    flex: 1 1 90%;
    max-width: 95%;
  }
}


✅ Desktop → 3 items per row
✅ Tablet → 2 items per row
✅ Mobile → 1 item per row

4. Dark Mode Utilities

dark-btn → Dark mode toggle.

Background colors: d{color} (dark), l{color} (light).

Text colors: dt{color}, tl{color}.

5. Sizing Utilities

Fixed: w-x, h-x → Width/height in px (1–999).

Minimum: min-w-x, min-h-x.

Maximum: max-w-x, max-h-x.

Example:

<div w-300 min-w-200 max-w-400 h-200 min-h-150 max-h-250 card>
  Resizable box
</div>

6. Clip-Path Shapes

Attributes like circle, triangle, ellipse, diamond, star, wave, heart, message, tv, mobile, etc.

7. Animations

Standard: spin, bounce, pulse, swing, fadein, flip, shake, grow, shrink, slide-x, slide-y.

Coloring: coloring, coloring-1 … coloring-50.

Floating Balls: ball-move-1 … ball-move-5.

8. Special Effects

birthday-paper, lightfouce, handdrawn, arrow, blur.

9. Hover Effects

hover-1 → Scale up.

hover-2 → Scale down.

hover-3 → Rotate.

hover-4 → Shadow pop.

10. Components

Button: button, btn="color".

Card: card.

11. Text Colors

tgreen-50 → tgreen-900.

tyellow-50 → tyellow-900.

tpurple-50 → tpurple-900.

tgray-50 → tgray-900.

12. Examples
<!-- Responsive Grid -->
<div responsive>
  <div card>Item 1</div>
  <div card>Item 2</div>
  <div card>Item 3</div>
  <div card>Item 4</div>
  <div card>Item 5</div>
  <div card>Item 6</div>
</div>

<!-- Flex Auto -->
<div flex-auto card>
  <div>Logo</div>
  <div>Links</div>
  <div>Profile</div>
</div>

<!-- Dark Mode -->
<div dark-btn dpurple lpurple>
  <p dtwhite tlblue>Dark/Light Text</p>
  <button btn="green">Click Me</button>
</div>

13. Conclusion

Butterfly CSS now includes:

✅ flex-auto → Responsive row-to-column flex layouts.

✅ responsive → Adaptive grid system (3 desktop, 2 tablet, 1 mobile).

✅ Min/max width & height attributes.

✅ Dark mode, animations, clip-path shapes, hover effects, and components.


