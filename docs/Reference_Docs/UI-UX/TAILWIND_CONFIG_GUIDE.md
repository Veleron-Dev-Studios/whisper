# Veleron Voice-to-Text Tailwind Configuration Guide
**Complete Tailwind CSS Implementation with Design System Integration**

**Version:** 1.0
**Date:** October 15, 2025
**Status:** Production-Ready
**Tailwind Version:** 3.4.0+

---

## Table of Contents

1. [Installation & Setup](#installation--setup)
2. [Complete tailwind.config.js](#complete-tailwindconfigjs)
3. [CSS Variables Configuration](#css-variables-configuration)
4. [Plugin Configuration](#plugin-configuration)
5. [Safelist Configuration](#safelist-configuration)
6. [Common Utility Patterns](#common-utility-patterns)
7. [Performance Optimization](#performance-optimization)
8. [Implementation Examples](#implementation-examples)

---

## Installation & Setup

### 1. Install Tailwind CSS

```bash
npm install -D tailwindcss@latest postcss autoprefixer
npx tailwindcss init -p
```

### 2. Install Required Plugins

```bash
npm install -D @tailwindcss/forms @tailwindcss/typography @tailwindcss/aspect-ratio
```

### 3. Directory Structure

```
project/
├── src/
│   ├── styles/
│   │   ├── tailwind.css       # Tailwind directives
│   │   ├── design-tokens.css  # CSS variables
│   │   └── components.css     # Custom components
│   └── ...
├── tailwind.config.js
└── postcss.config.js
```

---

## Complete tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './src/**/*.{html,js,jsx,ts,tsx,vue,svelte}',
    './public/**/*.html',
    './components/**/*.{js,jsx,ts,tsx}',
    './pages/**/*.{js,jsx,ts,tsx}',
  ],

  darkMode: 'class', // or 'media'

  theme: {
    extend: {
      // =========================
      // COLOR PALETTE
      // =========================
      colors: {
        // Navy (Primary Background & Text)
        navy: {
          950: '#0a0e1a',
          900: '#111827',
          800: '#1f2937',
          700: '#374151',
          600: '#4b5563',
        },

        // Cream (Primary Text & UI Elements)
        cream: {
          50: '#fdfcfa',
          100: '#faf8f4',
          200: '#f5f1ea',
          300: '#ede7da',
        },

        // Purple (Accent & CTAs)
        purple: {
          300: '#c4b5fd',
          400: '#a78bfa',
          500: '#8b5cf6',
          600: '#7c3aed',
          700: '#6d28d9',
          800: '#5b21b6',
        },

        // Semantic Colors
        success: {
          100: '#d1fae5',
          500: '#10b981',
          600: '#059669',
          700: '#047857',
        },
        warning: {
          100: '#fef3c7',
          500: '#f59e0b',
          600: '#d97706',
          700: '#b45309',
        },
        error: {
          100: '#fee2e2',
          500: '#ef4444',
          600: '#dc2626',
          700: '#b91c1c',
        },
        info: {
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
        },
      },

      // =========================
      // TYPOGRAPHY
      // =========================
      fontFamily: {
        primary: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'sans-serif'],
        mono: ['JetBrains Mono', 'Fira Code', 'Courier New', 'monospace'],
        system: ['-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
      },

      fontSize: {
        // Display sizes
        'display-2xl': ['72px', { lineHeight: '80px', fontWeight: '700' }],
        'display-xl': ['60px', { lineHeight: '68px', fontWeight: '700' }],
        'display-lg': ['48px', { lineHeight: '56px', fontWeight: '700' }],
        'display-md': ['36px', { lineHeight: '44px', fontWeight: '600' }],
        'display-sm': ['30px', { lineHeight: '38px', fontWeight: '600' }],

        // Heading sizes (h1-h6)
        'h1': ['48px', { lineHeight: '56px', fontWeight: '700' }],
        'h2': ['36px', { lineHeight: '44px', fontWeight: '600' }],
        'h3': ['30px', { lineHeight: '38px', fontWeight: '600' }],
        'h4': ['24px', { lineHeight: '32px', fontWeight: '600' }],
        'h5': ['20px', { lineHeight: '28px', fontWeight: '600' }],
        'h6': ['18px', { lineHeight: '26px', fontWeight: '600' }],

        // Body text
        'body-xl': ['20px', { lineHeight: '32px', fontWeight: '400' }],
        'body-lg': ['18px', { lineHeight: '28px', fontWeight: '400' }],
        'body-md': ['16px', { lineHeight: '24px', fontWeight: '400' }],
        'body-sm': ['14px', { lineHeight: '20px', fontWeight: '400' }],
        'body-xs': ['12px', { lineHeight: '16px', fontWeight: '400' }],

        // Caption text
        'caption-md': ['14px', { lineHeight: '20px', fontWeight: '500' }],
        'caption-sm': ['12px', { lineHeight: '16px', fontWeight: '500' }],
        'caption-xs': ['11px', { lineHeight: '14px', fontWeight: '500' }],
      },

      fontWeight: {
        light: '300',
        regular: '400',
        medium: '500',
        semibold: '600',
        bold: '700',
      },

      letterSpacing: {
        tighter: '-0.05em',
        tight: '-0.025em',
        normal: '0',
        wide: '0.025em',
        wider: '0.05em',
        widest: '0.1em',
      },

      // =========================
      // SPACING SYSTEM (4px base)
      // =========================
      spacing: {
        '0': '0px',
        '1': '4px',
        '2': '8px',
        '3': '12px',
        '4': '16px',
        '5': '20px',
        '6': '24px',
        '8': '32px',
        '10': '40px',
        '12': '48px',
        '16': '64px',
        '20': '80px',
        '24': '96px',
        '32': '128px',
      },

      // =========================
      // SHADOWS & ELEVATION
      // =========================
      boxShadow: {
        'xs': '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
        'sm': '0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px -1px rgba(0, 0, 0, 0.1)',
        'md': '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.1)',
        'lg': '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1)',
        'xl': '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1)',
        '2xl': '0 25px 50px -12px rgba(0, 0, 0, 0.25)',
        'glass': '0 8px 32px 0 rgba(31, 38, 135, 0.37)',
        'glass-inset': 'inset 0 1px 1px rgba(255, 255, 255, 0.1)',
        'none': 'none',
      },

      // =========================
      // ANIMATION & TRANSITIONS
      // =========================
      transitionDuration: {
        'instant': '50ms',
        'fast': '150ms',
        'normal': '250ms',
        'slow': '350ms',
        'slower': '500ms',
      },

      transitionTimingFunction: {
        'linear': 'cubic-bezier(0, 0, 1, 1)',
        'in': 'cubic-bezier(0.4, 0, 1, 1)',
        'out': 'cubic-bezier(0, 0, 0.2, 1)',
        'in-out': 'cubic-bezier(0.4, 0, 0.2, 1)',
        'bounce': 'cubic-bezier(0.68, -0.55, 0.265, 1.55)',
        'smooth': 'cubic-bezier(0.25, 0.1, 0.25, 1)',
        'swift': 'cubic-bezier(0.55, 0, 0.1, 1)',
      },

      animation: {
        'spin': 'spin 0.8s linear infinite',
        'ping': 'ping 1s cubic-bezier(0, 0, 0.2, 1) infinite',
        'pulse': 'pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite',
        'bounce': 'bounce 1s infinite',
        'fade-in': 'fadeIn 0.25s ease-out',
        'fade-out': 'fadeOut 0.25s ease-in',
        'slide-up': 'slideUp 0.25s ease-out',
        'slide-down': 'slideDown 0.25s ease-out',
        'scale-in': 'scaleIn 0.25s ease-out',
        'skeleton': 'skeleton 1.5s ease-in-out infinite',
      },

      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        fadeOut: {
          '0%': { opacity: '1' },
          '100%': { opacity: '0' },
        },
        slideUp: {
          '0%': { opacity: '0', transform: 'translateY(16px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        slideDown: {
          '0%': { opacity: '0', transform: 'translateY(-16px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        scaleIn: {
          '0%': { opacity: '0', transform: 'scale(0.95)' },
          '100%': { opacity: '1', transform: 'scale(1)' },
        },
        skeleton: {
          '0%': { backgroundPosition: '200% 0' },
          '100%': { backgroundPosition: '-200% 0' },
        },
      },

      // =========================
      // BREAKPOINTS
      // =========================
      screens: {
        'xs': '375px',
        'sm': '640px',
        'md': '768px',
        'lg': '1024px',
        'xl': '1280px',
        '2xl': '1536px',
      },

      // =========================
      // Z-INDEX SCALE
      // =========================
      zIndex: {
        '0': '0',
        '10': '10',
        '20': '20',
        '30': '30',
        '40': '40',
        '50': '50',
        'dropdown': '1000',
        'sticky': '1100',
        'fixed': '1200',
        'modal-backdrop': '1300',
        'modal': '1400',
        'popover': '1500',
        'toast': '1600',
        'tooltip': '1700',
      },

      // =========================
      // BORDER RADIUS
      // =========================
      borderRadius: {
        'none': '0',
        'sm': '4px',
        'DEFAULT': '8px',
        'md': '12px',
        'lg': '16px',
        'xl': '20px',
        '2xl': '24px',
        'full': '9999px',
      },

      // =========================
      // BACKDROP BLUR
      // =========================
      backdropBlur: {
        'xs': '4px',
        'sm': '8px',
        'DEFAULT': '16px',
        'md': '24px',
        'lg': '32px',
        'xl': '40px',
      },

      // =========================
      // MAX WIDTH
      // =========================
      maxWidth: {
        'xs': '375px',
        'sm': '640px',
        'md': '768px',
        'lg': '1024px',
        'xl': '1280px',
        '2xl': '1536px',
        'prose': '65ch',
      },

      // =========================
      // MIN HEIGHT
      // =========================
      minHeight: {
        'touch': '44px',  // WCAG minimum touch target
        'touch-ideal': '48px',
        'screen-1/2': '50vh',
        'screen-3/4': '75vh',
      },

      // =========================
      // GLASSMORPHISM
      // =========================
      backgroundImage: {
        'glass-gradient': 'linear-gradient(135deg, rgba(255, 255, 255, 0.1) 0%, rgba(255, 255, 255, 0.05) 100%)',
        'navy-gradient': 'linear-gradient(135deg, #1f2937 0%, #111827 100%)',
        'purple-gradient': 'linear-gradient(135deg, #8b5cf6 0%, #6d28d9 100%)',
      },

      // =========================
      // ASPECT RATIOS
      // =========================
      aspectRatio: {
        'video': '16 / 9',
        'square': '1 / 1',
        'portrait': '3 / 4',
        'landscape': '4 / 3',
      },
    },
  },

  // =========================
  // PLUGINS
  // =========================
  plugins: [
    require('@tailwindcss/forms')({
      strategy: 'class', // Use .form-input, .form-select, etc.
    }),
    require('@tailwindcss/typography'),
    require('@tailwindcss/aspect-ratio'),

    // Custom plugin for glassmorphism utilities
    function({ addUtilities }) {
      const newUtilities = {
        '.glass': {
          'background': 'rgba(255, 255, 255, 0.20)',
          'backdrop-filter': 'blur(24px)',
          '-webkit-backdrop-filter': 'blur(24px)',
          'border': '1px solid rgba(255, 255, 255, 0.10)',
        },
        '.glass-dark': {
          'background': 'rgba(17, 24, 39, 0.60)',
          'backdrop-filter': 'blur(24px)',
          '-webkit-backdrop-filter': 'blur(24px)',
          'border': '1px solid rgba(255, 255, 255, 0.10)',
        },
        '.glass-hover': {
          'background': 'rgba(255, 255, 255, 0.30)',
        },
      }

      addUtilities(newUtilities, ['responsive', 'hover'])
    },

    // Custom plugin for focus styles
    function({ addUtilities }) {
      const newUtilities = {
        '.focus-ring': {
          'outline': '3px solid #a78bfa',
          'outline-offset': '2px',
        },
        '.focus-ring-inset': {
          'outline': '3px solid #a78bfa',
          'outline-offset': '-2px',
        },
      }

      addUtilities(newUtilities)
    },

    // Custom plugin for touch targets
    function({ addUtilities }) {
      const newUtilities = {
        '.touch-target': {
          'min-width': '44px',
          'min-height': '44px',
        },
        '.touch-target-ideal': {
          'min-width': '48px',
          'min-height': '48px',
        },
      }

      addUtilities(newUtilities)
    },
  ],

  // =========================
  // SAFELIST
  // =========================
  safelist: [
    // Ensure dynamic classes are never purged
    {
      pattern: /^(bg|text|border)-(navy|cream|purple|success|warning|error|info)-(50|100|200|300|400|500|600|700|800|900|950)$/,
    },
    {
      pattern: /^(w|h)-(0|1|2|3|4|5|6|8|10|12|16|20|24|32)$/,
    },
    {
      pattern: /^(p|m|gap)-(0|1|2|3|4|5|6|8|10|12|16|20|24|32)$/,
    },
    'glass',
    'glass-dark',
    'glass-hover',
    'focus-ring',
    'touch-target',
    'touch-target-ideal',
  ],
}
```

---

## CSS Variables Configuration

### src/styles/design-tokens.css

```css
@layer base {
  :root {
    /* =========================
     * COLORS
     * ========================= */

    /* Navy */
    --navy-950: 10 14 26;      /* #0a0e1a */
    --navy-900: 17 24 39;      /* #111827 */
    --navy-800: 31 41 55;      /* #1f2937 */
    --navy-700: 55 65 81;      /* #374151 */
    --navy-600: 75 85 99;      /* #4b5563 */

    /* Cream */
    --cream-50: 253 252 250;   /* #fdfcfa */
    --cream-100: 250 248 244;  /* #faf8f4 */
    --cream-200: 245 241 234;  /* #f5f1ea */
    --cream-300: 237 231 218;  /* #ede7da */

    /* Purple */
    --purple-300: 196 181 253; /* #c4b5fd */
    --purple-400: 167 139 250; /* #a78bfa */
    --purple-500: 139 92 246;  /* #8b5cf6 */
    --purple-600: 124 58 237;  /* #7c3aed */
    --purple-700: 109 40 217;  /* #6d28d9*/
    --purple-800: 91 33 182;   /* #5b21b6 */

    /* Semantic Colors */
    --success-500: 16 185 129;
    --success-600: 5 150 105;
    --success-700: 4 120 87;

    --warning-500: 245 158 11;
    --warning-600: 217 119 6;
    --warning-700: 180 83 9;

    --error-500: 239 68 68;
    --error-600: 220 38 38;
    --error-700: 185 28 28;

    --info-500: 59 130 246;
    --info-600: 37 99 235;
    --info-700: 29 78 216;

    /* =========================
     * SPACING
     * ========================= */
    --space-0: 0px;
    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-5: 20px;
    --space-6: 24px;
    --space-8: 32px;
    --space-10: 40px;
    --space-12: 48px;
    --space-16: 64px;
    --space-20: 80px;
    --space-24: 96px;
    --space-32: 128px;

    /* =========================
     * ANIMATION
     * ========================= */
    --duration-instant: 50ms;
    --duration-fast: 150ms;
    --duration-normal: 250ms;
    --duration-slow: 350ms;
    --duration-slower: 500ms;

    --ease-linear: cubic-bezier(0, 0, 1, 1);
    --ease-in: cubic-bezier(0.4, 0, 1, 1);
    --ease-out: cubic-bezier(0, 0, 0.2, 1);
    --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
    --ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
    --ease-smooth: cubic-bezier(0.25, 0.1, 0.25, 1);

    /* =========================
     * ACCESSIBILITY
     * ========================= */
    --focus-ring-width: 3px;
    --focus-ring-offset: 2px;
    --touch-target-min: 44px;
    --touch-target-ideal: 48px;
  }

  /* Dark mode overrides (if needed) */
  .dark {
    /* Adjust colors for dark mode if necessary */
  }
}
```

### src/styles/tailwind.css

```css
@import 'design-tokens.css';

@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  /* Global base styles */
  * {
    @apply border-navy-700;
  }

  html {
    @apply antialiased;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  body {
    @apply bg-navy-900 text-cream-50 font-primary;
  }

  /* Focus styles for accessibility */
  *:focus-visible {
    @apply outline-none ring-3 ring-purple-400 ring-offset-2 ring-offset-navy-900;
  }

  /* Remove default focus outline for mouse users */
  *:focus:not(:focus-visible) {
    @apply outline-none;
  }
}

@layer components {
  /* Import custom component styles */
  /* These would be defined in COMPONENT_LIBRARY.md */
}

@layer utilities {
  /* Custom utility classes */
  .scrollbar-thin {
    scrollbar-width: thin;
    scrollbar-color: rgb(var(--purple-600)) rgb(var(--navy-800));
  }

  .scrollbar-thin::-webkit-scrollbar {
    width: 8px;
    height: 8px;
  }

  .scrollbar-thin::-webkit-scrollbar-track {
    @apply bg-navy-800;
  }

  .scrollbar-thin::-webkit-scrollbar-thumb {
    @apply bg-purple-600 rounded-full;
  }

  .scrollbar-thin::-webkit-scrollbar-thumb:hover {
    @apply bg-purple-700;
  }
}
```

---

## Plugin Configuration

### @tailwindcss/forms

The forms plugin provides better default styling for form elements.

**Usage:**
```html
<!-- Apply form classes manually -->
<input type="text" class="form-input rounded-lg border-navy-600 bg-navy-800 text-cream-50">

<select class="form-select rounded-lg border-navy-600 bg-navy-800 text-cream-50">
  <option>Option 1</option>
</select>

<textarea class="form-textarea rounded-lg border-navy-600 bg-navy-800 text-cream-50"></textarea>

<input type="checkbox" class="form-checkbox rounded text-purple-600">
<input type="radio" class="form-radio text-purple-600">
```

### @tailwindcss/typography

The typography plugin provides beautiful typographic defaults for prose content.

**Usage:**
```html
<article class="prose prose-invert lg:prose-xl max-w-none">
  <h1>Welcome to Veleron Voice</h1>
  <p>This content will have beautiful typography automatically applied.</p>
</article>
```

**Customization:**
```javascript
// In tailwind.config.js
typography: (theme) => ({
  DEFAULT: {
    css: {
      color: theme('colors.cream.100'),
      a: {
        color: theme('colors.purple.400'),
        '&:hover': {
          color: theme('colors.purple.500'),
        },
      },
      h1: {
        color: theme('colors.cream.50'),
      },
      h2: {
        color: theme('colors.cream.50'),
      },
      code: {
        color: theme('colors.purple.400'),
      },
    },
  },
}),
```

---

## Safelist Configuration

Use safelist to prevent Tailwind from purging dynamically-generated classes.

### When to Use Safelist

1. **Dynamic class names** (e.g., `bg-${color}-500`)
2. **Third-party content** (CMS, Markdown)
3. **Conditional styling** from JavaScript

### Examples

```javascript
// Safelist specific patterns
safelist: [
  // All color variants
  {
    pattern: /^(bg|text|border)-(navy|cream|purple)-(50|100|200|300|400|500|600|700|800|900)$/,
  },

  // All spacing values
  {
    pattern: /^(p|m|gap)-(0|1|2|3|4|5|6|8|10|12|16|20|24|32)$/,
  },

  // Specific utility classes
  'glass',
  'glass-dark',
  'focus-ring',
  'touch-target',

  // Dynamic text sizes
  'text-h1',
  'text-h2',
  'text-h3',
  'text-h4',
  'text-h5',
  'text-h6',
]
```

---

## Common Utility Patterns

### 1. Glass Card Pattern

```html
<div class="glass rounded-lg p-8 shadow-glass hover:glass-hover transition-all duration-normal">
  <!-- Content -->
</div>

<!-- Alternative with Tailwind utilities -->
<div class="bg-white/20 backdrop-blur-md rounded-lg p-8 border border-white/10 shadow-glass">
  <!-- Content -->
</div>
```

### 2. Button Pattern

```html
<!-- Primary Button -->
<button class="
  bg-purple-600 hover:bg-purple-700 active:bg-purple-800
  text-cream-50 font-semibold tracking-wider
  px-6 py-3 rounded-lg
  shadow-md hover:shadow-lg
  transition-all duration-fast
  touch-target
  focus-ring
">
  Start Recording
</button>

<!-- Secondary Button -->
<button class="
  bg-transparent hover:bg-purple-600
  text-cream-50 font-semibold
  px-6 py-3 rounded-lg
  border-2 border-purple-600
  transition-all duration-fast
  touch-target
  focus-ring
">
  Cancel
</button>

<!-- Ghost Button -->
<button class="
  bg-transparent hover:bg-white/10
  text-cream-100 hover:text-cream-50
  px-4 py-3 rounded-md
  transition-all duration-fast
  touch-target
">
  View Logs
</button>
```

### 3. Card Pattern

```html
<!-- Glass Card -->
<div class="
  glass rounded-lg p-8
  shadow-glass hover:shadow-glass hover:shadow-lg
  transition-all duration-normal
  hover:-translate-y-1
">
  <h3 class="text-h4 text-cream-50 mb-4">Card Title</h3>
  <p class="text-body-md text-cream-100 leading-relaxed">Card content goes here.</p>
</div>

<!-- Solid Card -->
<div class="
  bg-navy-800 rounded-lg p-8
  border border-navy-700
  shadow-md hover:shadow-lg
  hover:border-purple-600
  transition-all duration-normal
  hover:-translate-y-2
">
  <h3 class="text-h5 text-cream-50 mb-3">Feature Title</h3>
  <p class="text-body-sm text-cream-100">Feature description.</p>
</div>
```

### 4. Input Pattern

```html
<!-- Text Input -->
<div class="space-y-2">
  <label for="name" class="block text-body-md font-medium text-cream-50">
    Name
  </label>
  <input
    type="text"
    id="name"
    class="
      form-input
      w-full px-4 py-3
      bg-navy-800 text-cream-50
      border-2 border-navy-600
      rounded-lg
      focus:border-purple-600 focus:ring-3 focus:ring-purple-400/20
      transition-all duration-fast
      touch-target
    "
    placeholder="Enter your name"
  >
</div>

<!-- Select Dropdown -->
<select class="
  form-select
  w-full px-4 py-3
  bg-navy-800 text-cream-50
  border-2 border-navy-600
  rounded-lg
  focus:border-purple-600
  transition-all duration-fast
  touch-target
">
  <option>Option 1</option>
  <option>Option 2</option>
</select>
```

### 5. Modal Pattern

```html
<!-- Modal Overlay -->
<div class="
  fixed inset-0 z-modal-backdrop
  bg-navy-950/75 backdrop-blur-sm
  flex items-center justify-center p-6
  animate-fade-in
">
  <!-- Modal Content -->
  <div class="
    bg-navy-900 border border-navy-700 rounded-lg
    shadow-2xl
    max-w-lg w-full max-h-[90vh]
    flex flex-col
    z-modal
    animate-scale-in
  ">
    <!-- Header -->
    <div class="flex items-center justify-between p-6 border-b border-navy-700">
      <h2 class="text-h4 text-cream-50">Modal Title</h2>
      <button class="
        w-10 h-10 rounded-md
        text-cream-100 hover:text-cream-50
        hover:bg-white/10
        transition-all duration-fast
      ">
        ✕
      </button>
    </div>

    <!-- Body -->
    <div class="p-6 overflow-y-auto flex-1">
      <p class="text-body-md text-cream-100 leading-relaxed">
        Modal content goes here...
      </p>
    </div>

    <!-- Footer -->
    <div class="flex justify-end gap-3 p-6 border-t border-navy-700">
      <button class="btn-secondary">Cancel</button>
      <button class="btn-primary">Confirm</button>
    </div>
  </div>
</div>
```

### 6. Badge Pattern

```html
<!-- Success Badge -->
<span class="
  inline-flex items-center gap-2
  px-3 py-1
  bg-success-500/15 text-success-500
  border border-success-600
  rounded-full
  text-caption-sm font-semibold uppercase tracking-wide
">
  <span class="w-2 h-2 bg-success-500 rounded-full"></span>
  Recording
</span>

<!-- Error Badge -->
<span class="
  inline-flex items-center gap-2
  px-3 py-1
  bg-error-500/15 text-error-500
  border border-error-600
  rounded-full
  text-caption-sm font-semibold uppercase tracking-wide
">
  Error
</span>
```

### 7. Loading Spinner Pattern

```html
<!-- Spinner -->
<div class="
  w-10 h-10
  border-4 border-navy-700 border-t-purple-600
  rounded-full
  animate-spin
"></div>

<!-- Button with Spinner -->
<button class="btn-primary" disabled>
  <span class="w-5 h-5 border-2 border-cream-50 border-t-transparent rounded-full animate-spin"></span>
  <span>Loading...</span>
</button>
```

---

## Performance Optimization

### 1. Content Configuration

```javascript
// Only scan files that actually contain Tailwind classes
content: [
  './src/**/*.{html,js,jsx,ts,tsx,vue,svelte}',
  './components/**/*.{js,jsx,ts,tsx}',
  './pages/**/*.{js,jsx,ts,tsx}',
  // Don't scan:
  // - node_modules (unless specific packages use Tailwind)
  // - Build output directories
  // - Test files (unless they render components)
],
```

### 2. Purge Unused Styles

```javascript
// Automatic in Tailwind 3.x when NODE_ENV=production
// Ensure production build removes unused CSS

// Build command
// "build": "NODE_ENV=production tailwindcss -i ./src/styles/tailwind.css -o ./dist/styles.css --minify"
```

### 3. JIT Mode (Enabled by Default)

Tailwind 3.x uses JIT (Just-In-Time) mode by default, generating styles on-demand.

**Benefits:**
- Faster build times
- Smaller development builds
- All variants enabled by default
- Generate arbitrary values on-the-fly

### 4. Optimize for Production

```javascript
// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
    ...(process.env.NODE_ENV === 'production' ? {
      cssnano: {
        preset: ['default', {
          discardComments: { removeAll: true },
        }],
      },
    } : {}),
  },
}
```

### 5. Code Splitting

```javascript
// Split Tailwind into base, components, utilities
// tailwind-base.css (load first)
@tailwind base;

// tailwind-components.css (load for component pages)
@tailwind components;

// tailwind-utilities.css (load on-demand)
@tailwind utilities;
```

### 6. Minimize Custom CSS

```css
/* BAD: Custom CSS that could use Tailwind */
.my-button {
  background-color: #7c3aed;
  padding: 12px 24px;
  border-radius: 8px;
}

/* GOOD: Use Tailwind utilities */
<button class="bg-purple-600 px-6 py-3 rounded-lg">
```

---

## Implementation Examples

### Example 1: Hero Section

```html
<section class="
  relative overflow-hidden
  bg-gradient-to-br from-navy-800 to-navy-900
  py-24 md:py-32
">
  <!-- Background Glass Effect -->
  <div class="absolute inset-0 glass opacity-30"></div>

  <!-- Content -->
  <div class="relative max-w-7xl mx-auto px-6">
    <div class="text-center space-y-8">
      <!-- Heading -->
      <h1 class="
        text-display-lg md:text-display-xl
        text-cream-50 font-bold
        tracking-tighter
        animate-fade-in
      ">
        Voice-to-Text Made Simple
      </h1>

      <!-- Subheading -->
      <p class="
        text-body-xl text-cream-100
        max-w-2xl mx-auto
        leading-relaxed
      ">
        Transform your voice into text with AI-powered transcription.
        Fast, accurate, and completely offline.
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <button class="btn-primary btn-lg">
          Download Now
        </button>
        <button class="btn-secondary btn-lg">
          View Features
        </button>
      </div>
    </div>
  </div>
</section>
```

### Example 2: Feature Grid

```html
<section class="py-20 px-6">
  <div class="max-w-7xl mx-auto">
    <!-- Grid -->
    <div class="
      grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3
      gap-8
    ">
      <!-- Feature Card -->
      <div class="card-feature group">
        <div class="
          w-12 h-12 rounded-xl
          bg-purple-600 text-cream-50
          flex items-center justify-center
          text-2xl
          group-hover:scale-110
          transition-transform duration-normal
        ">
          🎤
        </div>

        <h3 class="text-h5 text-cream-50">
          Real-Time Recording
        </h3>

        <p class="text-body-md text-cream-100 leading-relaxed">
          Capture your voice with high-quality audio recording and automatic device detection.
        </p>
      </div>

      <!-- Repeat for other features -->
    </div>
  </div>
</section>
```

### Example 3: Form Layout

```html
<form class="max-w-lg mx-auto space-y-6">
  <!-- Name Input -->
  <div class="space-y-2">
    <label for="name" class="block text-body-md font-medium text-cream-50">
      Full Name <span class="text-error-500">*</span>
    </label>
    <input
      type="text"
      id="name"
      class="form-input w-full"
      required
    >
  </div>

  <!-- Email Input -->
  <div class="space-y-2">
    <label for="email" class="block text-body-md font-medium text-cream-50">
      Email Address <span class="text-error-500">*</span>
    </label>
    <input
      type="email"
      id="email"
      class="form-input w-full"
      required
    >
  </div>

  <!-- Message Textarea -->
  <div class="space-y-2">
    <label for="message" class="block text-body-md font-medium text-cream-50">
      Message
    </label>
    <textarea
      id="message"
      rows="5"
      class="form-textarea w-full"
    ></textarea>
  </div>

  <!-- Checkbox -->
  <label class="flex items-start gap-3">
    <input type="checkbox" class="form-checkbox mt-1">
    <span class="text-body-sm text-cream-100">
      I agree to the terms and conditions
    </span>
  </label>

  <!-- Submit Button -->
  <button type="submit" class="btn-primary w-full">
    Send Message
  </button>
</form>
```

---

## Success Criteria

### Development ✅
- [ ] Tailwind config matches DESIGN_SYSTEM.md tokens exactly
- [ ] All colors use RGB format for opacity support
- [ ] Custom plugins implemented and tested
- [ ] Safelist configured for dynamic classes
- [ ] Content paths correctly configured
- [ ] Production build generates minimal CSS (< 50KB gzipped)

### Accessibility ✅
- [ ] Focus ring utilities implemented
- [ ] Touch target utilities available
- [ ] Color contrast meets WCAG 2.1 AA
- [ ] Screen reader classes available (sr-only)
- [ ] Reduced motion supported (@media prefers-reduced-motion)

### Performance ✅
- [ ] JIT mode enabled (default in Tailwind 3.x)
- [ ] CSS purged in production builds
- [ ] No unused utilities in final CSS
- [ ] CSS file size < 50KB gzipped
- [ ] Build time < 5 seconds

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Maintained by:** Veleron Design Team
**Status:** Production-Ready ✅

**Next Steps:**
1. Install Tailwind and plugins
2. Copy tailwind.config.js to your project
3. Create design-tokens.css with CSS variables
4. Import Tailwind directives in main CSS file
5. Build and test components from COMPONENT_LIBRARY.md
