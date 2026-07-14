# Veleron Voice-to-Text Animation Library
**Complete Motion Design Specifications**

**Version:** 1.0
**Date:** October 15, 2025
**Status:** Production-Ready
**Framework Support:** CSS, JavaScript, React/Framer Motion

---

## Table of Contents

1. [Duration Scale](#duration-scale)
2. [Easing Functions](#easing-functions)
3. [Reusable Animation Variants](#reusable-animation-variants)
4. [Framer Motion Configuration](#framer-motion-configuration)
5. [Scroll-Triggered Animations](#scroll-triggered-animations)
6. [Hover & Interaction Patterns](#hover--interaction-patterns)
7. [Page Transitions](#page-transitions)
8. [Loading Animations](#loading-animations)
9. [Micro-Interactions](#micro-interactions)
10. [Performance Best Practices](#performance-best-practices)
11. [Implementation Examples](#implementation-examples)

---

## Duration Scale

**Base Timing Values** (from DESIGN_SYSTEM.md):

```css
--duration-instant: 50ms;     /* Micro-interactions: checkbox check, toggle switch */
--duration-fast: 150ms;       /* Hover states, focus rings, small UI changes */
--duration-normal: 250ms;     /* Default transitions, modals, dropdowns */
--duration-slow: 350ms;       /* Complex animations, staggered children */
--duration-slower: 500ms;     /* Page transitions, hero animations */
```

### Usage Guidelines

| Duration | Use Case | Examples |
|----------|----------|----------|
| **50ms** | Instant feedback | Checkbox check, button press, toggle |
| **150ms** | Quick interactions | Hover effects, focus states, tooltips |
| **250ms** | Standard UI | Modal open, dropdown expand, card flip |
| **350ms** | Complex motion | Staggered lists, slide panels, accordions |
| **500ms** | Major transitions | Page changes, hero animations, full-screen overlays |

**Performance Rule:** Keep animations under 300ms for perceived performance. Use 350ms-500ms only for significant UI changes.

---

## Easing Functions

### Standard Easing (from DESIGN_SYSTEM.md)

```css
/* Linear - Constant speed (use sparingly) */
--ease-linear: cubic-bezier(0, 0, 1, 1);

/* Ease In - Slow start, fast end (exits) */
--ease-in: cubic-bezier(0.4, 0, 1, 1);

/* Ease Out - Fast start, slow end (entrances) - MOST COMMON */
--ease-out: cubic-bezier(0, 0, 0.2, 1);

/* Ease In-Out - Slow start and end (reversible) */
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Custom Easing (Veleron Signature)

```css
/* Bounce - Playful, attention-grabbing */
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);

/* Smooth - Polished, professional (Veleron default) */
--ease-smooth: cubic-bezier(0.25, 0.1, 0.25, 1);

/* Swift - Fast, decisive (for dismissals) */
--ease-swift: cubic-bezier(0.55, 0, 0.1, 1);

/* Elastic - Springy, energetic */
--ease-elastic: cubic-bezier(0.68, -0.6, 0.32, 1.6);
```

### Easing Selection Matrix

| Scenario | Easing | Reason |
|----------|--------|--------|
| Element entering screen | `ease-out` | Fast start grabs attention |
| Element exiting screen | `ease-in` | Accelerates away naturally |
| Reversible animations | `ease-in-out` | Symmetrical feel |
| Hover effects | `ease-smooth` | Professional polish |
| Error states | `ease-bounce` | Draws attention |
| Modal dismissal | `ease-swift` | Quick, decisive |

---

## Reusable Animation Variants

### CSS Animation Library

```css
/* ===== FADE ANIMATIONS ===== */

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fadeOut {
  from {
    opacity: 1;
  }
  to {
    opacity: 0;
  }
}

.fade-in {
  animation: fadeIn var(--duration-normal) var(--ease-out) forwards;
}

.fade-out {
  animation: fadeOut var(--duration-normal) var(--ease-in) forwards;
}

/* ===== SLIDE ANIMATIONS ===== */

@keyframes slideInLeft {
  from {
    transform: translateX(-100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@keyframes slideInRight {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@keyframes slideInUp {
  from {
    transform: translateY(40px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes slideInDown {
  from {
    transform: translateY(-40px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.slide-in-left {
  animation: slideInLeft var(--duration-normal) var(--ease-out) forwards;
}

.slide-in-right {
  animation: slideInRight var(--duration-normal) var(--ease-out) forwards;
}

.slide-in-up {
  animation: slideInUp var(--duration-normal) var(--ease-out) forwards;
}

.slide-in-down {
  animation: slideInDown var(--duration-normal) var(--ease-out) forwards;
}

/* ===== SCALE ANIMATIONS ===== */

@keyframes scaleIn {
  from {
    transform: scale(0.9);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes scaleOut {
  from {
    transform: scale(1);
    opacity: 1;
  }
  to {
    transform: scale(0.9);
    opacity: 0;
  }
}

.scale-in {
  animation: scaleIn var(--duration-normal) var(--ease-out) forwards;
}

.scale-out {
  animation: scaleOut var(--duration-normal) var(--ease-in) forwards;
}

/* ===== ROTATE ANIMATIONS ===== */

@keyframes rotateIn {
  from {
    transform: rotate(-180deg) scale(0.8);
    opacity: 0;
  }
  to {
    transform: rotate(0) scale(1);
    opacity: 1;
  }
}

.rotate-in {
  animation: rotateIn var(--duration-slow) var(--ease-smooth) forwards;
}

/* ===== PULSE ANIMATION (for recording indicator) ===== */

@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.7;
    transform: scale(1.1);
  }
}

.pulse {
  animation: pulse 1.5s var(--ease-in-out) infinite;
}

/* ===== SHIMMER ANIMATION (for loading states) ===== */

@keyframes shimmer {
  0% {
    background-position: -1000px 0;
  }
  100% {
    background-position: 1000px 0;
  }
}

.shimmer {
  background: linear-gradient(
    90deg,
    var(--navy-700) 0%,
    var(--navy-600) 20%,
    var(--navy-700) 40%,
    var(--navy-700) 100%
  );
  background-size: 1000px 100%;
  animation: shimmer 2s linear infinite;
}
```

---

## Framer Motion Configuration

### Installation

```bash
npm install framer-motion
```

### Basic Setup

```jsx
import { motion } from 'framer-motion';

// Simple fade in
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.25 }}
>
  Content
</motion.div>
```

### Reusable Variants Library

```jsx
// animation-variants.js
export const fadeIn = {
  initial: { opacity: 0 },
  animate: { opacity: 1 },
  exit: { opacity: 0 },
  transition: { duration: 0.25, ease: [0, 0, 0.2, 1] }
};

export const fadeInUp = {
  initial: { opacity: 0, y: 40 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: 40 },
  transition: { duration: 0.25, ease: [0, 0, 0.2, 1] }
};

export const fadeInDown = {
  initial: { opacity: 0, y: -40 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: -40 },
  transition: { duration: 0.25, ease: [0, 0, 0.2, 1] }
};

export const slideInLeft = {
  initial: { x: '-100%', opacity: 0 },
  animate: { x: 0, opacity: 1 },
  exit: { x: '-100%', opacity: 0 },
  transition: { duration: 0.35, ease: [0, 0, 0.2, 1] }
};

export const slideInRight = {
  initial: { x: '100%', opacity: 0 },
  animate: { x: 0, opacity: 1 },
  exit: { x: '100%', opacity: 0 },
  transition: { duration: 0.35, ease: [0, 0, 0.2, 1] }
};

export const scaleIn = {
  initial: { scale: 0.9, opacity: 0 },
  animate: { scale: 1, opacity: 1 },
  exit: { scale: 0.9, opacity: 0 },
  transition: { duration: 0.25, ease: [0.25, 0.1, 0.25, 1] }
};

export const rotateIn = {
  initial: { rotate: -180, scale: 0.8, opacity: 0 },
  animate: { rotate: 0, scale: 1, opacity: 1 },
  exit: { rotate: 180, scale: 0.8, opacity: 0 },
  transition: { duration: 0.35, ease: [0.25, 0.1, 0.25, 1] }
};

// Stagger children (for lists, grids)
export const staggerContainer = {
  animate: {
    transition: {
      staggerChildren: 0.1,
      delayChildren: 0.1
    }
  }
};

export const staggerItem = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.25, ease: [0, 0, 0.2, 1] }
};
```

### Usage Example

```jsx
import { motion } from 'framer-motion';
import { fadeInUp, staggerContainer, staggerItem } from './animation-variants';

// Single element
function Card() {
  return (
    <motion.div
      initial={fadeInUp.initial}
      animate={fadeInUp.animate}
      transition={fadeInUp.transition}
      className="glass-card"
    >
      Content
    </motion.div>
  );
}

// Staggered list
function FeatureList({ features }) {
  return (
    <motion.ul
      variants={staggerContainer}
      initial="initial"
      animate="animate"
    >
      {features.map((feature, i) => (
        <motion.li
          key={i}
          variants={staggerItem}
        >
          {feature}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

---

## Scroll-Triggered Animations

### Intersection Observer API (Vanilla JS)

```javascript
// scroll-animations.js

/**
 * Initialize scroll-triggered animations
 * Uses Intersection Observer for performance
 */
function initScrollAnimations() {
  const observerOptions = {
    root: null,
    rootMargin: '0px 0px -100px 0px', // Trigger 100px before element enters viewport
    threshold: 0.1 // 10% of element visible
  };

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        // Add animation class
        entry.target.classList.add('is-visible');

        // Optional: Stop observing after animation (one-time animation)
        // observer.unobserve(entry.target);
      } else {
        // Remove class for repeating animations
        entry.target.classList.remove('is-visible');
      }
    });
  }, observerOptions);

  // Observe all elements with [data-scroll] attribute
  const animatedElements = document.querySelectorAll('[data-scroll]');
  animatedElements.forEach(el => observer.observe(el));
}

// Initialize on DOM ready
document.addEventListener('DOMContentLoaded', initScrollAnimations);
```

### CSS for Scroll Animations

```css
/* Elements start hidden */
[data-scroll] {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}

/* Visible state */
[data-scroll].is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Animation variants with data-scroll-type */
[data-scroll-type="fade"] {
  transform: none;
}

[data-scroll-type="slide-left"] {
  transform: translateX(-60px);
}

[data-scroll-type="slide-left"].is-visible {
  transform: translateX(0);
}

[data-scroll-type="slide-right"] {
  transform: translateX(60px);
}

[data-scroll-type="slide-right"].is-visible {
  transform: translateX(0);
}

[data-scroll-type="scale"] {
  opacity: 0;
  transform: scale(0.9);
}

[data-scroll-type="scale"].is-visible {
  opacity: 1;
  transform: scale(1);
}

/* Stagger delays for multiple elements */
[data-scroll-delay="1"] { transition-delay: 0.1s; }
[data-scroll-delay="2"] { transition-delay: 0.2s; }
[data-scroll-delay="3"] { transition-delay: 0.3s; }
[data-scroll-delay="4"] { transition-delay: 0.4s; }
[data-scroll-delay="5"] { transition-delay: 0.5s; }
```

### HTML Usage

```html
<!-- Fade in -->
<div data-scroll data-scroll-type="fade">
  Content fades in
</div>

<!-- Slide from left -->
<div data-scroll data-scroll-type="slide-left">
  Content slides from left
</div>

<!-- Staggered cards -->
<div class="grid">
  <div data-scroll data-scroll-type="slide-up" data-scroll-delay="1">Card 1</div>
  <div data-scroll data-scroll-type="slide-up" data-scroll-delay="2">Card 2</div>
  <div data-scroll data-scroll-type="slide-up" data-scroll-delay="3">Card 3</div>
</div>
```

### Framer Motion Scroll Animations

```jsx
import { motion, useInView } from 'framer-motion';
import { useRef } from 'react';

function ScrollReveal({ children }) {
  const ref = useRef(null);
  const isInView = useInView(ref, { once: true, margin: "-100px" });

  return (
    <motion.div
      ref={ref}
      initial={{ opacity: 0, y: 40 }}
      animate={isInView ? { opacity: 1, y: 0 } : { opacity: 0, y: 40 }}
      transition={{ duration: 0.35, ease: [0, 0, 0.2, 1] }}
    >
      {children}
    </motion.div>
  );
}

// Usage
<ScrollReveal>
  <h2>This animates on scroll</h2>
</ScrollReveal>
```

---

## Hover & Interaction Patterns

### Lift Effect (Buttons, Cards)

```css
.btn-primary,
.glass-card {
  transition: transform var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out);
}

.btn-primary:hover,
.glass-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.btn-primary:active,
.glass-card:active {
  transform: translateY(0);
  box-shadow: var(--shadow-md);
}
```

### Glow Effect (Interactive Elements)

```css
.btn-primary {
  position: relative;
  overflow: hidden;
  transition: all var(--duration-fast) var(--ease-out);
}

.btn-primary::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  transform: translate(-50%, -50%);
  transition: width var(--duration-slow) var(--ease-out),
              height var(--duration-slow) var(--ease-out);
}

.btn-primary:hover::before {
  width: 300px;
  height: 300px;
}

.btn-primary:hover {
  box-shadow: 0 0 20px var(--purple-400);
}
```

### Shake Effect (Errors, Attention)

```css
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  10%, 30%, 50%, 70%, 90% { transform: translateX(-5px); }
  20%, 40%, 60%, 80% { transform: translateX(5px); }
}

.shake {
  animation: shake 0.5s var(--ease-bounce);
}

/* Apply on error */
.input-error {
  border-color: var(--error-500);
  animation: shake 0.5s var(--ease-bounce);
}
```

### Bounce Effect (Success, Confirmation)

```css
@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-10px); }
  60% { transform: translateY(-5px); }
}

.bounce {
  animation: bounce 0.6s var(--ease-bounce);
}

/* Apply on success */
.success-icon {
  animation: bounce 0.6s var(--ease-bounce);
}
```

---

## Page Transitions

### Fade Transition (Routes)

```jsx
import { motion, AnimatePresence } from 'framer-motion';
import { useLocation } from 'react-router-dom';

function App() {
  const location = useLocation();

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        transition={{ duration: 0.25 }}
      >
        {/* Page content */}
      </motion.div>
    </AnimatePresence>
  );
}
```

### Slide Transition

```jsx
const slideVariants = {
  enter: (direction) => ({
    x: direction > 0 ? 1000 : -1000,
    opacity: 0
  }),
  center: {
    x: 0,
    opacity: 1
  },
  exit: (direction) => ({
    x: direction < 0 ? 1000 : -1000,
    opacity: 0
  })
};

function PageTransition({ children, direction = 1 }) {
  return (
    <motion.div
      custom={direction}
      variants={slideVariants}
      initial="enter"
      animate="center"
      exit="exit"
      transition={{ duration: 0.35, ease: [0, 0, 0.2, 1] }}
    >
      {children}
    </motion.div>
  );
}
```

### Scale Transition (Modals)

```jsx
const modalVariants = {
  hidden: {
    opacity: 0,
    scale: 0.9
  },
  visible: {
    opacity: 1,
    scale: 1,
    transition: {
      duration: 0.25,
      ease: [0.25, 0.1, 0.25, 1]
    }
  },
  exit: {
    opacity: 0,
    scale: 0.9,
    transition: {
      duration: 0.2,
      ease: [0.55, 0, 0.1, 1]
    }
  }
};

function Modal({ isOpen, children }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          variants={modalVariants}
          initial="hidden"
          animate="visible"
          exit="exit"
          className="modal"
        >
          {children}
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

---

## Loading Animations

### Spinner (Indeterminate)

```css
@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid var(--navy-600);
  border-top-color: var(--purple-500);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

/* Small variant */
.spinner-sm {
  width: 20px;
  height: 20px;
  border-width: 2px;
}

/* Large variant */
.spinner-lg {
  width: 60px;
  height: 60px;
  border-width: 4px;
}
```

### Skeleton Loading

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--navy-700) 25%,
    var(--navy-600) 50%,
    var(--navy-700) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 2s linear infinite;
  border-radius: var(--space-2);
}

.skeleton-text {
  height: 16px;
  margin-bottom: var(--space-2);
}

.skeleton-title {
  height: 24px;
  width: 60%;
  margin-bottom: var(--space-4);
}

.skeleton-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
}

.skeleton-card {
  height: 200px;
}
```

### Progress Bar

```css
.progress-bar {
  width: 100%;
  height: 4px;
  background: var(--navy-700);
  border-radius: 2px;
  overflow: hidden;
  position: relative;
}

/* Determinate progress */
.progress-fill {
  height: 100%;
  background: linear-gradient(
    90deg,
    var(--purple-600),
    var(--purple-400)
  );
  border-radius: 2px;
  transition: width var(--duration-normal) var(--ease-out);
}

/* Indeterminate progress */
@keyframes progress-indeterminate {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(400%);
  }
}

.progress-indeterminate {
  position: absolute;
  width: 25%;
  height: 100%;
  background: linear-gradient(
    90deg,
    var(--purple-600),
    var(--purple-400)
  );
  animation: progress-indeterminate 1.5s var(--ease-in-out) infinite;
}
```

### Pulse Loading (Recording Indicator)

```css
.recording-indicator {
  width: 12px;
  height: 12px;
  background: var(--error-500);
  border-radius: 50%;
  position: relative;
  animation: pulse 1.5s var(--ease-in-out) infinite;
}

.recording-indicator::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 100%;
  height: 100%;
  background: var(--error-500);
  border-radius: 50%;
  transform: translate(-50%, -50%);
  opacity: 0;
  animation: pulse-ring 1.5s var(--ease-out) infinite;
}

@keyframes pulse-ring {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.8;
  }
  100% {
    transform: translate(-50%, -50%) scale(2.5);
    opacity: 0;
  }
}
```

---

## Micro-Interactions

### Checkbox Check Animation

```css
.checkbox {
  width: 20px;
  height: 20px;
  border: 2px solid var(--purple-500);
  border-radius: 4px;
  position: relative;
  cursor: pointer;
  transition: background-color var(--duration-fast) var(--ease-out),
              border-color var(--duration-fast) var(--ease-out);
}

.checkbox:hover {
  border-color: var(--purple-400);
}

.checkbox-input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
}

.checkbox-input:checked + .checkbox {
  background: var(--purple-600);
  border-color: var(--purple-600);
}

.checkbox-checkmark {
  position: absolute;
  top: 2px;
  left: 6px;
  width: 6px;
  height: 10px;
  border: solid var(--cream-50);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg) scale(0);
  transition: transform var(--duration-instant) var(--ease-bounce);
}

.checkbox-input:checked ~ .checkbox-checkmark {
  transform: rotate(45deg) scale(1);
}
```

### Toggle Switch

```css
.toggle {
  width: 48px;
  height: 24px;
  background: var(--navy-600);
  border-radius: 12px;
  position: relative;
  cursor: pointer;
  transition: background-color var(--duration-fast) var(--ease-out);
}

.toggle:hover {
  background: var(--navy-500);
}

.toggle-input {
  position: absolute;
  opacity: 0;
}

.toggle-slider {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 20px;
  height: 20px;
  background: var(--cream-50);
  border-radius: 50%;
  transition: transform var(--duration-fast) var(--ease-out);
}

.toggle-input:checked + .toggle {
  background: var(--purple-600);
}

.toggle-input:checked + .toggle .toggle-slider {
  transform: translateX(24px);
}
```

### Counter Increment

```jsx
import { motion, useSpring, useTransform } from 'framer-motion';
import { useEffect } from 'react';

function AnimatedCounter({ value }) {
  const spring = useSpring(0, { stiffness: 100, damping: 30 });
  const display = useTransform(spring, (current) =>
    Math.round(current).toLocaleString()
  );

  useEffect(() => {
    spring.set(value);
  }, [spring, value]);

  return <motion.span>{display}</motion.span>;
}

// Usage
<AnimatedCounter value={1234} />
```

### Circular Progress

```css
.circular-progress {
  width: 120px;
  height: 120px;
  position: relative;
}

.circular-progress-svg {
  transform: rotate(-90deg);
}

.circular-progress-circle {
  fill: none;
  stroke: var(--navy-700);
  stroke-width: 8;
}

.circular-progress-bar {
  fill: none;
  stroke: var(--purple-500);
  stroke-width: 8;
  stroke-linecap: round;
  stroke-dasharray: 283; /* 2 * PI * r (r = 45) */
  stroke-dashoffset: 283;
  transition: stroke-dashoffset var(--duration-slow) var(--ease-out);
}

/* JavaScript to update progress */
/* progressBar.style.strokeDashoffset = 283 - (283 * percentage / 100); */

.circular-progress-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: var(--text-heading-h4);
  font-weight: var(--font-bold);
  color: var(--cream-50);
}
```

---

## Performance Best Practices

### 1. Use Transform and Opacity

```css
/* GOOD - GPU accelerated */
.animated {
  transform: translateY(20px);
  opacity: 0;
  transition: transform 0.25s, opacity 0.25s;
}

/* BAD - Causes reflow/repaint */
.animated-bad {
  top: 20px;
  visibility: hidden;
  transition: top 0.25s, visibility 0.25s;
}
```

### 2. Use will-change for Complex Animations

```css
.complex-animation {
  /* Hint to browser to optimize for transform */
  will-change: transform, opacity;
}

/* Remove will-change after animation completes */
.complex-animation.animation-done {
  will-change: auto;
}
```

**Warning:** Don't overuse `will-change`. Apply only to actively animating elements.

### 3. GPU Acceleration

```css
/* Force GPU layer creation */
.gpu-accelerated {
  transform: translateZ(0);
  /* or */
  transform: translate3d(0, 0, 0);
}
```

### 4. Reduce Animation Complexity on Mobile

```css
/* Full animation on desktop */
@media (min-width: 1024px) {
  .feature-card {
    transition: transform 0.35s, box-shadow 0.35s, background 0.35s;
  }

  .feature-card:hover {
    transform: translateY(-8px) rotateX(5deg);
    box-shadow: var(--shadow-2xl);
  }
}

/* Simplified on mobile */
@media (max-width: 1023px) {
  .feature-card {
    transition: transform 0.2s;
  }

  .feature-card:active {
    transform: scale(0.98);
  }
}
```

### 5. Respect prefers-reduced-motion

```css
/* Disable animations for users who prefer reduced motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 6. Debounce Scroll Events

```javascript
// Use Intersection Observer instead of scroll event listeners
// BAD
window.addEventListener('scroll', () => {
  // Fires constantly, expensive
});

// GOOD
const observer = new IntersectionObserver((entries) => {
  // Only fires when elements enter/exit viewport
});
```

### 7. Avoid Animating Expensive Properties

| Property | Performance | Notes |
|----------|-------------|-------|
| `transform` | Excellent | GPU accelerated |
| `opacity` | Excellent | GPU accelerated |
| `width`, `height` | Poor | Causes reflow |
| `margin`, `padding` | Poor | Causes reflow |
| `color` | Good | Repaint only |
| `box-shadow` | Moderate | Can be GPU accelerated |

---

## Implementation Examples

### Example 1: Animated Modal

```jsx
import { motion, AnimatePresence } from 'framer-motion';

const backdropVariants = {
  hidden: { opacity: 0 },
  visible: { opacity: 1 }
};

const modalVariants = {
  hidden: {
    opacity: 0,
    scale: 0.9,
    y: 20
  },
  visible: {
    opacity: 1,
    scale: 1,
    y: 0,
    transition: {
      type: 'spring',
      stiffness: 300,
      damping: 30
    }
  },
  exit: {
    opacity: 0,
    scale: 0.9,
    y: 20,
    transition: {
      duration: 0.2
    }
  }
};

function Modal({ isOpen, onClose, children }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <>
          {/* Backdrop */}
          <motion.div
            className="modal-backdrop"
            variants={backdropVariants}
            initial="hidden"
            animate="visible"
            exit="hidden"
            onClick={onClose}
          />

          {/* Modal */}
          <motion.div
            className="modal"
            variants={modalVariants}
            initial="hidden"
            animate="visible"
            exit="exit"
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}
```

### Example 2: Staggered Feature Cards

```jsx
import { motion } from 'framer-motion';

const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1,
      delayChildren: 0.2
    }
  }
};

const cardVariants = {
  hidden: {
    opacity: 0,
    y: 40
  },
  visible: {
    opacity: 1,
    y: 0,
    transition: {
      duration: 0.35,
      ease: [0, 0, 0.2, 1]
    }
  }
};

function FeatureGrid({ features }) {
  return (
    <motion.div
      className="feature-grid"
      variants={containerVariants}
      initial="hidden"
      animate="visible"
    >
      {features.map((feature, i) => (
        <motion.div
          key={i}
          className="feature-card glass-card"
          variants={cardVariants}
          whileHover={{
            y: -8,
            transition: { duration: 0.15 }
          }}
        >
          <h3>{feature.title}</h3>
          <p>{feature.description}</p>
        </motion.div>
      ))}
    </motion.div>
  );
}
```

### Example 3: Recording Button with Pulse

```css
.record-button {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: var(--error-500);
  border: 4px solid var(--cream-50);
  cursor: pointer;
  position: relative;
  transition: transform var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out);
}

.record-button:hover {
  transform: scale(1.05);
  box-shadow: 0 0 30px var(--error-500);
}

.record-button.recording {
  animation: pulse 1.5s var(--ease-in-out) infinite;
}

.record-button.recording::before {
  content: '';
  position: absolute;
  top: -4px;
  left: -4px;
  right: -4px;
  bottom: -4px;
  border-radius: 50%;
  border: 2px solid var(--error-500);
  animation: pulse-ring 1.5s var(--ease-out) infinite;
}
```

---

## Success Criteria

### Performance Metrics
- All animations complete in under 300ms (standard interactions)
- Page transitions under 500ms
- 60fps maintained during animations
- No janky scrolling or layout shifts

### Accessibility
- Respect `prefers-reduced-motion`
- Animations don't interfere with screen readers
- Focus states remain visible during transitions
- Keyboard navigation works during animations

### User Experience
- Animations feel natural and purposeful
- No unnecessary motion
- Loading states provide clear feedback
- Error animations grab attention without being jarring

---

## Cross-References

- See [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) for duration and easing tokens
- See [COMPONENT_LIBRARY.md](./COMPONENT_LIBRARY.md) for component-specific animations
- See [ACCESSIBILITY_CHECKLIST.md](./ACCESSIBILITY_CHECKLIST.md) for motion accessibility
- See [MOBILE_OPTIMIZATION.md](./MOBILE_OPTIMIZATION.md) for mobile-specific animation considerations

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Maintained by:** Veleron Design Team
**Status:** Production-Ready
