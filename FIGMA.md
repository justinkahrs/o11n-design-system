# Figma Organization Guide

## Philosophy
Lay everything out so it's immediately usable by designers and engineers. Clear naming, systematic organization, no ambiguity.

---

## Page Structure

### 1. Foundations
All design tokens and base styles.

**Sections:**
- Color (full palette)
- Color semantic (usage mapping)
- Typography (type scale)
- Spacing (spacing scale)
- Grid systems
- Iconography (full icon set)
- Motion (timing, easing reference)

**Layout:**
- Left column: Token name
- Right column: Visual example
- Annotations: Usage notes where needed

---

### 2. Components
All UI components, grouped by category.

**Categories:**
- Actions (buttons, button groups)
- Inputs (text, textarea, search, number)
- Selection (checkbox, radio, switch)
- Navigation (sidebar, tree view, tabs, breadcrumbs)
- Menus (dropdown, context menu, select)
- Feedback (tooltip, toast, inline message, empty state)
- Containers (card, panel, modal, drawer)

**Layout:**
- One component per frame
- Component name in frame title
- All variants visible side-by-side
- States labeled clearly

---

### 3. Component States
Every state for every component, all visible at once.

**Layout for Each Component:**
```
┌─────────────────────────────────────────────────┐
│ Component: Primary Button                       │
├─────────────────────────────────────────────────┤
│                                                 │
│  [Default]  [Hover]  [Active]  [Focus]          │
│                                                 │
│  [Disabled]  [Loading]                          │
│                                                 │
│  Variants:                                      │
│  [Small]  [Default]  [Large]                   │
│                                                 │
│  With Icon:                                     │
│  [Left]  [Right]  [Icon Only]                   │
│                                                 │
└─────────────────────────────────────────────────┘
```

**States to Show:**
- Default
- Hover
- Active (pressed)
- Focus
- Disabled
- Loading (if applicable)
- Error
- Success

**Variants to Show:**
- Sizes (small, default, large)
- Types (primary, secondary, tertiary, destructive)
- With/without icons
- Icon positions (left, right, icon-only)

---

### 4. Patterns
Common compositions and layouts.

**Patterns:**
- Navigation patterns
- Form layouts
- Data tables
- Card grids
- Lists with actions
- Page headers
- Settings pages
- Empty states
- Loading states
- Error states

**Layout:**
- Full page examples
- Multiple breakpoints (mobile, tablet, desktop)
- Annotated spacing
- Component callouts

---

## Component Frame Template

Every component frame should follow this structure:

```
Frame: [Component Name] - [Variants/States]

┌────────────────────────────────────────────────────────┐
│ Component: Button - All Variants                        │
│                                                         │
│ ┌───────────────────────────────────────────────────┐  │
│ │ Primary                                          │  │
│ │                                                   │  │
│ │  [Default]  [Hover]  [Active]  [Focus]            │  │
│ │  [Disabled]                                       │  │
│ │                                                   │  │
│ │  Sizes:                                           │  │
│ │  [Small]  [Default]  [Large]                      │  │
│ └───────────────────────────────────────────────────┘  │
│                                                         │
│ ┌───────────────────────────────────────────────────┐  │
│ │ Secondary                                        │  │
│ │                                                   │  │
│ │  [Default]  [Hover]  [Active]  [Focus]            │  │
│ │  [Disabled]                                       │  │
│ └───────────────────────────────────────────────────┘  │
│                                                         │
│ ┌───────────────────────────────────────────────────┐  │
│ │ Icon Variants                                     │  │
│ │                                                   │  │
│ │  [Icon Left]  [Icon Right]  [Icon Only]           │  │
│ └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

Notes:
- Min-width: 120px
- Padding: 8px/12px (vertical/horizontal)
- Border-radius: 4px
- Focus: 2px orange ring, 2px offset
```

---

## Naming Conventions

### Pages
- `Foundations`
- `Components`
- `Component States`
- `Patterns`

### Frames
- `Color - Primary Palette`
- `Button - All Variants`
- `Input - Text - All States`
- `Modal - All Sizes`

### Components
- `Button / Primary / Default`
- `Button / Primary / Hover`
- `Input / Text / Default`
- `Input / Text / Error`

### Layers
- `Background`
- `Border`
- `Content`
- `Icon`
- `Label`

---

## Layer Organization

### Component Structure
```
Frame (Component Name)
├── 📁 Background
│   └── Rectangle
├── 📁 Border
│   └── Rectangle (stroke)
├── 📁 Content
│   ├── Text Label
│   └── Icon
└── 📁 States
    ├── Hover
    ├── Focus
    └── Disabled
```

### Use Folders
Group related elements:
- `📁 Backgrounds`
- `📁 Borders`
- `📁 Content`
- `📁 Icons`
- `📁 Annotations`

---

## Local Components

### What to Make a Component
✓ **Make component:**
- Repeated elements (buttons, inputs)
- Icons (as master components)
- Cards with consistent structure
- Navigation items
- Form fields with labels

✗ **Don't make component:**
- One-off layouts
- Page-specific content
- Static text blocks
- Illustrations

### Component Properties
Use variants for:
- States (default, hover, active, focus, disabled)
- Sizes (small, default, large)
- Types (primary, secondary, tertiary)
- Boolean properties (icon: yes/no, loading: yes/no)

**Variant Naming:**
```
State = Default / Hover / Active / Focus / Disabled
Size = Small / Default / Large
Type = Primary / Secondary / Tertiary
HasIcon = Yes / No
IconPosition = Left / Right
```

---

## Design Tokens in Figma

### Use Variables
Set up variables for:
- Colors (all semantic and raw tokens)
- Spacing (all spacing scale values)
- Typography (sizes, weights, line heights)
- Border radius
- Opacity

**Variable Naming:**
```
/colors/orange/500
/spacing/4
/typography/h1/size
/radius/4
```

### Apply Consistently
- All colors use color variables
- All spacing uses spacing variables
- All type uses typography variables
- No hardcoded values

---

## Annotations

### When to Add Annotations
- Complex spacing relationships
- Non-obvious usage patterns
- Component composition
- Responsive behavior
- State triggers

### Annotation Style
```
┌─────────────────────────────────────────┐
│ Card                                    │
│                                         │
│  Padding: 16px ─┐                       │
│                │                       │
│  [Content]     │                       │
│                │                       │
│                └─ Min-width: 280px     │
└─────────────────────────────────────────┘

Usage: Wrap related content. Can be nested
max 2 levels deep.
```

### Don't Over-Annotate
- Don't label obvious things
- Don't repeat token names
- Don't clutter the canvas
- Annotate only what needs explanation

---

## Responsive Design

### Show Breakpoints
For each pattern, show:
- **Mobile**: 375px (iPhone SE)
- **Tablet**: 768px (iPad)
- **Desktop**: 1024px+ (standard desktop)

### Layout
```
┌────────────────────────────────────────────────────┐
│ Pattern: Form Layout                               │
│                                                    │
│  Mobile (375px)    Tablet (768px)    Desktop       │
│  ┌──────────┐      ┌──────────────┐   ┌────────┐  │
│  │          │      │              │   │        │  │
│  │          │      │              │   │        │  │
│  └──────────┘      └──────────────┘   └────────┘  │
└────────────────────────────────────────────────────┘
```

---

## Grid & Layout

### Show Grid Guides
Enable layout grid for:
- Page layouts
- Card grids
- Form layouts
- Component compositions

### Grid Settings
```
Columns: 12
Width: 64px
Gutter: 24px
Margins: 32px (desktop), 16px (mobile)
```

---

## Handoff to Engineers

### Inspect Panel
Ensure all properties are:
- Named clearly
- Using variables/tokens
- Have semantic meaning
- Are accessible (contrast, labels)

### Export Assets
- SVG for icons
- 2x, 3x PNG for raster images (if needed)
- Compress exports

### Dev Links
- Link components to documentation
- Link to token names
- Include usage notes in description

---

## Best Practices

### DO
- Name everything clearly
- Use variants systematically
- Organize layers with folders
- Apply design token variables
- Show all states
- Include responsive views
- Add annotations where needed
- Keep components atomic

### DON'T
- Create deep layer hierarchies
- Use duplicate frames (make components)
- Hardcode values (use variables)
- Mix naming conventions
- Hide states (show them side-by-side)
- Create one-offs for repeated patterns
- Overload with too many variants
- Make components too specific

---

## File Maintenance

### Regular Review
- [ ] Remove unused components
- [ ] Update broken instances
- [ ] Sync with documentation
- [ ] Check token consistency
- [ ] Archive old patterns

### Version Control
- Major versions: breaking changes
- Minor versions: new components
- Patches: bug fixes, updates

---

## Onboarding Checklist

For new designers joining the project:
- [ ] Shared this Figma organization guide
- [ ] Walked through page structure
- [ ] Explained component system
- [ ] Demonstrated variable usage
- [ ] Showed annotation patterns
- [ ] Linked to documentation
- [ ] Provided component library access
