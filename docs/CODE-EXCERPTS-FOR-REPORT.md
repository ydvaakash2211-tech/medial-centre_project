# Real code excerpts for section 7.5

Extracted from the project files. Use these in your report instead of illustrative examples, and write your own explanation of each.

## HTML 1: header, nav, main and footer (index.html)

```html
<header class="site-header">
  <a href="#top" class="brand"><span class="brand-mark"><i class="fas fa-cross"></i></span>
    <span class="brand-name">Malta International<small>Medical Centre</small></span></a>
  <nav class="main-menu" aria-label="Main navigation">
    <a href="#about">About</a><a href="#specialists">Specialists</a><a href="#services">Services</a>
    <a href="#gallery">Gallery</a><a href="#faq">FAQ</a><a href="#contact">Contact</a>
  </nav>
  <div class="header-actions">
    <a href="LoginForm.html" class="link-login">Patient login</a>
    <a href="#appointment" class="btn btn-red">Book a visit</a>
    <button type="button" class="menu-toggle" id="menuToggle" aria-label="Open menu" aria-expanded="false"><i class="fas fa-bars"></i></button>
  </div>
</header>
```

- Real structure: the nav sits inside the header. The main element is `<main id="top" tabindex="-1">`.
- Section IDs in the file, in order: about, specialists, services, faq, gallery, contact, appointment. The footer is `<footer class="site-footer">`.
- The skip link (`<a class="skip-link" href="#top">`) is placed before the header.

## HTML 2: form labels (index.html)

```html
<label for="contactName">Name</label>
        <input id="contactName" type="text"><small class="field-error" id="contactNameError"></small>
        <label for="contactEmail">Email</label>
        <input id="contactEmail" type="email"><small class="field-error" id="contactEmailError"></small>
```

- Each label `for` matches the input `id`. Error text has its own element, e.g. `contactNameError`.
- The newsletter field uses a visually hidden label (`<label class="visually-hidden" for="newsletterEmail">`) inside `<form id="newsletterForm">`.

## HTML 3: image alt text (index.html)

```html
<img decoding="async" referrerpolicy="no-referrer" class="doctor-photo" src="images/doctor-borg.jpg" data-remote="https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?auto=format&fit=crop&w=600&q=80" width="600" height="700" loading="lazy" alt="Portrait of a bearded man in a white coat with a stethoscope and arms crossed (stock photo, not Dr. Joseph Borg)">
```

- All 17 images have non-empty alt text describing what the photo shows.
- Each image has a local `src` and a `data-remote` fallback link.

## CSS 1: custom properties (css/style.css)

```css
:root{
  --sea-deep:#0a2f4f; --sea:#1b6f9f; --foam:#eaf3f4; --stone:#f7f9f9;
  --flag-red:#c8102e; --ink:#17212b; --muted:#53626f; --line:#d5e1e4;
  --header-h:68px; --radius:14px;
}
```

- The variables are used throughout, e.g. `color:var(--ink)`, `background:var(--foam)`, `var(--flag-red)`. Check the file for the exact lines you quote.

## CSS 2: Grid (css/style.css)

```css
.grid{display:grid;gap:20px}
.grid-4{grid-template-columns:repeat(auto-fit,minmax(230px,1fr))}
.grid-3{grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
```

- `auto-fit` with `minmax()` makes the columns wrap without a media query. Used by About panels, doctor cards, service cards and the gallery.

## CSS 3: Flexbox (css/style.css)

```css
.site-header{position:fixed;top:34px;left:0;right:0;height:var(--header-h);z-index:50;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 clamp(16px,4vw,48px);gap:16px}
```

- Flexbox lines up the brand, menu and buttons in the header. It is also used for `.header-actions`, `.hero-buttons`, `.newsletter-row`.

## CSS 4: media queries (css/style.css)

```css
@media (max-width:1024px){
  .main-menu,.link-login,.header-actions .btn-red{display:none}
  .menu-toggle{display:block}
  .hero,.voices,.contact-layout{grid-template-columns:1fr}
  .hero-art{min-height:320px}
  .footer-grid{grid-template-columns:1fr 1fr}
}

@media (max-width:520px){
  .footer-grid{grid-template-columns:1fr}
  .brand-name small{display:none}
}
```

- Breakpoints in the file: 1024px, 900px, 520px and 360px.
- At 1024px the desktop menu is replaced by the hamburger button and the hero and contact layouts become one column.

## JS 1: mobile drawer (js/script.js)

```javascript
function openMobileDrawer() {
  mobileDrawer.classList.add('is-open');
  drawerBackdrop.classList.add('is-visible');
  menuToggle.setAttribute('aria-expanded', 'true');
  openOverlay(mobileDrawer, [mobileDrawer, drawerBackdrop], byId('drawerClose'), closeMobileDrawer);
}

function closeMobileDrawer(restoreFocus) {
  if (!mobileDrawer.classList.contains('is-open')) return;
  mobileDrawer.classList.remove('is-open');
  drawerBackdrop.classList.remove('is-visible');
  menuToggle.setAttribute('aria-expanded', 'false');
  closeOverlay(restoreFocus === true);
}
```

- It toggles `is-open` classes, updates `aria-expanded`, and calls the shared overlay manager.

## JS 2: popup focus management (js/script.js)

```javascript
function openOverlay(container, keepElements, focusTarget, onClose) {
  overlayState = { container: container, opener: document.activeElement, onClose: onClose };
  Array.from(document.body.children).forEach(function (el) {
    if (el.tagName !== 'SCRIPT' && keepElements.indexOf(el) === -1) el.setAttribute('inert', '');
  });
  document.body.style.overflow = 'hidden';
  focusTarget.focus();
}

function closeOverlay(restoreFocus) {
  if (!overlayState) return;
  var opener = overlayState.opener;
  overlayState = null;
  Array.from(document.body.children).forEach(function (el) { el.removeAttribute('inert'); });
  document.body.style.overflow = '';
  if (restoreFocus && opener && opener.focus) opener.focus();
}

document.addEventListener('keydown', function (event) {
  if (!overlayState) return;
  if (event.key === 'Escape') { overlayState.onClose(true); return; }
  if (event.key !== 'Tab') return;
  var items = Array.from(overlayState.container.querySelectorAll(FOCUSABLE));
  if (items.length === 0) { event.preventDefault(); return; }
  var first = items[0], last = items[items.length - 1];
  if (event.shiftKey && document.activeElement === first) { event.preventDefault(); last.focus(); }
  else if (!event.shiftKey && document.activeElement === last) { event.preventDefault(); first.focus(); }
});
```

- It stores the element that had focus, sets `inert` on the rest of the page, moves focus into the dialog, traps Tab, closes on Escape and returns focus.
- Automated tests A1 to A4 pass in a simulated DOM; real keyboard testing is still pending.

## JS 3: validation (js/script.js)

```javascript
var EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
var MALTA_PHONE_PATTERNvar MALTA_PHONE_PATTERN = /^(\+356)?\s?[279]\d{3}\s?\d{4}$/;

function getLocalDateString(date) {
  var month = String(date.getMonth() + 1).padStart(2, '0');
  var day = String(date.getDate()).padStart(2, '0');
  return date.getFullYear() + '-' + month + '-' + day;
}

function showFieldError(inputId, message) {
  var input = byId(inputId), errorBox = byId(inputId + 'Error');
  input.classList.add('input-invalid');
  input.setAttribute('aria-invalid', 'true');
  input.setAttribute('aria-describedby', errorBox.id);
  errorBox.textContent = message;
  errorBox.classList.add('is-visible');
}
```

- Real email check is a regular expression, not `includes("@")`.
- The phone rule accepts an optional +356 then 8 digits starting with 2, 7 or 9.
- Dates use the visitor's local date; error messages are linked to fields with `aria-invalid` and `aria-describedby`.
