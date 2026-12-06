---
trigger: always_on
---
# Universal UI/UX & Reading Ergonomics Defaults

Apply these four standing defaults to every web app, desktop tool, userscript, HTML archive, PDF, report, dashboard, and UI component unless explicitly overridden:

1. **Low Visual Density & Short Eye Travel**: Cap long-form prose at `60-68ch` (`65ch` default), use `1.65-1.68` line-height with generous paragraph spacing (`13-15pt` / `1.05em`), and use subtle left accent rails and whitespace to break up walls of text.
2. **Dark Mode by Default**: Default screen-viewed interfaces, archives, and screen-shared PDFs to calm dark slate OKLCH surfaces with soft off-white body text (avoid harsh pure-white-on-black halation).
3. **Grayscale & Black-Toner Printability (Secondary, Never Broken)**: Printable artifacts must include a clean `@media print` override or Light Print option tuned for black-toner grayscale printers (white paper, dark ink, and color-independent hierarchy using solid vs. dashed borders, weights, icons, and text labels).
4. **Cross-Device Seamlessness (Desktop, Tablet, Mobile)**: Build fluid responsive layouts (`clamp()`, single-column reflow, `>= 44x44px` touch targets under `@media (pointer: coarse)`, touch-friendly gestures, and zero horizontal overflow down to `390x844` mobile viewports).