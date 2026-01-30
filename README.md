# o11n Design System

A rigorous, modern design system inspired by Massimo Vignelli's clarity and discipline, built for developer tools with a dark-mode, terminal-adjacent aesthetic.

---

## Philosophy

**Bold, minimal, opinionated.**

- Strong hierarchy, no visual noise
- Typography and spacing do the work, not decoration
- Every component feels intentional, confident, and slightly industrial
- Favor restraint over cleverness

This system feels like it belongs to a serious tool for builders, not a marketing site.

---

## Brand Alignment

- **Overall tone**: Dark-mode first, terminal-adjacent, professional, calm
- **Primary accent**: Warm orange used sparingly but decisively
- **Secondary accents**: Muted olive/green and neutral grays
- **Backgrounds**: Deep charcoal and near-black, never pure black
- **Text**: Off-white and warm gray, optimized for long sessions

**No gradients, glassmorphism, or soft shadows.** Flat color, crisp borders, subtle contrast.

---

## Documentation

### Foundations
- **[COLOR.md](tokens/COLOR.md)** - Complete color system with semantic mapping, accessibility ratios, and all variants
- **[TYPOGRAPHY.md](tokens/TYPOGRAPHY.md)** - Type scale, font families, weights, and usage guidelines
- **[SPACING.md](tokens/SPACING.md)** - 4px-based spacing scale, padding rules, and grid system

### Components
- **[STATES.md](components/STATES.md)** - All component states and variants (default, hover, active, focus, disabled, error, success)

### Additional
- **[MOTION.md](foundations/MOTION.md)** - Animation principles, easing functions, and duration scale
- **[ICONOGRAPHY.md](foundations/ICONOGRAPHY.md)** - Icon style, sizing, and usage guidelines
- **[FIGMA.md](FIGMA.md)** - Figma file organization and component structure
- **[FIGMA_QUICKSTART.md](FIGMA_QUICKSTART.md)** ⭐ - Quick start guide for Figma setup
- **[FIGMA_SETUP_GUIDE.md](FIGMA_SETUP_GUIDE.md)** - Comprehensive Figma implementation guide
- **[DESIGN.md](DESIGN.md)** - Core design philosophy and requirements
- **[CLAUDE.md](CLAUDE.md)** - Guide for AI assistants working in this repository

### Figma Assets
- **[figma/tokens-colors.json](figma/tokens-colors.json)** - Color tokens for import
- **[figma/tokens-typography.json](figma/tokens-typography.json)** - Typography tokens
- **[figma/tokens-spacing.json](figma/tokens-spacing.json)** - Spacing and sizing tokens

---

## Quick Reference

### Primary Colors
```css
--color-orange-500: #FF9800;   /* Primary actions */
--color-olive-500: #557A55;    /* Success, file trees */
--color-bg-primary: #0A0A0A;   /* Primary background */
--color-bg-elevated: #141414;  /* Panels, cards */
--color-text-primary: #E8E8E8; /* Body text */
```

### Spacing Scale
```css
--space-1: 4px;   /* Tight */
--space-2: 8px;   /* Default tight */
--space-3: 12px;  /* Compact */
--space-4: 16px;  /* Default */
--space-6: 24px;  /* Comfortable */
```

### Typography
```css
--font-family-sans: 'Inter', 'IBM Plex Sans', sans-serif;
--font-family-mono: 'JetBrains Mono', 'Fira Code', monospace;
--font-size-body: 14px;
--font-weight-semibold: 600; /* All headings */
```

---

## Component Categories

### Actions
- Buttons (primary, secondary, tertiary, destructive, icon-only)

### Inputs
- Text, textarea, search, number inputs
- All with validation states (error, success)

### Selection Controls
- Checkbox, radio button, switch/toggle

### Navigation
- Sidebar item, tree view item, tabs, breadcrumbs

### Menus
- Dropdown, context menu, select, command palette

### Feedback
- Tooltip, toast, inline message, empty state

### Containers
- Card, panel, modal, drawer

---

## Design Principles

### 1. Dark-Mode First
Optimized for long sessions with reduced eye strain. All colors are tuned for dark backgrounds.

### 2. Strong Hierarchy
Clear visual hierarchy through typography scale, spacing, and strategic use of orange accent.

### 3. Complete Component States
Every component has all states defined: default, hover, active, focus, disabled, error, success.

### 4. Accessibility First
WCAG AA compliance (4.5:1 contrast minimum), keyboard navigation, focus indicators, screen reader support.

### 5. Systematic Spacing
All spacing based on 4px units. No arbitrary values. Consistent rhythm throughout.

---

## Getting Started

### For Designers
1. 🚀 **NEW: Start with [FIGMA_QUICKSTART.md](FIGMA_QUICKSTART.md)** - Step-by-step Figma setup
2. Read **[DESIGN.md](DESIGN.md)** for core philosophy
3. Review **[FIGMA.md](FIGMA.md)** for file organization
4. See **[FIGMA_SETUP_GUIDE.md](FIGMA_SETUP_GUIDE.md)** for detailed component specifications
5. Study **[COLOR.md](tokens/COLOR.md)**, **[TYPOGRAPHY.md](tokens/TYPOGRAPHY.md)**, and **[SPACING.md](tokens/SPACING.md)**
6. Import tokens from **[figma/tokens-*.json](figma/)** files
7. Use design tokens for all values
8. Create components with all states visible

### For Developers
1. Read **[CLAUDE.md](CLAUDE.md)** for AI assistant guidance
2. Review **[STATES.md](components/STATES.md)** for component implementation
3. Use design tokens for all colors, spacing, typography
4. Implement all component states
5. Test accessibility (contrast, keyboard, screen reader)
6. Respect `prefers-reduced-motion`

### For Both
- **Never hardcode values** - always use tokens
- **Define all states** - every component needs hover, active, focus, disabled
- **Test accessibility** - contrast ratios, keyboard navigation, screen readers
- **Prefer restraint** - when in doubt, simplify

---

## Component Implementation Checklist

Before marking a component complete:

- [ ] All design tokens used (no hardcoded values)
- [ ] All states implemented (default, hover, active, focus, disabled)
- [ ] Loading state included (if applicable)
- [ ] Error and success states (if applicable)
- [ ] Accessibility attributes (aria-label, role)
- [ ] Focus indicator visible
- [ ] Keyboard navigation works
- [ ] Color contrast meets WCAG AA (4.5:1)
- [ ] Touch targets sufficient (44x44px mobile)
- [ ] Motion respects `prefers-reduced-motion`
- [ ] Documentation updated
- [ ] Figma component linked

---

## Visual Diagrams

- **[System Structure](https://www.figma.com/online-whiteboard/create-diagram/dccd58b8-6a1c-415a-995a-c75fa33f15f7)** - Foundation → Components → Patterns hierarchy
- **[Complete Architecture](https://www.figma.com/online-whiteboard/create-diagram/3744d64c-9ebf-47a7-8846-5c336b0a821c)** - Full system architecture with all documentation

---

## Current Progress

### ✅ Completed
- Complete design token documentation (color, typography, spacing)
- Component state specifications
- Motion and iconography guidelines
- Figma organization guide
- Design token JSON files for import
- Quick start guide

### 🚧 In Progress
- Figma component library creation (9 active tasks)

### 📋 Next Steps
1. Create Figma file with 4-page structure
2. Import design token variables
3. Build Foundations page
4. Create all component masters with variants
5. Build Component States page
6. Create Pattern examples
7. Publish as team library

---

## Inspiration

This design system is inspired by:
- **Massimo Vignelli** - Clarity, discipline, timeless design
- **Developer tools** - Terminal aesthetics, functional minimalism
- **Modern design systems** - Systematic approach, tokens, components

---

## License

[Your License Here]
