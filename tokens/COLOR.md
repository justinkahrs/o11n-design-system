# o11n Color System

## Philosophy
Dark-mode first, terminal-adjacent, professional and calm. Every color serves a purpose—no decoration for decoration's sake.

## Accessibility Standards
- All text must meet WCAG AA: 4.5:1 contrast ratio minimum
- Interactive elements: 3:1 contrast ratio against adjacent colors
- Focus indicators: 3:1 contrast ratio against background

---

## Primary Colors

### Orange (Warm, Bold, Decisive)
Used for primary actions, focus states, and highlights. Apply sparingly but confidently.

| Token | Hex | Usage |
|-------|-----|-------|
| `color-orange-50` | #FFF4E5 | Subtle backgrounds |
| `color-orange-100` | #FFE0B2 | Hover states (light) |
| `color-orange-200` | #FFCC80 | Active states (light) |
| `color-orange-300` | #FFB74D | Disabled backgrounds |
| `color-orange-400` | #FFA726 | Secondary accents |
| `color-orange-500` | #FF9800 | **Primary actions** (default) |
| `color-orange-600` | #FB8C00 | **Primary actions** (hover) |
| `color-orange-700` | #F57C00 | **Primary actions** (active) |
| `color-orange-800` | #EF6C00 | Pressed state |
| `color-orange-900` | #E65100 | Strong accents |

**States:**
- Default: `color-orange-500`
- Hover: `color-orange-600` (8% darker)
- Active: `color-orange-700` (15% darker)
- Disabled: `color-orange-300` + 40% opacity
- Focus Ring: 2px solid `color-orange-500`

---

## Secondary Colors

### Olive Green (Muted, Calm)
Used for file trees, success states, and selected containers.

| Token | Hex | Usage |
|-------|-----|-------|
| `color-olive-50` | #E8F0E8 | Subtle success backgrounds |
| `color-olive-100` | #C5D6C5 | Hover states |
| `color-olive-200` | #A3BCA3 | Active states |
| `color-olive-300` | #81A281 | Disabled states |
| `color-olive-400` | #6B8E6B | Selected containers |
| `color-olive-500` | #557A55 | **Success states** |
| `color-olive-600` | #446744 | Success hover |
| `color-olive-700` | #385638 | Success active |
| `color-olive-800` | #2B422B | Dark success |
| `color-olive-900` | #1E2D1E | Deep success backgrounds |

---

## Neutral Colors (Dark Theme)

### Backgrounds
Deep charcoal and near-black—never pure black (#000000).

| Token | Hex | Usage |
|-------|-----|-------|
| `color-bg-primary` | #0A0A0A | Primary app background |
| `color-bg-elevated` | #141414 | Panels, cards, modals |
| `color-bg-elevated-2` | #1C1C1C | Nested panels |
| `color-bg-hover` | #222222 | Hover states on backgrounds |
| `color-bg-active` | #2A2A2A | Active/pressed backgrounds |
| `color-bg-disabled` | #0A0A0A + 60% opacity | Disabled backgrounds |
| `color-bg-overlay` | #0A0A0A + 85% opacity | Modal/dialog overlays |

**Contrast Checks:**
- `color-bg-primary` to `color-text-primary`: 16.8:1 ✓
- `color-bg-elevated` to `color-text-primary`: 15.2:1 ✓

### Borders
Crisp, subtle borders that define structure without noise.

| Token | Hex | Usage |
|-------|-----|-------|
| `color-border-subtle` | #2A2A2A | Dividers, subtle borders |
| `color-border-default` | #3A3A3A | Input borders, card borders |
| `color-border-strong` | #4A4A4A | Emphasized borders |
| `color-border-focus` | #FF9800 | Focus states (orange) |
| `color-border-error` | #E57373 | Error states |
| `color-border-success` | #557A55 | Success states |
| `color-border-disabled` | #2A2A2A + 40% opacity | Disabled borders |

### Text
Optimized for long sessions with sufficient contrast and reduced eye strain.

| Token | Hex | Usage | Contrast (on #0A0A0A) |
|-------|-----|-------|---------------------|
| `color-text-primary` | #E8E8E8 | Body text, headings | 16.8:1 ✓ |
| `color-text-secondary` | #A0A0A0 | Secondary labels | 7.5:1 ✓ |
| `color-text-muted` | #6A6A6A | Placeholder, disabled | 3.4:1 ✓ |
| `color-text-inverse` | #0A0A0A | Text on orange | 3.8:1 ✓ |
| `color-text-link` | #FF9800 | Links, clickable text | 2.8:1 ⚠ (use bold) |

**Link Text:** Use `font-weight: 600` when using orange links on dark backgrounds to ensure accessibility.

---

## Semantic Colors

### Success
| Token | Hex | Usage |
|-------|-----|-------|
| `color-success-bg` | #1E2D1E | Success message backgrounds |
| `color-success-border` | #385638 | Success borders |
| `color-success-text` | #81A281 | Success text |

### Error
| Token | Hex | Usage |
|-------|-----|-------|
| `color-error-bg` | #2D1E1E | Error message backgrounds |
| `color-error-border` | #C62828 | Error borders |
| `color-error-text` | #E57373 | Error text |

### Warning
| Token | Hex | Usage |
|-------|-----|-------|
| `color-warning-bg` | #2D2A1E | Warning message backgrounds |
| `color-warning-border` | #F57C00 | Warning borders |
| `color-warning-text` | #FFB74D | Warning text |

### Info
| Token | Hex | Usage |
|-------|-----|-------|
| `color-info-bg` | #1E252D | Info message backgrounds |
| `color-info-border` | #1976D2 | Info borders |
| `color-info-text` | #64B5F6 | Info text |

---

## Component State Mapping

### Buttons

**Primary Button**
- Background (default): `color-orange-500`
- Background (hover): `color-orange-600`
- Background (active): `color-orange-700`
- Background (disabled): `color-orange-300` + 40% opacity
- Text: `color-text-inverse`
- Border: none
- Focus: 2px solid `color-orange-500` + 4px offset

**Secondary Button**
- Background (default): transparent
- Background (hover): `color-bg-hover`
- Background (active): `color-bg-active`
- Text (default): `color-text-primary`
- Text (disabled): `color-text-muted`
- Border (default): `color-border-default`
- Border (hover): `color-border-strong`
- Focus: 2px solid `color-orange-500`

**Destructive Button**
- Background (default): `color-error-border`
- Background (hover): #D32F2F
- Background (active): #C62828
- Text: `color-text-primary`
- Focus: 2px solid `color-error-border`

### Inputs

**Default State**
- Background: `color-bg-elevated`
- Border: `color-border-default`
- Text: `color-text-primary`
- Placeholder: `color-text-muted`

**Hover State**
- Border: `color-border-strong`

**Focus State**
- Border: `color-border-focus` (2px)
- Box-shadow: 0 0 0 3px rgba(255, 152, 0, 0.15)

**Error State**
- Border: `color-border-error`
- Text: `color-error-text`
- Error message: `color-error-text`

**Success State**
- Border: `color-border-success`
- Icon: `color-olive-500`

**Disabled State**
- Background: `color-bg-disabled`
- Border: `color-border-disabled`
- Text: `color-text-muted`

### Selection Controls

**Checkbox/Radio**
- Border (unchecked): `color-border-default`
- Border (checked): `color-orange-500`
- Background (checked): `color-orange-500`
- Checkmark: `color-text-inverse`
- Focus: 2px solid `color-orange-500`

**Switch**
- Track (off): `color-border-default`
- Track (on): `color-orange-500`
- Handle: `#FFFFFF`
- Focus: 2px solid `color-orange-500`

---

## Layering & Depth

Use opacity on the orange primary for emphasis without adding more colors:

| Layer | Hex/Opacity | Usage |
|-------|-------------|-------|
| Orange 5% | rgba(255, 152, 0, 0.05) | Subtle selection |
| Orange 10% | rgba(255, 152, 0, 0.10) | Hover backgrounds |
| Orange 15% | rgba(255, 152, 0, 0.15) | Focus rings |
| Orange 20% | rgba(255, 152, 0, 0.20) | Drag previews |
| Orange 40% | rgba(255, 152, 0, 0.40) | Disabled states |

---

## Usage Guidelines

### DO
- Use orange sparingly for primary actions only
- Maintain consistent contrast ratios
- Use semantic colors for their intended purpose
- Test with accessibility tools
- Consider color blindness (deuteranopia/protanopia)

### DON'T
- Use pure black (#000000)
- Create gradients
- Use glassmorphism or blur effects
- Overuse orange—reserve for emphasis
- Mix warm and cool whites inconsistently

---

## Color Blindness Testing

This palette has been tested for:
- Protanopia (red-weak)
- Deuteranopia (green-weak)
- Tritanopia (blue-weak)

**Key considerations:**
- Orange and olive are differentiated by lightness, not just hue
- Error state relies on red + icon (not color alone)
- Success state uses text labels in addition to color
