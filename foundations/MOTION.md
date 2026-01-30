# o11n Motion System

## Philosophy
Subtle, fast, purposeful. Motion reinforces structure and state change—it never decorates.

No bouncy, playful easing. This is a tool for builders.

---

## Easing Functions

### Standard Easing
```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

**Usage:**
- `ease-out`: Entrances, appearing elements (default)
- `ease-in`: Exits, disappearing elements
- `ease-in-out`: Continuous movements, position changes

### Duration Scale
```css
--duration-instant: 100ms;  /* Hover, focus */
--duration-fast: 150ms;     /* Toggles, buttons */
--duration-normal: 200ms;   /* Panels, dropdowns */
--duration-slow: 300ms;     /* Modals, drawers */
--duration-slower: 500ms;   /* Page transitions (rare) */
```

---

## Component Animations

### Button Hover/Active
```css
.btn {
  transition: background-color var(--duration-fast) var(--ease-out),
              transform var(--duration-instant) var(--ease-out);
}

.btn:active {
  transform: translateY(1px);
}
```

### Input Focus
```css
.input {
  transition: border-color var(--duration-fast) var(--ease-out),
              box-shadow var(--duration-fast) var(--ease-out);
}
```

### Dropdown/Menu Appearance
```css
.dropdown-menu {
  opacity: 0;
  transform: translateY(-4px);
  transition: opacity var(--duration-normal) var(--ease-out),
              transform var(--duration-normal) var(--ease-out);
}

.dropdown-menu.open {
  opacity: 1;
  transform: translateY(0);
}
```

### Modal Appearance
```css
.modal-backdrop {
  opacity: 0;
  transition: opacity var(--duration-slow) var(--ease-out);
}

.modal {
  opacity: 0;
  transform: scale(0.96);
  transition: opacity var(--duration-slow) var(--ease-out),
              transform var(--duration-slow) var(--ease-out);
}

.modal.open {
  opacity: 1;
  transform: scale(1);
}
```

### Drawer Slide
```css
.drawer {
  transform: translateX(-100%);
  transition: transform var(--duration-slow) var(--ease-out);
}

.drawer.open {
  transform: translateX(0);
}
```

### Toast Slide In
```css
.toast {
  transform: translateY(100%);
  opacity: 0;
  transition: transform var(--duration-normal) var(--ease-out),
              opacity var(--duration-normal) var(--ease-out);
}

.toast.visible {
  transform: translateY(0);
  opacity: 1;
}
```

### Tooltip Fade
```css
.tooltip {
  opacity: 0;
  transform: scale(0.96);
  transition: opacity var(--duration-fast) var(--ease-out),
              transform var(--duration-fast) var(--ease-out);
}

.tooltip.visible {
  opacity: 1;
  transform: scale(1);
}
```

---

## State Change Animations

### Checkbox/Radio Check
```css
.checkbox input:checked + .checkmark {
  background-color: var(--color-orange-500);
  border-color: var(--color-orange-500);
  transition: background-color var(--duration-fast) var(--ease-out),
              border-color var(--duration-fast) var(--ease-out);
}
```

### Switch Toggle
```css
.switch .toggle {
  transition: transform var(--duration-fast) var(--ease-out);
}

.switch.checked .toggle {
  transform: translateX(16px);
}
```

### Tab Indicator
```css
.tab-indicator {
  transition: transform var(--duration-normal) var(--ease-out),
              width var(--duration-normal) var(--ease-out);
}
```

---

## Loading Animations

### Spinner
```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.spinner {
  animation: spin 0.8s linear infinite;
}
```

### Skeleton Pulse
```css
@keyframes skeleton-pulse {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.skeleton {
  animation: skeleton-pulse 1.5s ease-in-out infinite;
}
```

### Progress Bar
```css
@keyframes progress-indeterminate {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.progress-bar.indeterminate::after {
  animation: progress-indeterminate 1.5s ease-in-out infinite;
}
```

---

## Hover Effects

### Color Shift
```css
.hover-color {
  transition: color var(--duration-fast) var(--ease-out);
}

.hover-color:hover {
  color: var(--color-orange-500);
}
```

### Background Shift
```css
.hover-bg {
  transition: background-color var(--duration-fast) var(--ease-out);
}

.hover-bg:hover {
  background-color: var(--color-bg-hover);
}
```

### Border Shift
```css
.hover-border {
  transition: border-color var(--duration-fast) var(--ease-out);
}

.hover-border:hover {
  border-color: var(--color-border-strong);
}
```

### Transform
```css
.hover-lift {
  transition: transform var(--duration-fast) var(--ease-out);
}

.hover-lift:hover {
  transform: translateY(-2px);
}
```

### Opacity
```css
.hover-fade {
  opacity: 0.7;
  transition: opacity var(--duration-fast) var(--ease-out);
}

.hover-fade:hover {
  opacity: 1;
}
```

---

## List Animations

### List Item Enter (Staggered)
```css
.list-item {
  opacity: 0;
  transform: translateY(8px);
  animation: list-enter var(--duration-normal) var(--ease-out) forwards;
}

.list-item:nth-child(1) { animation-delay: 0ms; }
.list-item:nth-child(2) { animation-delay: 50ms; }
.list-item:nth-child(3) { animation-delay: 100ms; }
.list-item:nth-child(4) { animation-delay: 150ms; }

@keyframes list-enter {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### List Item Remove
```css
.list-item.removing {
  animation: list-exit var(--duration-normal) var(--ease-in);
}

@keyframes list-exit {
  to {
    opacity: 0;
    transform: translateX(-20px);
    height: 0;
    margin: 0;
    padding: 0;
  }
}
```

---

## Tree Animations

### Expand/Collapse
```css
.tree-children {
  max-height: 0;
  overflow: hidden;
  transition: max-height var(--duration-normal) var(--ease-out);
}

.tree-item.expanded > .tree-children {
  max-height: 1000px; /* Arbitrary large value */
}
```

### Chevron Rotate
```css
.tree-chevron {
  transition: transform var(--duration-fast) var(--ease-out);
}

.tree-item.expanded > .tree-chevron {
  transform: rotate(90deg);
}
```

---

## Respect User Preferences

### Reduce Motion
```css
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

---

## Animation Patterns

### Fade In
```css
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

.fade-in {
  animation: fade-in var(--duration-normal) var(--ease-out);
}
```

### Fade Out
```css
@keyframes fade-out {
  from { opacity: 1; }
  to { opacity: 0; }
}

.fade-out {
  animation: fade-out var(--duration-normal) var(--ease-in);
}
```

### Slide In From Top
```css
@keyframes slide-in-top {
  from {
    opacity: 0;
    transform: translateY(-16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-in-top {
  animation: slide-in-top var(--duration-normal) var(--ease-out);
}
```

### Slide In From Right
```css
@keyframes slide-in-right {
  from {
    opacity: 0;
    transform: translateX(16px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.slide-in-right {
  animation: slide-in-right var(--duration-normal) var(--ease-out);
}
```

### Scale In
```css
@keyframes scale-in {
  from {
    opacity: 0;
    transform: scale(0.96);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.scale-in {
  animation: scale-in var(--duration-normal) var(--ease-out);
}
```

---

## Performance Guidelines

### Use CSS Transforms
✓ Good: `transform: translateX(100px)`
✗ Bad: `left: 100px`

✓ Good: `transform: scale(1.5)`
✗ Bad: `width: 150%`

✓ Good: `opacity: 0.5`
✗ Bad: `visibility: hidden` (no animation possible)

### Use `will-change` Sparingly
```css
.animated-element {
  will-change: transform, opacity;
}
```

Only add `will-change` right before animation starts, remove after.

---

## Best Practices

### DO
- Keep animations under 300ms for UI elements
- Use `ease-out` for entrances
- Use `ease-in` for exits
- Respect `prefers-reduced-motion`
- Use transforms over position changes
- Test animations on lower-end devices
- Keep purpose: reinforce state change

### DON'T
- Use bouncy easing (spring, elastic)
- Animate layout properties (width, height, top, left)
- Exceed 500ms for any UI animation
- Animate purely for decoration
- Use animations that distract from content
- Chain multiple animations unnecessarily

---

## Animation Checklist

Before adding an animation, ask:
- [ ] Does it serve a purpose?
- [ ] Is it under 500ms?
- [ ] Does it respect reduced motion?
- [ ] Is the easing appropriate?
- [ ] Will it perform well on mobile?
- [ ] Does it feel fast and responsive?
