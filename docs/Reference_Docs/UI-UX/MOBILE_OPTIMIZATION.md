# Veleron Voice-to-Text Mobile Optimization Guide
**Complete Mobile-First Strategy**

**Version:** 1.0
**Date:** October 15, 2025
**Status:** Production-Ready
**Approach:** Mobile-First, Progressive Enhancement

---

## Table of Contents

1. [Responsive Breakpoint Strategy](#responsive-breakpoint-strategy)
2. [Touch Optimization](#touch-optimization)
3. [Mobile Navigation Patterns](#mobile-navigation-patterns)
4. [Typography Scaling](#typography-scaling)
5. [Layout Patterns](#layout-patterns)
6. [Image Optimization](#image-optimization)
7. [Performance Budgets](#performance-budgets)
8. [iOS/Android Considerations](#iosandroid-considerations)
9. [Testing Strategy](#testing-strategy)
10. [Mobile-Specific CSS](#mobile-specific-css)

---

## Responsive Breakpoint Strategy

### Breakpoint Scale (from DESIGN_SYSTEM.md)

```css
/* Mobile-First Breakpoints */
--breakpoint-xs: 375px;    /* Small phones (iPhone SE) */
--breakpoint-sm: 640px;    /* Large phones (iPhone 12+) */
--breakpoint-md: 768px;    /* Tablets (iPad Mini) */
--breakpoint-lg: 1024px;   /* Small laptops, landscape tablets */
--breakpoint-xl: 1280px;   /* Desktops */
--breakpoint-2xl: 1536px;  /* Large desktops */
```

### Container Max Widths

```css
.container {
  width: 100%;
  padding-left: var(--space-4);  /* 16px */
  padding-right: var(--space-4); /* 16px */
  margin: 0 auto;
}

/* Mobile: No max-width, full fluid */
@media (min-width: 375px) {
  .container {
    max-width: 375px;
  }
}

@media (min-width: 640px) {
  .container {
    max-width: 640px;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 768px;
    padding-left: var(--space-6);  /* 24px */
    padding-right: var(--space-6); /* 24px */
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
  }
}

@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
    padding-left: var(--space-8);  /* 32px */
    padding-right: var(--space-8); /* 32px */
  }
}

@media (min-width: 1536px) {
  .container {
    max-width: 1536px;
  }
}
```

### Mobile-First Media Query Pattern

```css
/* Base styles (mobile) */
.feature-card {
  width: 100%;
  padding: var(--space-4);
  margin-bottom: var(--space-4);
}

/* Tablet and up */
@media (min-width: 768px) {
  .feature-card {
    width: calc(50% - var(--space-4));
    padding: var(--space-6);
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .feature-card {
    width: calc(33.333% - var(--space-6));
    padding: var(--space-8);
  }
}
```

### Breakpoint Decision Matrix

| Screen Size | Device | Layout | Nav Pattern | Font Scale |
|-------------|--------|--------|-------------|------------|
| **< 375px** | Small phone | Single column | Hamburger | Base |
| **375-639px** | Phone | Single column | Hamburger | Base |
| **640-767px** | Large phone | Single/Two column | Hamburger | +5% |
| **768-1023px** | Tablet | Two/Three column | Tabs/Drawer | +10% |
| **1024-1279px** | Small laptop | Three/Four column | Horizontal | +15% |
| **1280px+** | Desktop | Four+ column | Horizontal | +20% |

---

## Touch Optimization

### Touch Target Sizing

**Minimum Requirements (WCAG 2.1 AAA):**
- **Minimum:** 44×44px (CSS pixels)
- **Ideal:** 48×48px (iOS recommendation)
- **Spacing:** 8px between targets

```css
/* Button sizing */
.btn {
  min-width: 44px;
  min-height: 44px;
  padding: 12px 24px;
  /* Actual size will be larger due to padding */
}

/* Icon-only button (exact 48×48px for ideal touch) */
.btn-icon {
  width: 48px;
  height: 48px;
  padding: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Large touch target for primary actions */
.btn-primary-mobile {
  min-height: 56px;
  font-size: 18px;
  padding: 16px 32px;
}
```

### Touch Target Spacing

```css
/* Button group with proper spacing */
.action-buttons {
  display: flex;
  gap: 12px; /* Larger than desktop for easier tapping */
  flex-wrap: wrap;
}

@media (min-width: 1024px) {
  .action-buttons {
    gap: 8px; /* Can be tighter on desktop with mouse precision */
  }
}
```

### Touch Gestures

#### Swipe Detection

```javascript
class SwipeDetector {
  constructor(element, onSwipe) {
    this.element = element;
    this.onSwipe = onSwipe;
    this.startX = 0;
    this.startY = 0;
    this.distX = 0;
    this.distY = 0;
    this.threshold = 50; // Minimum swipe distance
    this.restraint = 100; // Maximum perpendicular distance
    this.allowedTime = 300; // Maximum swipe time
    this.startTime = 0;

    this.element.addEventListener('touchstart', this.handleTouchStart.bind(this));
    this.element.addEventListener('touchmove', this.handleTouchMove.bind(this));
    this.element.addEventListener('touchend', this.handleTouchEnd.bind(this));
  }

  handleTouchStart(e) {
    const touch = e.changedTouches[0];
    this.startX = touch.pageX;
    this.startY = touch.pageY;
    this.startTime = new Date().getTime();
  }

  handleTouchMove(e) {
    // Prevent default to avoid scrolling while swiping
    // e.preventDefault();
  }

  handleTouchEnd(e) {
    const touch = e.changedTouches[0];
    this.distX = touch.pageX - this.startX;
    this.distY = touch.pageY - this.startY;
    const elapsedTime = new Date().getTime() - this.startTime;

    if (elapsedTime <= this.allowedTime) {
      // Horizontal swipe
      if (Math.abs(this.distX) >= this.threshold && Math.abs(this.distY) <= this.restraint) {
        const direction = this.distX < 0 ? 'left' : 'right';
        this.onSwipe(direction);
      }
      // Vertical swipe
      else if (Math.abs(this.distY) >= this.threshold && Math.abs(this.distX) <= this.restraint) {
        const direction = this.distY < 0 ? 'up' : 'down';
        this.onSwipe(direction);
      }
    }
  }
}

// Usage
const transcriptionArea = document.querySelector('.transcription-area');
new SwipeDetector(transcriptionArea, (direction) => {
  if (direction === 'left') {
    showNextTranscription();
  } else if (direction === 'right') {
    showPreviousTranscription();
  }
});
```

#### Pinch-to-Zoom (Text Size)

```javascript
class PinchZoom {
  constructor(element) {
    this.element = element;
    this.scale = 1;
    this.lastScale = 1;

    this.element.addEventListener('touchstart', this.handleTouchStart.bind(this));
    this.element.addEventListener('touchmove', this.handleTouchMove.bind(this));
  }

  handleTouchStart(e) {
    if (e.touches.length === 2) {
      this.lastScale = this.getDistance(e.touches);
    }
  }

  handleTouchMove(e) {
    if (e.touches.length === 2) {
      e.preventDefault();
      const currentDistance = this.getDistance(e.touches);
      const delta = currentDistance / this.lastScale;
      this.scale *= delta;
      this.scale = Math.max(1, Math.min(3, this.scale)); // Limit 1x-3x

      this.element.style.fontSize = `${this.scale}em`;
      this.lastScale = currentDistance;
    }
  }

  getDistance(touches) {
    const dx = touches[0].pageX - touches[1].pageX;
    const dy = touches[0].pageY - touches[1].pageY;
    return Math.sqrt(dx * dx + dy * dy);
  }
}
```

### Haptic Feedback (iOS/Android)

```javascript
// Vibration API (Android, limited iOS support)
function hapticFeedback(type = 'light') {
  if ('vibrate' in navigator) {
    switch (type) {
      case 'light':
        navigator.vibrate(10);
        break;
      case 'medium':
        navigator.vibrate(20);
        break;
      case 'heavy':
        navigator.vibrate(50);
        break;
      case 'success':
        navigator.vibrate([10, 50, 10]);
        break;
      case 'error':
        navigator.vibrate([50, 100, 50]);
        break;
    }
  }
}

// Usage: Trigger on button press
document.querySelector('.record-button').addEventListener('touchstart', () => {
  hapticFeedback('medium');
});

// Success feedback
document.querySelector('.save-button').addEventListener('click', () => {
  hapticFeedback('success');
});
```

---

## Mobile Navigation Patterns

### 1. Hamburger Menu (Most Common)

```html
<nav class="mobile-nav">
  <div class="nav-header">
    <button class="hamburger" aria-label="Menu" aria-expanded="false">
      <span class="hamburger-line"></span>
      <span class="hamburger-line"></span>
      <span class="hamburger-line"></span>
    </button>
    <div class="logo">Veleron</div>
  </div>

  <div class="nav-menu" aria-hidden="true">
    <a href="#home">Home</a>
    <a href="#features">Features</a>
    <a href="#settings">Settings</a>
    <a href="#help">Help</a>
  </div>
</nav>
```

```css
.mobile-nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: var(--navy-900);
  z-index: var(--z-fixed);
  border-bottom: 1px solid var(--navy-700);
}

.nav-header {
  display: flex;
  align-items: center;
  padding: var(--space-4);
  gap: var(--space-4);
}

.hamburger {
  width: 48px;
  height: 48px;
  background: none;
  border: none;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  cursor: pointer;
}

.hamburger-line {
  width: 24px;
  height: 2px;
  background: var(--cream-50);
  border-radius: 2px;
  transition: transform var(--duration-fast) var(--ease-out),
              opacity var(--duration-fast) var(--ease-out);
}

/* Animated hamburger to X */
.hamburger[aria-expanded="true"] .hamburger-line:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}

.hamburger[aria-expanded="true"] .hamburger-line:nth-child(2) {
  opacity: 0;
}

.hamburger[aria-expanded="true"] .hamburger-line:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

.nav-menu {
  position: fixed;
  top: 60px;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--navy-800);
  display: flex;
  flex-direction: column;
  padding: var(--space-6);
  gap: var(--space-4);
  transform: translateX(-100%);
  transition: transform var(--duration-normal) var(--ease-out);
}

.nav-menu[aria-hidden="false"] {
  transform: translateX(0);
}

.nav-menu a {
  color: var(--cream-50);
  text-decoration: none;
  font-size: var(--text-body-lg);
  padding: var(--space-4);
  border-radius: var(--space-2);
  transition: background var(--duration-fast) var(--ease-out);
}

.nav-menu a:hover,
.nav-menu a:focus {
  background: var(--glass-white-10);
}

/* Hide on desktop */
@media (min-width: 1024px) {
  .hamburger {
    display: none;
  }

  .nav-menu {
    position: static;
    flex-direction: row;
    transform: none;
    padding: 0;
  }
}
```

```javascript
const hamburger = document.querySelector('.hamburger');
const navMenu = document.querySelector('.nav-menu');

hamburger.addEventListener('click', () => {
  const isExpanded = hamburger.getAttribute('aria-expanded') === 'true';
  hamburger.setAttribute('aria-expanded', !isExpanded);
  navMenu.setAttribute('aria-hidden', isExpanded);

  // Prevent body scroll when menu open
  document.body.style.overflow = isExpanded ? '' : 'hidden';
});
```

### 2. Bottom Navigation Bar (App-like)

```html
<nav class="bottom-nav">
  <a href="#home" class="bottom-nav-item active">
    <span class="icon">🏠</span>
    <span class="label">Home</span>
  </a>
  <a href="#record" class="bottom-nav-item">
    <span class="icon">🎤</span>
    <span class="label">Record</span>
  </a>
  <a href="#history" class="bottom-nav-item">
    <span class="icon">📝</span>
    <span class="label">History</span>
  </a>
  <a href="#settings" class="bottom-nav-item">
    <span class="icon">⚙️</span>
    <span class="label">Settings</span>
  </a>
</nav>
```

```css
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--navy-800);
  border-top: 1px solid var(--navy-700);
  display: flex;
  justify-content: space-around;
  padding: var(--space-2) 0;
  z-index: var(--z-fixed);
  /* Account for iOS home indicator */
  padding-bottom: max(var(--space-2), env(safe-area-inset-bottom));
}

.bottom-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-1);
  padding: var(--space-2);
  min-width: 64px;
  color: var(--cream-200);
  text-decoration: none;
  transition: color var(--duration-fast) var(--ease-out);
}

.bottom-nav-item.active {
  color: var(--purple-400);
}

.bottom-nav-item .icon {
  font-size: 24px;
}

.bottom-nav-item .label {
  font-size: 12px;
  font-weight: 500;
}

/* Hide on desktop */
@media (min-width: 1024px) {
  .bottom-nav {
    display: none;
  }
}
```

### 3. Drawer Menu (Slide-in)

```html
<aside class="drawer" aria-hidden="true">
  <div class="drawer-header">
    <h2>Menu</h2>
    <button class="drawer-close" aria-label="Close menu">×</button>
  </div>
  <nav class="drawer-nav">
    <a href="#home">Home</a>
    <a href="#features">Features</a>
    <a href="#settings">Settings</a>
  </nav>
</aside>

<div class="drawer-backdrop" aria-hidden="true"></div>
```

```css
.drawer {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: 280px;
  max-width: 80%;
  background: var(--navy-800);
  z-index: var(--z-modal);
  transform: translateX(-100%);
  transition: transform var(--duration-normal) var(--ease-out);
  overflow-y: auto;
}

.drawer[aria-hidden="false"] {
  transform: translateX(0);
}

.drawer-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: calc(var(--z-modal) - 1);
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--duration-normal) var(--ease-out);
}

.drawer-backdrop[aria-hidden="false"] {
  opacity: 1;
  pointer-events: auto;
}

.drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-6);
  border-bottom: 1px solid var(--navy-700);
}

.drawer-close {
  width: 48px;
  height: 48px;
  background: none;
  border: none;
  color: var(--cream-50);
  font-size: 32px;
  cursor: pointer;
}

.drawer-nav {
  display: flex;
  flex-direction: column;
  padding: var(--space-4);
  gap: var(--space-2);
}

.drawer-nav a {
  color: var(--cream-50);
  text-decoration: none;
  padding: var(--space-4);
  border-radius: var(--space-2);
  transition: background var(--duration-fast) var(--ease-out);
}

.drawer-nav a:hover {
  background: var(--glass-white-10);
}
```

---

## Typography Scaling

### Fluid Typography with clamp()

```css
/* Automatically scales between mobile and desktop */
h1 {
  font-size: clamp(32px, 5vw, 48px);
  /* Min: 32px (mobile), Preferred: 5% of viewport, Max: 48px (desktop) */
}

h2 {
  font-size: clamp(24px, 4vw, 36px);
}

h3 {
  font-size: clamp(20px, 3vw, 30px);
}

p {
  font-size: clamp(16px, 1.5vw, 18px);
}
```

### Responsive Typography Scale

```css
/* Mobile base (375px) */
:root {
  --text-display: 36px;
  --text-h1: 32px;
  --text-h2: 24px;
  --text-h3: 20px;
  --text-body: 16px;
  --text-small: 14px;
}

/* Large phone (640px+) */
@media (min-width: 640px) {
  :root {
    --text-display: 42px;
    --text-h1: 36px;
    --text-h2: 28px;
    --text-h3: 22px;
    --text-body: 16px;
    --text-small: 14px;
  }
}

/* Tablet (768px+) */
@media (min-width: 768px) {
  :root {
    --text-display: 48px;
    --text-h1: 40px;
    --text-h2: 32px;
    --text-h3: 24px;
    --text-body: 17px;
    --text-small: 14px;
  }
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
  :root {
    --text-display: 60px;
    --text-h1: 48px;
    --text-h2: 36px;
    --text-h3: 28px;
    --text-body: 18px;
    --text-small: 14px;
  }
}
```

### Line Height Adjustments

```css
/* Mobile: Tighter line height for smaller screens */
p {
  line-height: 1.5;
}

/* Desktop: More relaxed for readability */
@media (min-width: 1024px) {
  p {
    line-height: 1.625;
  }
}
```

---

## Layout Patterns

### 1. Single Column Stack (Mobile Default)

```css
.feature-grid {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.feature-card {
  width: 100%;
}
```

### 2. CSS Grid Responsive

```css
.feature-grid {
  display: grid;
  gap: var(--space-4);
  /* Mobile: 1 column */
  grid-template-columns: 1fr;
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .feature-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--space-6);
  }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
  .feature-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-8);
  }
}

/* Auto-responsive with minmax */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-6);
}
```

### 3. Flexbox Stack to Row

```css
.button-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

@media (min-width: 640px) {
  .button-group {
    flex-direction: row;
    gap: var(--space-4);
  }
}
```

### 4. Card Layout

```css
.card {
  background: var(--glass-white-20);
  backdrop-filter: blur(24px);
  border-radius: var(--space-4);
  padding: var(--space-4);
}

@media (min-width: 768px) {
  .card {
    padding: var(--space-6);
  }
}

@media (min-width: 1024px) {
  .card {
    padding: var(--space-8);
  }
}
```

---

## Image Optimization

### Responsive Images with srcset

```html
<img
  src="microphone-800w.jpg"
  srcset="
    microphone-400w.jpg 400w,
    microphone-800w.jpg 800w,
    microphone-1200w.jpg 1200w,
    microphone-1600w.jpg 1600w
  "
  sizes="
    (max-width: 640px) 100vw,
    (max-width: 1024px) 50vw,
    800px
  "
  alt="Professional microphone for voice recording"
  loading="lazy"
/>
```

### Lazy Loading with Intersection Observer

```javascript
const imageObserver = new IntersectionObserver((entries, observer) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;
      img.classList.remove('lazy');
      observer.unobserve(img);
    }
  });
});

document.querySelectorAll('img.lazy').forEach(img => {
  imageObserver.observe(img);
});
```

```html
<img
  class="lazy"
  data-src="actual-image.jpg"
  src="placeholder-tiny.jpg"
  alt="Description"
/>
```

### WebP Format with Fallback

```html
<picture>
  <source srcset="image.webp" type="image/webp">
  <source srcset="image.jpg" type="image/jpeg">
  <img src="image.jpg" alt="Description">
</picture>
```

### CSS Background Images (Responsive)

```css
.hero {
  background-image: url('hero-mobile.jpg');
  background-size: cover;
  background-position: center;
}

@media (min-width: 768px) {
  .hero {
    background-image: url('hero-tablet.jpg');
  }
}

@media (min-width: 1024px) {
  .hero {
    background-image: url('hero-desktop.jpg');
  }
}

/* High DPI displays */
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
  .hero {
    background-image: url('hero-mobile@2x.jpg');
  }

  @media (min-width: 1024px) {
    .hero {
      background-image: url('hero-desktop@2x.jpg');
    }
  }
}
```

---

## Performance Budgets

### Target Metrics (Mobile)

| Metric | Target | Critical |
|--------|--------|----------|
| **Initial Load** | < 2s | < 3s |
| **Initial Bundle Size** | < 200KB | < 300KB |
| **Time to Interactive (TTI)** | < 3s | < 5s |
| **First Contentful Paint (FCP)** | < 1s | < 2s |
| **Largest Contentful Paint (LCP)** | < 2.5s | < 4s |
| **Animation Frame Rate** | 60fps | 30fps |

### Bundle Size Optimization

```javascript
// Code splitting with dynamic imports
const loadTranscriptionModule = async () => {
  const module = await import('./transcription.js');
  return module;
};

// Lazy load heavy libraries
button.addEventListener('click', async () => {
  const { transcribe } = await import('./whisper.js');
  transcribe(audio);
});
```

### Resource Loading Priorities

```html
<!-- Critical CSS inline -->
<style>
  /* Critical above-the-fold styles */
</style>

<!-- Preload key resources -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="hero.jpg" as="image">

<!-- Defer non-critical CSS -->
<link rel="stylesheet" href="non-critical.css" media="print" onload="this.media='all'">

<!-- Defer non-critical JavaScript -->
<script src="analytics.js" defer></script>
```

### Service Worker for Offline

```javascript
// service-worker.js
const CACHE_NAME = 'veleron-v1';
const urlsToCache = [
  '/',
  '/styles.css',
  '/app.js',
  '/offline.html'
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => response || fetch(event.request))
  );
});
```

---

## iOS/Android Considerations

### iOS Safe Areas (Notch Support)

```css
/* Account for iPhone notch */
.app {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}

/* Bottom navigation with safe area */
.bottom-nav {
  padding-bottom: max(12px, env(safe-area-inset-bottom));
}
```

### Viewport Meta Tag

```html
<!-- Essential for responsive design -->
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">

<!-- Disable zoom (use cautiously, accessibility concern) -->
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">

<!-- iOS-specific -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Veleron">

<!-- Android-specific -->
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#111827">
```

### Status Bar Styling

```html
<!-- iOS status bar color -->
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

<!-- Android status bar color -->
<meta name="theme-color" content="#111827">
```

### Prevent iOS Bounce Scroll

```css
body {
  overscroll-behavior-y: none;
}
```

### Disable iOS Tap Highlight

```css
/* Remove blue highlight on tap */
* {
  -webkit-tap-highlight-color: transparent;
}

/* Or customize it */
button {
  -webkit-tap-highlight-color: rgba(139, 92, 246, 0.2);
}
```

### Native App Feel

```css
body {
  /* Prevent text selection */
  -webkit-user-select: none;
  user-select: none;

  /* Prevent callout on long press */
  -webkit-touch-callout: none;

  /* Smooth scrolling */
  -webkit-overflow-scrolling: touch;
}

/* Allow text selection in specific areas */
.transcription-text {
  -webkit-user-select: text;
  user-select: text;
}
```

---

## Testing Strategy

### Physical Device Testing

**Essential Devices:**
- iPhone SE (smallest modern iPhone)
- iPhone 12/13 (standard size)
- iPhone 14 Pro Max (large, notch)
- Samsung Galaxy S21 (Android)
- iPad Mini (small tablet)
- iPad Pro (large tablet)

### Browser DevTools Testing

```javascript
// Chrome DevTools: Cmd+Shift+M (Mac) or Ctrl+Shift+M (Windows)
// Test responsive breakpoints
// Simulate touch events
// Throttle network to 3G/4G
```

### Viewport Testing Matrix

| Viewport | Width | Device Example | Priority |
|----------|-------|----------------|----------|
| **XS** | 320px | iPhone SE | High |
| **SM** | 375px | iPhone 12 | Critical |
| **MD** | 414px | iPhone 12 Pro Max | High |
| **LG** | 768px | iPad Mini | Medium |
| **XL** | 1024px | iPad Pro | Medium |
| **2XL** | 1280px+ | Desktop | Low (mobile-first) |

### Touch Event Testing

```html
<!-- Add to page for debugging touch -->
<div id="touch-debug" style="position: fixed; top: 0; left: 0; background: rgba(0,0,0,0.8); color: white; padding: 10px; z-index: 9999;"></div>

<script>
const debug = document.getElementById('touch-debug');

document.addEventListener('touchstart', (e) => {
  debug.textContent = `Touch Start: ${e.touches.length} finger(s)`;
});

document.addEventListener('touchmove', (e) => {
  const touch = e.touches[0];
  debug.textContent = `Touch Move: ${Math.round(touch.pageX)}, ${Math.round(touch.pageY)}`;
});

document.addEventListener('touchend', () => {
  debug.textContent = 'Touch End';
});
</script>
```

---

## Mobile-Specific CSS

### Complete Mobile Stylesheet

```css
/* Mobile-First Base Styles */
@media (max-width: 1023px) {

  /* Typography adjustments */
  body {
    font-size: 16px;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
  }

  /* Comfortable spacing */
  section {
    padding: var(--space-8) var(--space-4);
  }

  /* Full-width buttons on mobile */
  .btn-mobile-full {
    width: 100%;
    justify-content: center;
  }

  /* Stack form elements */
  .form-row {
    flex-direction: column;
  }

  /* Hide desktop-only elements */
  .desktop-only {
    display: none !important;
  }

  /* Larger tap targets */
  button, a, input, select, textarea {
    min-height: 44px;
  }

  /* Sticky header on mobile */
  .header {
    position: sticky;
    top: 0;
    z-index: var(--z-sticky);
  }

  /* Bottom padding for bottom nav */
  .main-content {
    padding-bottom: 80px; /* Height of bottom nav + buffer */
  }

  /* Modal full-screen on mobile */
  .modal {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    border-radius: 0;
    max-width: none;
  }

  /* Simplified animations */
  .feature-card {
    transition: transform 0.2s;
  }

  .feature-card:active {
    transform: scale(0.98);
  }
}

/* Touch-specific optimizations */
@media (hover: none) and (pointer: coarse) {

  /* Remove hover effects on touch devices */
  .card:hover {
    transform: none;
  }

  /* Use :active instead */
  .card:active {
    transform: scale(0.98);
  }

  /* Larger clickable areas */
  a, button {
    padding: 12px 16px;
  }
}

/* Landscape phone specific */
@media (max-width: 896px) and (orientation: landscape) {

  /* Reduce vertical spacing in landscape */
  section {
    padding: var(--space-4) var(--space-6);
  }

  /* Smaller modals in landscape */
  .modal {
    max-height: 90vh;
    overflow-y: auto;
  }
}
```

---

## Success Criteria

### Performance
- [ ] Initial load < 2s on 4G
- [ ] Bundle size < 200KB
- [ ] 60fps animations on mid-range devices
- [ ] Lighthouse mobile score ≥ 90

### Usability
- [ ] All touch targets ≥ 44×44px
- [ ] No horizontal scrolling
- [ ] Text readable without zoom (minimum 16px)
- [ ] Forms usable with on-screen keyboard

### Compatibility
- [ ] Works on iOS 14+
- [ ] Works on Android 10+
- [ ] Tested on 5+ physical devices
- [ ] PWA installable (optional)

---

## Cross-References

- See [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) for responsive breakpoints and spacing
- See [ACCESSIBILITY_CHECKLIST.md](./ACCESSIBILITY_CHECKLIST.md) for touch target sizing
- See [ANIMATION_LIBRARY.md](./ANIMATION_LIBRARY.md) for mobile animation considerations
- See [COMPONENT_LIBRARY.md](./COMPONENT_LIBRARY.md) for responsive component variants

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Maintained by:** Veleron Design Team
**Status:** Production-Ready - Mobile-First Optimized
