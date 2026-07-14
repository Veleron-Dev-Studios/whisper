# Veleron Voice-to-Text Glassmorphism Patterns
**Reusable Glass Effect Components**

**Version:** 1.0
**Date:** October 15, 2025
**Browser Support:** Chrome 76+, Safari 14+, Firefox 103+, Edge 79+

---

## Table of Contents

1. [Core Glass Effect](#core-glass-effect)
2. [Glass Card Patterns](#glass-card-patterns)
3. [Glass Navigation](#glass-navigation)
4. [Glass Modals](#glass-modals)
5. [Glass Form Inputs](#glass-form-inputs)
6. [Advanced Layering](#advanced-layering)
7. [Performance Optimization](#performance-optimization)
8. [Browser Fallbacks](#browser-fallbacks)

---

## Core Glass Effect

### Base Glass Properties

```css
.glass-base {
  /* Frosted glass background */
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px); /* Safari support */

  /* Subtle border for definition */
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 12px;

  /* Glass shadow */
  box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);

  /* Optional inner glow */
  box-shadow:
    0 8px 32px 0 rgba(31, 38, 135, 0.37),
    inset 0 1px 1px rgba(255, 255, 255, 0.1);
}
```

### Dark Glass Variation

```css
.glass-dark {
  background: rgba(17, 24, 39, 0.6);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.5);
}
```

---

## Glass Card Patterns

### Pattern 1: Subtle Glass Card

**Use Case:** Content cards, feature boxes

```css
.glass-card-subtle {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 16px 0 rgba(31, 38, 135, 0.25);
  transition: all 0.3s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-card-subtle:hover {
  background: rgba(255, 255, 255, 0.12);
  transform: translateY(-4px);
  box-shadow: 0 8px 24px 0 rgba(31, 38, 135, 0.35);
}
```

### Pattern 2: Prominent Glass Card

**Use Case:** Hero cards, primary CTAs

```css
.glass-card-prominent {
  background: rgba(255, 255, 255, 0.20);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 2px solid rgba(255, 255, 255, 0.25);
  border-radius: 20px;
  padding: 32px;
  box-shadow:
    0 12px 40px 0 rgba(31, 38, 135, 0.40),
    inset 0 1px 2px rgba(255, 255, 255, 0.2);
  transition: all 0.3s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-card-prominent:hover {
  background: rgba(255, 255, 255, 0.28);
  transform: translateY(-6px) scale(1.02);
  box-shadow:
    0 20px 60px 0 rgba(31, 38, 135, 0.50),
    inset 0 1px 2px rgba(255, 255, 255, 0.3);
}
```

### Pattern 3: Gradient Glass Card

**Use Case:** Premium features, pricing cards

```css
.glass-card-gradient {
  background: linear-gradient(
    135deg,
    rgba(139, 92, 246, 0.2) 0%,
    rgba(124, 58, 237, 0.1) 100%
  );
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(139, 92, 246, 0.3);
  border-radius: 18px;
  padding: 28px;
  box-shadow:
    0 10px 32px 0 rgba(139, 92, 246, 0.30),
    inset 0 1px 1px rgba(255, 255, 255, 0.15);
  position: relative;
  overflow: hidden;
}

/* Add shimmer effect */
.glass-card-gradient::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 50%;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.1),
    transparent
  );
  transition: left 0.5s;
}

.glass-card-gradient:hover::before {
  left: 100%;
}
```

### Pattern 4: Product Glass Card

**Use Case:** Product showcases, portfolio items

```css
.glass-card-product {
  background: rgba(255, 255, 255, 0.10);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 6px 24px 0 rgba(31, 38, 135, 0.28);
  transition: all 0.35s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-card-product-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.glass-card-product-body {
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
}

.glass-card-product:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 40px 0 rgba(31, 38, 135, 0.40);
}
```

### Pattern 5: Testimonial Glass Card

**Use Case:** User testimonials, reviews

```css
.glass-card-testimonial {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-left: 4px solid rgba(139, 92, 246, 0.6);
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 6px 20px 0 rgba(31, 38, 135, 0.25);
  position: relative;
}

/* Quote icon overlay */
.glass-card-testimonial::before {
  content: '"';
  position: absolute;
  top: -10px;
  left: 20px;
  font-size: 80px;
  font-weight: bold;
  color: rgba(139, 92, 246, 0.15);
  line-height: 1;
}
```

### Pattern 6: Stats Glass Card

**Use Case:** Metrics, dashboards, analytics

```css
.glass-card-stats {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 14px;
  padding: 20px;
  box-shadow: 0 4px 16px 0 rgba(31, 38, 135, 0.20);
  text-align: center;
  transition: all 0.25s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-card-stats-number {
  font-size: 36px;
  font-weight: 700;
  color: rgba(250, 248, 244, 1);
  margin-bottom: 8px;
}

.glass-card-stats-label {
  font-size: 14px;
  font-weight: 500;
  color: rgba(250, 248, 244, 0.7);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.glass-card-stats:hover {
  background: rgba(255, 255, 255, 0.14);
  transform: scale(1.05);
}
```

### Pattern 7: Notification Glass Card

**Use Case:** Alerts, notifications, toasts

```css
.glass-card-notification {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.20);
  border-radius: 12px;
  padding: 16px 20px;
  box-shadow: 0 6px 20px 0 rgba(31, 38, 135, 0.30);
  display: flex;
  align-items: center;
  gap: 12px;
  max-width: 400px;
}

/* Success variant */
.glass-card-notification.success {
  border-left: 4px solid rgba(16, 185, 129, 0.8);
  background: rgba(16, 185, 129, 0.08);
}

/* Error variant */
.glass-card-notification.error {
  border-left: 4px solid rgba(239, 68, 68, 0.8);
  background: rgba(239, 68, 68, 0.08);
}

/* Warning variant */
.glass-card-notification.warning {
  border-left: 4px solid rgba(245, 158, 11, 0.8);
  background: rgba(245, 158, 11, 0.08);
}
```

---

## Glass Navigation

### Glass Navbar

```css
.glass-navbar {
  background: rgba(17, 24, 39, 0.7);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 4px 16px 0 rgba(0, 0, 0, 0.1);

  /* Sticky positioning */
  position: sticky;
  top: 0;
  z-index: 1100;

  /* Layout */
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  height: 64px;
}

/* Navbar becomes more opaque on scroll */
.glass-navbar.scrolled {
  background: rgba(17, 24, 39, 0.9);
  box-shadow: 0 6px 24px 0 rgba(0, 0, 0, 0.2);
}
```

### Glass Sidebar

```css
.glass-sidebar {
  background: rgba(17, 24, 39, 0.6);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 2px 0 16px 0 rgba(0, 0, 0, 0.1);

  /* Layout */
  position: fixed;
  left: 0;
  top: 0;
  bottom: 0;
  width: 280px;
  padding: 24px;
  overflow-y: auto;
  z-index: 1000;
}

/* Sidebar navigation items */
.glass-sidebar-item {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 8px;
  transition: all 0.2s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-sidebar-item:hover,
.glass-sidebar-item.active {
  background: rgba(139, 92, 246, 0.15);
  border-color: rgba(139, 92, 246, 0.3);
  transform: translateX(4px);
}
```

---

## Glass Modals

### Glass Modal Overlay

```css
.glass-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  z-index: 1300;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.glass-modal {
  background: rgba(17, 24, 39, 0.85);
  backdrop-filter: blur(32px);
  -webkit-backdrop-filter: blur(32px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 20px;
  box-shadow:
    0 20px 60px 0 rgba(0, 0, 0, 0.5),
    inset 0 1px 2px rgba(255, 255, 255, 0.1);

  /* Sizing */
  max-width: 600px;
  width: 100%;
  max-height: 90vh;
  overflow: hidden;

  /* Animation */
  animation: modalFadeIn 0.3s cubic-bezier(0.25, 0.1, 0.25, 1);
}

@keyframes modalFadeIn {
  from {
    opacity: 0;
    transform: scale(0.9) translateY(-20px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.glass-modal-header {
  padding: 24px 28px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.03);
}

.glass-modal-body {
  padding: 28px;
  overflow-y: auto;
  max-height: calc(90vh - 160px);
}

.glass-modal-footer {
  padding: 20px 28px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.03);
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}
```

---

## Glass Form Inputs

### Glass Text Input

```css
.glass-input {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 10px;
  padding: 12px 16px;

  /* Typography */
  font-size: 16px;
  font-weight: 400;
  color: rgba(250, 248, 244, 1);

  /* Transitions */
  transition: all 0.2s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-input::placeholder {
  color: rgba(250, 248, 244, 0.4);
}

.glass-input:focus {
  outline: none;
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(139, 92, 246, 0.5);
  box-shadow:
    0 0 0 3px rgba(139, 92, 246, 0.15),
    0 4px 12px 0 rgba(139, 92, 246, 0.2);
}

.glass-input:hover:not(:focus) {
  background: rgba(255, 255, 255, 0.10);
  border-color: rgba(255, 255, 255, 0.20);
}
```

### Glass Textarea

```css
.glass-textarea {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 10px;
  padding: 12px 16px;

  /* Sizing */
  min-height: 120px;
  resize: vertical;

  /* Typography */
  font-size: 16px;
  font-family: inherit;
  color: rgba(250, 248, 244, 1);

  transition: all 0.2s cubic-bezier(0.25, 0.1, 0.25, 1);
}

.glass-textarea:focus {
  outline: none;
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(139, 92, 246, 0.5);
  box-shadow:
    0 0 0 3px rgba(139, 92, 246, 0.15),
    0 4px 12px 0 rgba(139, 92, 246, 0.2);
}
```

### Glass Select Dropdown

```css
.glass-select {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 10px;
  padding: 12px 40px 12px 16px;

  /* Typography */
  font-size: 16px;
  color: rgba(250, 248, 244, 1);

  /* Remove default appearance */
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;

  /* Custom arrow */
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8'%3E%3Cpath fill='rgba(250,248,244,0.6)' d='M6 8L0 0h12z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 16px center;
  background-size: 12px 8px;

  transition: all 0.2s cubic-bezier(0.25, 0.1, 0.25, 1);
  cursor: pointer;
}

.glass-select:focus {
  outline: none;
  background-color: rgba(255, 255, 255, 0.12);
  border-color: rgba(139, 92, 246, 0.5);
  box-shadow:
    0 0 0 3px rgba(139, 92, 246, 0.15),
    0 4px 12px 0 rgba(139, 92, 246, 0.2);
}
```

---

## Advanced Layering

### Multi-Layer Glass Stack

```css
/* Layer 1: Background glass */
.glass-layer-1 {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  padding: 32px;
}

/* Layer 2: Mid-layer glass (inside Layer 1) */
.glass-layer-2 {
  background: rgba(255, 255, 255, 0.10);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 16px;
  padding: 24px;
  margin-top: 16px;
}

/* Layer 3: Top glass (inside Layer 2) */
.glass-layer-3 {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 12px;
  padding: 16px;
  margin-top: 12px;
}
```

### Glass with Image Background

```html
<div class="glass-image-container">
  <img src="background.jpg" alt="Background" class="glass-bg-image" />
  <div class="glass-content">
    <h2>Content over image</h2>
    <p>Glass effect creates depth</p>
  </div>
</div>
```

```css
.glass-image-container {
  position: relative;
  overflow: hidden;
  border-radius: 20px;
}

.glass-bg-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: brightness(0.7);
}

.glass-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  /* Glass effect */
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 16px;
  padding: 32px;

  /* Centering */
  text-align: center;
  width: 80%;
  max-width: 500px;
}
```

---

## Performance Optimization

### Best Practices

1. **Limit Blur Amount**
```css
/* ❌ Too much blur - performance hit */
backdrop-filter: blur(50px);

/* ✅ Optimal blur amount */
backdrop-filter: blur(20-24px);
```

2. **Use `will-change` Sparingly**
```css
/* Only on elements that will animate */
.glass-card {
  will-change: transform, opacity;
}

/* Remove after animation */
.glass-card.animated {
  will-change: auto;
}
```

3. **Avoid Nesting Too Many Glass Layers**
```css
/* ❌ Too many nested glass layers */
.layer1 > .layer2 > .layer3 > .layer4 { }

/* ✅ Maximum 2-3 layers */
.layer1 > .layer2 { }
```

4. **Hardware Acceleration**
```css
.glass-element {
  /* Force GPU rendering */
  transform: translateZ(0);
  backface-visibility: hidden;
  perspective: 1000px;
}
```

---

## Browser Fallbacks

### Feature Detection

```css
/* Modern browsers with backdrop-filter support */
@supports (backdrop-filter: blur(24px)) or (-webkit-backdrop-filter: blur(24px)) {
  .glass-card {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
  }
}

/* Fallback for browsers without backdrop-filter */
@supports not ((backdrop-filter: blur(24px)) or (-webkit-backdrop-filter: blur(24px))) {
  .glass-card {
    /* More opaque background as fallback */
    background: rgba(255, 255, 255, 0.85);
    box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.50);
  }
}
```

### JavaScript Detection

```javascript
// Check if backdrop-filter is supported
function supportsBackdropFilter() {
  return CSS.supports('backdrop-filter', 'blur(1px)') ||
         CSS.supports('-webkit-backdrop-filter', 'blur(1px)');
}

// Apply fallback class if not supported
if (!supportsBackdropFilter()) {
  document.documentElement.classList.add('no-backdrop-filter');
}
```

```css
/* Fallback styles */
.no-backdrop-filter .glass-card {
  background: rgba(255, 255, 255, 0.90);
  box-shadow: 0 10px 40px 0 rgba(31, 38, 135, 0.60);
}
```

---

## Usage Guidelines

### When to Use Glass Effects

✅ **Good Use Cases:**
- Cards over images or gradients
- Navigation bars
- Modals and overlays
- Tooltips and popovers
- Sidebar menus
- Notification toasts

❌ **Avoid Glass Effects:**
- On plain solid backgrounds (no visual benefit)
- For large areas of text (readability issues)
- In print stylesheets
- On low-end devices (performance)

### Accessibility Considerations

```css
/* Ensure sufficient contrast */
.glass-card {
  background: rgba(255, 255, 255, 0.15); /* Adjust opacity for contrast */
}

.glass-card-text {
  color: rgba(250, 248, 244, 1); /* High contrast text */
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3); /* Improve readability */
}

/* Provide alternative for users with motion sensitivity */
@media (prefers-reduced-motion: reduce) {
  .glass-card {
    backdrop-filter: none;
    background: rgba(255, 255, 255, 0.25); /* More opaque */
  }
}
```

---

## Success Metrics

✅ **Performance:**
- Blur amount ≤ 24px
- Max 2-3 nested glass layers
- GPU acceleration enabled
- Fallbacks for unsupported browsers

✅ **Accessibility:**
- Text contrast ratio ≥ 4.5:1
- Reduced motion alternative
- Keyboard focus visible through glass

✅ **Browser Support:**
- Chrome 76+ ✅
- Safari 14+ ✅
- Firefox 103+ ✅
- Edge 79+ ✅
- Graceful degradation for older browsers ✅

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Browser Compatibility:** Modern browsers (2020+)
**Status:** Production-Ready ✅
