# Figma Quick Start Guide

Ready to build the o11n design system in Figma? Follow these steps.

---

## Step 1: Create the Figma File

1. **Create new file** in Figma
2. **Name it**: "o11n Design System"
3. **Create 4 pages** (in this order):
   - Foundations
   - Components
   - Component States
   - Patterns

---

## Step 2: Set Up Figma Variables

### Open Variables Panel
- Mac: `Cmd + Opt + Shift + V`
- Windows: `Ctrl + Alt + Shift + V`

### Create Collections

**Collection 1: Colors**

Create variable groups:

```
📁 Colors/
  📁 orange/
    $50 = #FFF4E5
    $100 = #FFE0B2
    $200 = #FFCC80
    $300 = #FFB74D
    $400 = #FFA726
    $500 = #FF9800  ← Primary
    $600 = #FB8C00
    $700 = #F57C00
    $800 = #EF6C00
    $900 = #E65100

  📁 olive/
    $50 = #E8F0E8
    $100 = #C5D6C5
    $200 = #A3BCA3
    $300 = #81A281
    $400 = #6B8E6B
    $500 = #557A55  ← Secondary
    $600 = #446744
    $700 = #385638
    $800 = #2B422B
    $900 = #1E2D1E

  📁 bg/
    $primary = #0A0A0A
    $elevated = #141414
    $elevated-2 = #1C1C1C
    $hover = #222222
    $active = #2A2A2A

  📁 border/
    $subtle = #2A2A2A
    $default = #3A3A3A
    $strong = #4A4A4A
    $focus = #FF9800
    $error = #E57373
    $success = #557A55

  📁 text/
    $primary = #E8E8E8
    $secondary = #A0A0A0
    $muted = #6A6A6A
```

**Collection 2: Spacing**

```
📁 Spacing/
  $0 = 0px
  $1 = 4px
  $2 = 8px
  $3 = 12px
  $4 = 16px
  $5 = 20px
  $6 = 24px
  $8 = 32px
  $12 = 48px
```

**Collection 3: Typography**

```
📁 Font Sizes/
  $display-2xl = 56
  $display-xl = 48
  $h1 = 32
  $h2 = 24
  $h3 = 20
  $h4 = 18
  $body-lg = 16
  $body = 14
  $caption = 12

📁 Font Weights/
  $regular = 400
  $semibold = 600
```

---

## Step 3: Build Foundations Page

### Color System Frame

1. Create a frame: "Color System"
2. Add section headers (Primary, Secondary, Neutrals, Semantic)
3. Create color swatches (80x80px rectangles)
4. Apply color variables to fills
5. Add text labels below each swatch

**Tip:** Select all swatches → Create component

### Typography Scale Frame

1. Create a frame: "Typography"
2. Add text layers for each size
3. Apply font size variables
4. Set font weight to semibold for headings
5. Show sample text for each size

### Spacing Scale Frame

1. Create a frame: "Spacing Scale"
2. Create visual ladder using rectangles
3. Apply spacing variables to widths/heights
4. Label with token names and pixel values

---

## Step 4: Create First Component (Button)

### Master Button Component

1. **Create button rectangle**
   - Width: 120px
   - Height: 36px
   - Fill: `$orange-500` variable
   - Radius: 4px
   - Padding: 8px vertical, 12px horizontal

2. **Add text label**
   - Font: Inter
   - Size: 14px
   - Weight: Semibold
   - Color: White (#E8E8E8)

3. **Create component**
   - Select button and text
   - Right-click → Create component
   - Name: `Button / Primary`

### Add Button Variants

1. **Select component** → Open properties panel
2. **Add variant properties**:
   - Type: Primary / Secondary / Tertiary / Destructive
   - State: Default / Hover / Active / Focus / Disabled
   - Size: Small / Default / Large

3. **Create all combinations**:
   - Duplicate for each variant
   - Update colors and styles
   - Use variables for all values

### Button State Values

| Variant | Background | Border | Text |
|---------|-----------|--------|------|
| Primary | $orange-500 | none | white |
| Primary Hover | $orange-600 | none | white |
| Primary Disabled | $orange-300 (40% opacity) | none | white |

---

## Step 5: Build Component Library Order

### Phase 1: Actions
- [ ] Button (all types and states)
- [ ] Button Group

### Phase 2: Inputs
- [ ] Text Input
- [ ] Textarea
- [ ] Search Input
- [ ] Number Input

### Phase 3: Selection
- [ ] Checkbox
- [ ] Radio
- [ ] Switch

### Phase 4: Navigation
- [ ] Sidebar Item
- [ ] Tree View Item
- [ ] Tabs
- [ ] Breadcrumbs

### Phase 5: Menus
- [ ] Dropdown Menu
- [ ] Context Menu
- [ ] Select Input

### Phase 6: Feedback
- [ ] Tooltip
- [ ] Toast
- [ ] Inline Message
- [ ] Empty State

### Phase 7: Containers
- [ ] Card
- [ ] Panel
- [ ] Modal
- [ ] Drawer

---

## Step 6: Document Your Components

### Add Descriptions

1. Select component
2. Open Design panel (right sidebar)
3. Add description with:
   - Usage guidelines
   - Accessibility notes
   - Links to documentation

**Example:**
```
Primary button for main actions.
Min-width: 120px
Focus ring: 2px orange, 2px offset
See: components/STATES.md
```

---

## Step 7: Create Component States Page

For each component, create a frame showing all states:

```
┌─────────────────────────────────────────┐
│ Button - All States                     │
├─────────────────────────────────────────┤
│                                         │
│ [Default] [Hover] [Active] [Focus]     │
│                                         │
│ [Disabled]                              │
│                                         │
│ Sizes: [Small] [Default] [Large]       │
│                                         │
└─────────────────────────────────────────┘
```

**Tips:**
- Use instances of the master component
- Arrange horizontally for easy comparison
- Add labels for each state
- Include annotations for spacing/values

---

## Step 8: Publish as Library

1. **File → Library → Publish**
2. **Version**: 1.0.0
3. **Description**: "o11n Design System - Dark-mode first, terminal-adjacent"
4. **Review changes** → Click Publish

### Enable for Team

1. Open file → Share button
2. Invite team members
3. In their Figma: Enable library access
4. They can now use components in their files

---

## Common Tasks

### Add a New Component Variant

1. Open master component
2. Duplicate instance
3. Modify properties
4. Add to variant set

### Update a Token

1. Open Variables panel
2. Find variable
3. Update value
4. All using components update automatically

### Check Accessibility

1. Install "A11y" plugin
2. Select component
3. Check contrast ratios
4. Verify 4.5:1 minimum for text

### Export Component Code

1. Select component
2. Right-click → Copy as
3. Choose format (CSS, React, etc.)
4. Paste into code editor

---

## Keyboard Shortcuts

| Action | Mac | Windows |
|--------|-----|---------|
| Variables panel | `Cmd+Opt+Shift+V` | `Ctrl+Alt+Shift+V` |
| Create component | `Cmd+Opt+K` | `Ctrl+Alt+K` |
| Toggle fill | `Alt+F` | `Alt+F` |
| Toggle stroke | `Alt+B` | `Alt+B` |

---

## Plugins to Install

1. **Tokens Studio** - Design tokens management
2. **A11y** - Accessibility checking
3. **IconHub** - Icon library
4. **Stark** - Accessibility tools
5. **Rename It** - Batch layer renaming

---

## Next Steps

1. ✅ Create Figma file with 4 pages
2. ✅ Set up variables (colors, spacing, typography)
3. ✅ Build Foundations page
4. ✅ Create Button component with all variants
5. ⏳ Build remaining component library
6. ⏳ Create Component States page
7. ⏳ Build Pattern examples
8. ⏳ Publish as library

---

## Getting Help

- 📖 Read [FIGMA_SETUP_GUIDE.md](FIGMA_SETUP_GUIDE.md) for detailed instructions
- 🎨 Reference [tokens/](tokens/) for design token values
- 📐 See [components/STATES.md](components/STATES.md) for component state specifications
- 🔗 View [FIGMA.md](FIGMA.md) for organization guidelines

---

## Tips for Success

✅ **Do:**
- Use variables for everything
- Create all states upfront
- Name components clearly
- Document usage
- Test accessibility
- Think responsive

❌ **Don't:**
- Hardcode colors or spacing
- Skip states (define all!)
- Create duplicates (use variants)
- Forget to document
- Ignore accessibility
- Build only desktop views
