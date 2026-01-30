# Figma Setup Guide - o11n Design System

This guide walks through setting up the complete design system in Figma, following all documentation we've created.

---

## Page Structure

Create 4 pages in this order:
1. **Foundations** - Design tokens and base styles
2. **Components** - All UI components grouped by category
3. **Component States** - All states visible side-by-side
4. **Patterns** - Common compositions and layouts

---

## Page 1: Foundations

### Frame 1: Color System

**Primary Palette (Orange)**
```
Create a horizontal row of 10 color swatches:
- Name: color-orange-50 through color-orange-900
- Width: 80px per swatch
- Height: 80px
- Label below with hex code
- Add annotation: "Primary actions, focus states, highlights"
```

**Secondary Palette (Olive)**
```
Create a horizontal row of 10 color swatches:
- Name: color-olive-50 through color-olive-900
- Width: 80px per swatch
- Height: 80px
- Label below with hex code
- Add annotation: "File trees, success states, selected containers"
```

**Neutral Palette (Backgrounds)**
```
Vertical stack of 7 swatches:
- color-bg-primary: #0A0A0A
- color-bg-elevated: #141414
- color-bg-elevated-2: #1C1C1C
- color-bg-hover: #222222
- color-bg-active: #2A2A2A
- color-bg-disabled: #0A0A0A + 60% opacity
- color-bg-overlay: #0A0A0A + 85% opacity
```

**Neutral Palette (Borders)**
```
Vertical stack:
- color-border-subtle: #2A2A2A
- color-border-default: #3A3A3A
- color-border-strong: #4A4A4A
- color-border-focus: #FF9800
- color-border-error: #E57373
- color-border-success: #557A55
```

**Neutral Palette (Text)**
```
Vertical stack:
- color-text-primary: #E8E8E8
- color-text-secondary: #A0A0A0
- color-text-muted: #6A6A6A
```

**Semantic Colors**
```
Three columns (Success, Error, Warning, Info):
Each column shows: bg, border, text variants
```

### Frame 2: Typography Scale

**Display Sizes**
```
Vertical stack with labels:
- Display 2XL: 56px, Semibold, -2% letter-spacing
- Display XL: 48px, Semibold, -1% letter-spacing
- Display LG: 40px, Semibold
```

**Headings**
```
Vertical stack showing sample text:
- H1: 32px, Semibold
- H2: 24px, Semibold
- H3: 20px, Semibold
- H4: 18px, Semibold
```

**Body**
```
Vertical stack:
- Body LG: 16px, Regular
- Body: 14px, Regular
- Body SM: 13px, Regular
```

**Small/Meta**
```
Vertical stack:
- Caption: 12px, Regular
- Overline: 11px, Semibold, 0.05em letter-spacing, UPPERCASE
```

**Mono**
```
Show code samples:
- Mono LG: 14px
- Mono: 13px
- Mono SM: 12px
```

**Font Families**
```
Two text samples:
- Sans: "Inter" or "IBM Plex Sans"
- Mono: "JetBrains Mono" or "Fira Code"
```

### Frame 3: Spacing Scale

**Visual Scale**
```
Create a visual ladder showing spacing values:
- 0px (none)
- 2px (hairline)
- 4px (1 unit - tight)
- 8px (2 units - default tight)
- 12px (3 units - compact)
- 16px (4 units - default)
- 20px (5 units - comfortable)
- 24px (6 units - sections)
- 32px (8 units - major sections)
- 48px (12 units - page sections)
```

For each value:
- Draw a box or line showing the actual size
- Label with token name and pixel value
- Add usage note

### Frame 4: Iconography

**Icon Grid**
```
Create a 24x24px grid frame showing:
- Base grid with 2px padding marked
- Safe area: 20x20px
- Stroke weight: 1.5px
- Corner radius: 2px
```

**Icon Size Scale**
```
Show icons at different sizes:
- 12px (XS)
- 16px (SM)
- 20px (MD)
- 24px (LG)
- 32px (XL)
```

**Icon Categories**
```
Create sections for each category:
- Navigation (arrows, chevrons, menu)
- Actions (add, edit, delete, save, etc.)
- Files (file, folder, document)
- Status (check, error, warning, info)
- Communication (bell, mail, chat)
- Development (terminal, code, api, etc.)
- User (person, users, account)
```

### Frame 5: Motion Reference

**Easing Functions**
```
Visual curves showing:
- Ease-in (exits)
- Ease-out (entrances)
- Ease-in-out (continuous)
```

**Duration Scale**
```
List with example usages:
- 100ms: Hover, focus
- 150ms: Toggles, buttons
- 200ms: Panels, dropdowns
- 300ms: Modals, drawers
```

---

## Page 2: Components

### Frame: Actions - Buttons

**Button Component Setup**
```
Create a master component: Button
Add variants:
- State: Default / Hover / Active / Focus / Disabled
- Type: Primary / Secondary / Tertiary / Destructive / Icon
- Size: Small / Default / Large
- Has Icon: Yes / No
- Icon Position: Left / Right
```

**Layout**
```
Horizontal sections:
1. Primary Button (all states in a row)
2. Secondary Button (all states in a row)
3. Tertiary Button (all states in a row)
4. Destructive Button (all states in a row)
5. Icon-Only Button (all states in a row)
6. Size Variants (Small, Default, Large)
7. Icon Variants (Icon Left, Icon Right)
```

### Frame: Inputs

**Input Component Setup**
```
Master component: Text Input
Variants:
- State: Default / Hover / Focus / Disabled / Error / Success
- Type: Text / Textarea / Search / Number
- Has Icon: Yes / No
```

**Layout**
```
1. Text Input (all states)
2. Textarea (all states)
3. Search Input (all states)
4. Number Input (all states)
5. Input with Label (show spacing)
6. Input with Helper Text
```

### Frame: Selection Controls

**Checkbox Component**
```
Master: Checkbox
Variants:
- State: Unchecked / Checked / Indeterminate
- Hover: Yes / No
- Focus: Yes / No
- Disabled: Yes / No
```

**Radio Button Component**
```
Master: Radio
Variants:
- State: Unchecked / Checked
- Hover: Yes / No
- Focus: Yes / No
- Disabled: Yes / No
```

**Switch Component**
```
Master: Switch
Variants:
- State: Off / On
- Hover: Yes / No
- Focus: Yes / No
- Disabled: Yes / No
```

### Frame: Navigation

**Components:**
1. Sidebar Item (default, hover, active, disabled)
2. Tree View Item (collapsed, expanded, selected, with icon)
3. Tabs (default, hover, active, disabled)
4. Breadcrumbs (with clickable/non-clickable states)

### Frame: Menus

**Components:**
1. Dropdown Menu (container + items)
2. Context Menu (with keyboard shortcut)
3. Select Input (closed, open, disabled)
4. Command Palette Menu (with search)

### Frame: Feedback

**Components:**
1. Tooltip (short and long text)
2. Toast (info, success, warning, error)
3. Inline Message (all variants)
4. Empty State (with icon and action)
5. Loading Spinner
6. Skeleton Loader

### Frame: Containers

**Components:**
1. Card (default, hover, elevated)
2. Panel (with header, body, footer)
3. Modal (with backdrop, sizes)
4. Drawer (left, right, closed, open)

---

## Page 3: Component States

For each component, create a comprehensive state view:

### Example: Primary Button States Frame

```
┌────────────────────────────────────────────────────────┐
│ Primary Button - All States                            │
├────────────────────────────────────────────────────────┤
│                                                         │
│ State Matrix:                                          │
│                                                         │
│  [Default]  [Hover]  [Active]  [Focus]  [Disabled]     │
│                                                         │
│ Size Variants:                                         │
│  [Small]    [Default]  [Large]                         │
│                                                         │
│ With Icons:                                            │
│  [Icon Left]  [Icon Right]  [Icon Only]                │
│                                                         │
│ Loading State:                                         │
│  [Button with spinner]                                 │
│                                                         │
│ Specs:                                                 │
│ • Min-width: 120px                                     │
│ • Padding: 8px/12px (vertical/horizontal)              │
│ • Border-radius: 4px                                   │
│ • Focus ring: 2px orange, 2px offset                   │
│                                                         │
└────────────────────────────────────────────────────────┘
```

Repeat similar layouts for ALL components.

---

## Page 4: Patterns

### Frame: Navigation Patterns

**Sidebar Layout**
```
- 240px width sidebar
- Main content area
- Show collapsed/expanded states
- Mobile: 100% drawer
```

**Three-Column Layout**
```
- Left sidebar (240px)
- Main content (flexible)
- Right panel (280px)
- Show responsive behavior
```

### Frame: Form Layouts

**Single Column Form**
```
- Vertical stack of inputs
- 16px gap between fields
- Primary/secondary actions at bottom
- Show error states inline
```

**Two-Column Form**
```
- Grid layout with 2 columns
- Responsive: stacks on mobile
- Full-width submit button
```

### Frame: Data Tables

**Table Pattern**
```
- Header row with sort indicators
- Zebra striping (subtle)
- Hover states on rows
- Row actions (visible on hover)
- Pagination at bottom
```

### Frame: Card Grids

**Card Grid**
```
- Auto-fill grid, min 280px
- 16px gap
- Show 2, 3, 4 column layouts
- Responsive: 1 column on mobile
```

### Frame: Page Headers

**Header Variants**
```
1. Simple header (title only)
2. Header with description
3. Header with actions
4. Header with breadcrumb
5. Header with tabs
```

### Frame: Empty States

**Empty State Patterns**
```
1. No data (with create action)
2. Search results (none found)
3. Error state (with retry)
4. Loading state (first load)
```

---

## Component Properties Setup

### Button Component Properties

```
Property: State
  - Default
  - Hover
  - Active
  - Focus
  - Disabled

Property: Type
  - Primary
  - Secondary
  - Tertiary
  - Destructive
  - Icon

Property: Size
  - Small
  - Default
  - Large

Property: Has Icon
  - No
  - Yes

Property: Icon Position
  - Left
  - Right
```

### Input Component Properties

```
Property: State
  - Default
  - Hover
  - Focus
  - Disabled
  - Error
  - Success

Property: Type
  - Text
  - Textarea
  - Search
  - Number

Property: Has Icon
  - No
  - Yes

Property: Icon Position
  - Left
  - Right
```

---

## Figma Variables Setup

### Color Variables

```
Create variable groups:

📁 Colors/
  📁 orange/
    $50, $100, $200, $300, $400, $500, $600, $700, $800, $900
  📁 olive/
    $50, $100, $200, $300, $400, $500, $600, $700, $800, $900
  📁 bg/
    $primary, $elevated, $elevated-2, $hover, $active
  📁 border/
    $subtle, $default, $strong, $focus, $error, $success
  📁 text/
    $primary, $secondary, $muted
```

### Spacing Variables

```
📁 Spacing/
  $0, $0-5, $1, $1-5, $2, $2-5, $3, $4, $5, $6, $7, $8, $10, $12, $16, $20, $24
```

### Typography Variables

```
📁 Typography/
  📁 font-size/
    $display-2xl, $display-xl, $display-lg,
    $h1, $h2, $h3, $h4,
    $body-lg, $body, $body-sm,
    $caption, $overline,
    $mono-lg, $mono, $mono-sm
  📁 font-weight/
    $regular, $semibold, $bold
  📁 line-height/
    $tight, $snug, $normal, $relaxed
```

---

## Local Library Publishing

Once components are created:

1. **Publish as Library**
   - File → Library → Publish
   - Add description: "o11n Design System - Dark-mode first, terminal-adjacent"
   - Version: 1.0.0

2. **Enable for Team**
   - Share with team members
   - Enable library access

3. **Link Documentation**
   - Add description links to docs
   - Link token names to COLOR.md, TYPOGRAPHY.md, etc.

---

## Design System File Checklist

### Foundations Page
- [ ] Color palette (all tokens visible)
- [ ] Typography scale (all sizes shown)
- [ ] Spacing scale (visual reference)
- [ ] Iconography (full icon set)
- [ ] Motion reference (easing and duration)

### Components Page
- [ ] Buttons (all types and variants)
- [ ] Inputs (all types and states)
- [ ] Selection controls (checkbox, radio, switch)
- [ ] Navigation (sidebar, tree, tabs, breadcrumbs)
- [ ] Menus (dropdown, context, select)
- [ ] Feedback (tooltip, toast, inline, empty)
- [ ] Containers (card, panel, modal, drawer)

### Component States Page
- [ ] Each component shows all states
- [ ] All variants visible side-by-side
- [ ] Usage annotations included

### Patterns Page
- [ ] Navigation patterns
- [ ] Form layouts
- [ ] Data tables
- [ ] Card grids
- [ ] Page headers
- [ ] Responsive views (mobile, tablet, desktop)

### Technical Setup
- [ ] All components use variables
- [ ] Component properties configured
- [ ] Variants set up correctly
- [ ] Descriptions filled out
- [ ] Layers organized with folders
- [ ] Published as library

---

## Next Steps

1. **Create the Figma file** with 4 pages
2. **Set up variables** for colors, spacing, typography
3. **Build Foundations page** with all tokens
4. **Create component masters** with variants
5. **Build Component States page** showing all states
6. **Create Pattern examples** with responsive views
7. **Publish as library** for team use
8. **Link to documentation** in descriptions

---

## Tips for Building

1. **Start with variables** - Set up all variables first
2. **Use components** - Make everything a component
3. **Show all states** - Don't hide states in properties
4. **Name clearly** - Use semantic names
5. **Organize layers** - Use folders to group
6. **Annotate** - Add notes where needed
7. **Test accessibility** - Check contrast ratios
8. **Think responsive** - Show mobile/tablet/desktop
