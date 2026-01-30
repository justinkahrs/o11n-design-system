# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

The **o11n Design System** is a rigorous, modern design system inspired by Massimo Vignelli's clarity and discipline, built for a developer tool with an existing dark-mode, terminal-adjacent aesthetic.

**Design Philosophy:**
- Bold, minimal, opinionated
- Strong hierarchy, no visual noise
- Typography and spacing do the work, not decoration
- Every component feels intentional, confident, and slightly industrial
- Dark-mode first, terminal-adjacent, professional, calm

---

## Repository Structure

```
o11n-design-system/
├── DESIGN.md                    # Core design philosophy and requirements
├── FIGMA.md                     # Figma organization and file structure guide
├── tokens/                      # Design tokens (foundational values)
│   ├── COLOR.md                # Complete color system with semantic mapping
│   ├── TYPOGRAPHY.md           # Type scale, fonts, weights, and usage
│   └── SPACING.md              # Spacing scale and layout system
├── components/                  # Component specifications
│   └── STATES.md               # All component states and variants
└── foundations/                 # Foundational systems
    ├── MOTION.md               # Animation principles and patterns
    └── ICONOGRAPHY.md          # Icon style and usage guidelines
```

---

## Key Design Principles

### 1. Color System
- **Primary accent**: Warm orange (#FF9800) - used sparingly but decisively
- **Secondary accent**: Muted olive/green for file trees and success states
- **Neutrals**: Deep charcoal and near-black backgrounds (never pure black #000000)
- **No gradients, glassmorphism, or soft shadows** - flat color, crisp borders

### 2. Typography
- **Primary font**: Modern grotesk/neo-grotesk (Inter or IBM Plex Sans)
- **Mono font**: JetBrains Mono or Fira Code for code and technical content
- Strong typographic scale with clear hierarchy
- Semibold (600) for all headings

### 3. Spacing
- **Base unit**: 4px
- **Scale**: All spacing is a multiple of 4px (4, 8, 12, 16, 24, 32, 48...)
- **Default spacing**: 8px tight, 16px normal, 24px comfortable
- **Never use arbitrary values** - always use spacing tokens

### 4. Component States
**Every component must have ALL states defined:**
- Default
- Hover
- Active (pressed)
- Focus (keyboard accessible)
- Disabled
- Loading (if applicable)
- Error
- Success

### 5. Motion
- Subtle, fast, purposeful
- **No bouncy or playful easing**
- Default duration: 150-300ms
- Use `ease-out` for entrances, `ease-in` for exits
- Always respect `prefers-reduced-motion`

---

## Component Categories

### Actions
- Buttons (primary, secondary, tertiary, destructive, icon-only)
- Button groups

### Inputs
- Text input
- Textarea
- Search input
- Number input
- All with validation states (error, success)

### Selection Controls
- Checkbox
- Radio button
- Switch/toggle

### Navigation
- Sidebar item
- Tree view item
- Tabs
- Breadcrumbs

### Menus
- Dropdown menu
- Context menu
- Select input
- Command palette style menu

### Feedback
- Tooltip
- Toast/notification
- Inline message
- Empty state

### Containers
- Card
- Panel
- Modal
- Drawer

---

## Design Tokens Reference

### Color Tokens
```css
/* Primary - Orange */
--color-orange-500: #FF9800; /* Primary actions */

/* Secondary - Olive */
--color-olive-500: #557A55; /* Success, file trees */

/* Backgrounds */
--color-bg-primary: #0A0A0A;
--color-bg-elevated: #141414;

/* Text */
--color-text-primary: #E8E8E8;
--color-text-secondary: #A0A0A0;
--color-text-muted: #6A6A6A;

/* Borders */
--color-border-default: #3A3A3A;
--color-border-strong: #4A4A4A;
```

### Spacing Tokens
```css
--space-1: 4px;    /* Tight */
--space-2: 8px;    /* Default tight */
--space-3: 12px;   /* Compact */
--space-4: 16px;   /* Default */
--space-6: 24px;   /* Comfortable */
--space-8: 32px;   /* Spacious */
```

### Typography Tokens
```css
/* Font Families */
--font-family-sans: 'Inter', 'IBM Plex Sans', sans-serif;
--font-family-mono: 'JetBrains Mono', 'Fira Code', monospace;

/* Sizes */
--font-size-h1: 32px;
--font-size-h2: 24px;
--font-size-h3: 20px;
--font-size-body: 14px;

/* Weights */
--font-weight-regular: 400;
--font-weight-semibold: 600;
```

---

## Component Implementation Guidelines

### When Creating Components

1. **Use design tokens only** - never hardcode colors, spacing, or typography
2. **Define all states** - every component must have default, hover, active, focus, disabled
3. **Include accessibility** - focus rings, aria-labels, keyboard navigation
4. **Test in dark mode** - this is a dark-mode-first system
5. **Check contrast ratios** - minimum 4.5:1 for text
6. **Add loading states** - for async operations
7. **Include error states** - for form inputs

### Button Example
```css
.btn-primary {
  /* Use tokens */
  background: var(--color-orange-500);
  color: var(--color-text-inverse);
  padding: var(--space-2) var(--space-3);
  font-weight: var(--font-weight-semibold);

  /* All states required */
  transition: background var(--duration-fast) var(--ease-out);
}

.btn-primary:hover {
  background: var(--color-orange-600);
}

.btn-primary:active {
  background: var(--color-orange-700);
  transform: translateY(1px);
}

.btn-primary:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

.btn-primary:disabled {
  background: var(--color-orange-300);
  opacity: 0.4;
  cursor: not-allowed;
}
```

---

## Figma Integration

### Using Figma MCP Tools

This project integrates with Figma for design implementation. Available tools:

1. **`mcp__figma-desktop__get_design_context`** - Generate UI code from Figma selections
   - Use when implementing components from Figma designs
   - Provides code context for selected nodes
   - Returns design tokens and component structure

2. **`mcp__figma__generate_diagram`** - Create diagrams in FigJam
   - Use for system architecture diagrams
   - Document component relationships
   - Map out user flows

3. **`mcp__figma__get_screenshot`** - Generate screenshots from Figma
   - Capture component designs
   - Document visual states

4. **`mcp__design-systems__search_design_knowledge`** - Research design patterns
   - Search design system best practices
   - Research component patterns
   - Find accessibility guidelines

### Figma File Organization
- **Page 1: Foundations** - Color, type, spacing, icons, motion
- **Page 2: Components** - All components grouped by category
- **Page 3: Component States** - All states visible side-by-side
- **Page 4: Patterns** - Navigation, layouts, common compositions

See `FIGMA.md` for complete Figma organization guide.

---

## Accessibility Requirements

### WCAG AA Compliance (Minimum)
- **Text contrast**: 4.5:1 minimum
- **Interactive elements**: 3:1 contrast
- **Focus indicators**: 3:1 contrast
- **Touch targets**: 44x44px minimum (mobile)
- **Keyboard navigation**: All interactive elements must be keyboard accessible

### Universal Focus Style
```css
:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
  border-radius: 3px;
}
```

### Screen Reader Support
- All icon-only buttons need `aria-label`
- Form inputs need labels (or `aria-label`)
- Live regions for dynamic content (toasts, alerts)
- Semantic HTML (button, input, nav, main, etc.)

---

## Motion & Animation

### Duration Scale
```css
--duration-instant: 100ms;  /* Hover, focus */
--duration-fast: 150ms;     /* Toggles, buttons */
--duration-normal: 200ms;   /* Panels, dropdowns */
--duration-slow: 300ms;     /* Modals, drawers */
```

### Easing Functions
```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Key Principles
- **No bouncy or playful easing**
- Keep animations under 300ms for UI elements
- Use `ease-out` for entrances
- Respect `prefers-reduced-motion`

See `foundations/MOTION.md` for complete motion system.

---

## Icon Guidelines

### Icon Style
- **Stroke weight**: 1.5px
- **Corner radius**: 2px (subtle, never fully rounded)
- **Grid**: 24x24px base
- **Style**: Outline (stroke) by default

### Sizing
- **Inline with text**: 16px icon with 14px text
- **Default UI**: 20px
- **Large buttons**: 20-24px
- **Icon-only buttons**: 16px in 32px button

### Icon Libraries
- Heroicons (6px stroke variant)
- Lucide (stroke customizable)
- Tabler Icons (consistent 2px stroke)

See `foundations/ICONOGRAPHY.md` for complete icon system.

---

## Common Patterns

### Form Layout
```css
.form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);  /* 16px between fields */
}

.form-section + .form-section {
  margin-top: var(--space-6);  /* 24px */
}
```

### Card Grid
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-4);  /* 16px */
}
```

### Button Group
```css
.button-group {
  display: flex;
  gap: var(--space-2);  /* 8px */
}
```

---

## Testing & Validation

### Visual Regression Testing
- Test all component states
- Test in dark mode only (this is a dark-mode system)
- Test at all breakpoints (375px, 768px, 1024px+)

### Accessibility Testing
- WAVE or axe DevTools for contrast
- Keyboard navigation for all interactive elements
- Screen reader testing (NVDA, JAWS, VoiceOver)

### Performance Testing
- No layout thrashing
- Use transforms instead of position changes
- Respect `prefers-reduced-motion`

---

## File Creation Guidelines

### When Creating New Components
1. Create component specification in `components/` directory
2. Define all design tokens used
3. Document all states and variants
4. Include accessibility requirements
5. Provide usage examples
6. Link to Figma component

### When Updating Design Tokens
1. Update token definition in `tokens/` directory
2. Document rationale for change
3. List components affected
4. Update migration guide if breaking change

---

## Design Resources

### Internal Documentation
- `DESIGN.md` - Core design philosophy and requirements
- `tokens/COLOR.md` - Complete color system
- `tokens/TYPOGRAPHY.md` - Type scale and usage
- `tokens/SPACING.md` - Spacing and layout system
- `components/STATES.md` - All component states
- `foundations/MOTION.md` - Animation principles
- `foundations/ICONOGRAPHY.md` - Icon guidelines
- `FIGMA.md` - Figma organization guide

### External References
- Design Tokens Community Group (DTCG)
- Style Dictionary documentation
- WCAG 2.1 AA guidelines
- Figma design systems best practices

---

## Decision Log

### Why Dark-Mode First?
The product is a developer tool with an existing dark-mode aesthetic. Long terminal sessions require reduced eye strain, and the audience expects dark interfaces.

### Why No Gradients/Blur?
Massimo Vignelli's influence: bold, flat, intentional. Gradients and glassmorphism add visual noise without purpose. This system favors crisp borders and flat color.

### Why Orange Accent?
Warm orange provides decisive emphasis against dark backgrounds while maintaining a professional, technical aesthetic. Used sparingly, it guides attention without overwhelming.

### Why 4px Spacing Base?
4px is the smallest meaningful unit that aligns with screen pixel density. All spacing derives from this base, ensuring consistent rhythm and alignment.

### Why Semibold Headings (600)?
Semibold provides clear hierarchy without being as heavy as bold (700). The system relies on size differences for hierarchy, not weight variations.

---

## Workflow

### For New Features
1. Check if component exists in Figma
2. Review component documentation in `components/`
3. Verify design tokens are available
4. Implement with all states
5. Test accessibility (contrast, keyboard, screen reader)
6. Document any new tokens

### For Component Updates
1. Review existing documentation
2. Update component specification
3. Update design tokens if needed
4. Test all existing usage
5. Update migration guide if breaking change

### For Design Questions
1. Check `DESIGN.md` for philosophy
2. Review relevant token documentation
3. Consult Figma for visual reference
4. Consider accessibility implications
5. Prefer restraint over cleverness

---

## Code Style

### CSS/Styled Components
- Use design tokens for all values
- Group related properties
- Include all states
- Add accessibility attributes
- Comment complex logic

### Naming Conventions
- BEM or CSS Modules for component styles
- kebab-case for token names
- Semantic class names
- Avoid presentation-specific names

---

## Key Contacts & Context

This design system was created to align with the o11n brand while bringing Massimo Vignelli's disciplined approach to a modern developer tool.

**Brand Alignment:**
- Dark-mode first, terminal-adjacent
- Primary accent: warm orange
- Secondary: muted olive/green
- Professional, calm, technical
- Serious tool for builders

When making design decisions, always ask:
1. Does this align with Vignelli's principles (bold, minimal, intentional)?
2. Is this dark-mode first?
3. Does every element serve a purpose?
4. Would this feel at home in a serious developer tool?
