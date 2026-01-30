# o11n Spacing & Layout System

## Philosophy
Strict spacing scale based on 4px units. Consistency creates rhythm and intentionality.

---

## Spacing Scale

Base unit: **4px** (1 unit)

| Token | Value | Multiplier | Usage |
|-------|-------|------------|-------|
| `space-0` | 0px | 0 | No spacing |
| `space-0-5` | 2px | 0.5 | Hairline gaps (rare) |
| `space-1` | 4px | 1 | Tight spacing |
| `space-1-5` | 6px | 1.5 | Compact spacing |
| `space-2` | 8px | 2 | Default tight spacing |
| `space-2-5` | 10px | 2.5 | Small gaps |
| `space-3` | 12px | 3 | Compact sections |
| `space-4` | 16px | 4 | Default spacing |
| `space-5` | 20px | 5 | Comfortable spacing |
| `space-6` | 24px | 6 | Sections |
| `space-7` | 28px | 7 | Large sections |
| `space-8` | 32px | 8 | Major sections |
| `space-10` | 40px | 10 | Component separation |
| `space-12` | 48px | 12 | Page sections |
| `space-16` | 64px | 16 | Large sections |
| `space-20` | 80px | 20 | Hero sections |
| `space-24` | 96px | 24 | Major page breaks |

---

## Component Internal Spacing

### Buttons
```css
/* Primary/Secondary */
padding-inline: var(--space-3);  /* 12px */
padding-block: var(--space-2);    /* 8px */
gap: var(--space-2);              /* 8px - icon + text */

/* Small buttons */
padding-inline: var(--space-2);   /* 8px */
padding-block: var(--space-1-5);  /* 6px */

/* Large buttons */
padding-inline: var(--space-4);   /* 16px */
padding-block: var(--space-2-5);  /* 10px */

/* Icon-only buttons */
padding: var(--space-2);          /* 8px all sides */
```

### Inputs
```css
/* Default input */
padding-inline: var(--space-3);   /* 12px */
padding-block: var(--space-2);    /* 8px */
gap: var(--space-2);              /* 8px - icon + text */

/* Textarea */
padding: var(--space-3);          /* 12px all sides */

/* Input with label */
gap: var(--space-1);              /* 4px */
```

### Cards & Panels
```css
/* Default card */
padding: var(--space-4);          /* 16px */

/* Compact card */
padding: var(--space-3);          /* 12px */

/* Large card */
padding: var(--space-6);          /* 24px */

/* Card stack (multiple cards) */
gap: var(--space-3);              /* 12px between cards */
```

### Modals
```css
/* Modal padding */
padding: var(--space-6);          /* 24px */

/* Modal header */
padding-bottom: var(--space-4);   /* 16px */
margin-bottom: var(--space-4);    /* 16px */

/* Modal footer */
padding-top: var(--space-4);      /* 16px */
margin-top: var(--space-4);       /* 16px */
gap: var(--space-2);              /* 8px between buttons */
```

### Menus & Dropdowns
```css
/* Menu container */
padding: var(--space-1);          /* 4px */

/* Menu item */
padding-inline: var(--space-3);   /* 12px */
padding-block: var(--space-2);    /* 8px */
gap: var(--space-2);              /* 8px */

/* Menu sections */
gap: var(--space-1);              /* 4px */
```

### Tabs
```css
/* Tab container */
gap: var(--space-1);              /* 4px between tabs */

/* Tab item */
padding-inline: var(--space-3);   /* 12px */
padding-block: var(--space-2);    /* 8px */
```

### Toasts / Notifications
```css
/* Toast padding */
padding: var(--space-3);          /* 12px */

/* Toast + close button */
gap: var(--space-3);              /* 12px */

/* Toast stack */
gap: var(--space-2);              /* 8px between toasts */
```

### Tooltips
```css
/* Tooltip padding */
padding: var(--space-2);          /* 8px */
```

---

## Layout Spacing

### Section Spacing

Vertical spacing between content sections:

| Context | Spacing |
|---------|---------|
| Paragraphs | `var(--space-4)` (16px) |
| List items | `var(--space-2)` (8px) |
| Form fields | `var(--space-4)` (16px) |
| Form sections | `var(--space-6)` (24px) |
| Card sections | `var(--space-4)` (16px) |
| Page sections | `var(--space-12)` (48px) |

### Container Padding

```css
/* Mobile (< 768px) */
padding-inline: var(--space-4);   /* 16px */

/* Tablet (768px - 1024px) */
padding-inline: var(--space-6);   /* 24px */

/* Desktop (> 1024px) */
padding-inline: var(--space-8);   /* 32px */
```

### Content Width

```css
/* Narrow (sidebar, detail panels) */
max-width: 320px;

/* Default (forms, cards) */
max-width: 480px;

/* Wide (main content) */
max-width: 720px;

/* Full (documentation) */
max-width: 960px;
```

---

## Stack Spacing Patterns

### Vertical Stack
```css
.stack-vertical {
  display: flex;
  flex-direction: column;
}

.stack-vertical > * + * {
  margin-top: var(--space-4);
}

/* Tight stack */
.stack-vertical-tight > * + * {
  margin-top: var(--space-2);
}

/* Loose stack */
.stack-vertical-loose > * + * {
  margin-top: var(--space-6);
}
```

### Inline Stack
```css
.stack-inline {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

/* Tight inline */
.stack-inline-tight {
  gap: var(--space-1);
}

/* Loose inline */
.stack-inline-loose {
  gap: var(--space-4);
}
```

---

## Grid System

### 12-Column Grid

```css
.container {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-4);  /* 16px */
}

/* Column spans */
.col-1  { grid-column: span 1; }
.col-2  { grid-column: span 2; }
.col-3  { grid-column: span 3; }
.col-4  { grid-column: span 4; }
.col-6  { grid-column: span 6; }
.col-8  { grid-column: span 8; }
.col-12 { grid-column: span 12; }
```

### Responsive Grid Gaps

```css
/* Mobile */
gap: var(--space-3);  /* 12px */

/* Tablet */
gap: var(--space-4);  /* 16px */

/* Desktop */
gap: var(--space-6);  /* 24px */
```

---

## App Layout

### Sidebar Layout

```css
.app-layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  min-height: 100vh;
}

/* Sidebar width: 240px */
/* Main content: fills remaining space */

/* Responsive */
@media (max-width: 768px) {
  .app-layout {
    grid-template-columns: 1fr;
  }
}
```

### Three-Column Layout

```css
.app-layout-three-column {
  display: grid;
  grid-template-columns: 240px 1fr 280px;
  gap: var(--space-1);  /* 4px separator */
  min-height: 100vh;
}

/* Left sidebar: 240px */
/* Main content: flexible */
/* Right panel: 280px */

/* Responsive */
@media (max-width: 1024px) {
  .app-layout-three-column {
    grid-template-columns: 240px 1fr;
  }
}

@media (max-width: 768px) {
  .app-layout-three-column {
    grid-template-columns: 1fr;
  }
}
```

### Header + Content Layout

```css
.app-with-header {
  display: grid;
  grid-template-rows: auto 1fr;
  min-height: 100vh;
}

.header {
  height: 56px;
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--color-border-default);
}

.content {
  padding: var(--space-6);
}
```

---

## Component Layouts

### Form Layout

```css
.form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);  /* 16px between fields */
  max-width: 480px;
}

.form-section {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.form-section + .form-section {
  margin-top: var(--space-6);  /* 24px */
}

.form-row {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-4);
}

/* Responsive */
@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }
}
```

### Button Group Layout

```css
.button-group {
  display: flex;
  gap: var(--space-2);  /* 8px */
}

.button-group-vertical {
  flex-direction: column;
}

.button-group-separated > * + * {
  margin-left: var(--space-2);  /* 8px */
}
```

### Card Grid Layout

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-4);  /* 16px */
}

/* Tighter grid */
.card-grid-compact {
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: var(--space-3);  /* 12px */
}
```

---

## Alignment

### Horizontal Alignment

```css
.align-start  { justify-content: flex-start; }
.align-center { justify-content: center; }
.align-end    { justify-content: flex-end; }
.align-between { justify-content: space-between; }
```

### Vertical Alignment

```css
.align-items-start   { align-items: flex-start; }
.align-items-center  { align-items: center; }
.align-items-end     { align-items: flex-end; }
.align-items-stretch { align-items: stretch; }
```

---

## Responsive Spacing

### Breakpoints

```css
/* Mobile first approach */
--breakpoint-sm: 640px;
--breakpoint-md: 768px;
--breakpoint-lg: 1024px;
--breakpoint-xl: 1280px;
--breakpoint-2xl: 1536px;
```

### Responsive Padding

```css
.responsive-padding {
  padding: var(--space-4);  /* Mobile: 16px */
}

@media (min-width: 768px) {
  .responsive-padding {
    padding: var(--space-6);  /* Tablet: 24px */
  }
}

@media (min-width: 1024px) {
  .responsive-padding {
    padding: var(--space-8);  /* Desktop: 32px */
  }
}
```

---

## Common Spacing Patterns

### Header + Description
```css
.header-block {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);  /* 8px */
  margin-bottom: var(--space-6);  /* 24px */
}
```

### Label + Input + Helper
```css
.input-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);  /* 4px */
}
```

### Icon + Text
```css
.icon-text {
  display: flex;
  align-items: center;
  gap: var(--space-2);  /* 8px */
}
```

### Card + Actions
```css
.card-with-actions {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);  /* 16px */
}

.card-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-2);  /* 8px */
  padding-top: var(--space-4);  /* 16px */
  border-top: 1px solid var(--color-border-subtle);
}
```

---

## Best Practices

### DO
- Always use tokens, never arbitrary values
- Maintain 4px base unit
- Use consistent spacing patterns
- Consider responsive behavior
- Test spacing on mobile and desktop

### DON'T
- Use odd numbers (7px, 13px, etc.)
- Create custom spacing values
- Mix spacing systems
- Use margins and paddings interchangeably (padding inside, margin between)
- Overuse tight spacing (2px, 4px)—prefer 8px minimum

---

## Spacing Calculator

When in doubt, multiply from the 4px base:

- 1 unit = 4px (hairline)
- 2 units = 8px (tight)
- 3 units = 12px (compact)
- 4 units = 16px (default)
- 6 units = 24px (comfortable)
- 8 units = 32px (spacious)
- 12 units = 48px (sections)
- 16 units = 64px (major sections)
