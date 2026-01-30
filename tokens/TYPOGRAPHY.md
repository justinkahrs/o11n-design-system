# o11n Typography System

## Philosophy
Strong typographic hierarchy with clear intention. Typography and spacing do the work—decoration doesn't exist.

## Font Families

### Sans Serif (Primary)
**Inter** or **IBM Plex Sans** — Modern grotesk/neo-grotesk with excellent legibility

```css
font-family: 'Inter', 'IBM Plex Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Monospace (Code & Technical)
**JetBrains Mono** or **Fira Code** — Optimized for code, file trees, and metadata

```css
font-family: 'JetBrains Mono', 'Fira Code', 'SF Mono', 'Consolas', monospace;
```

---

## Type Scale

### Display Sizes
For hero sections, large headers, and emphasis moments.

| Token | Size | Line-height | Letter-spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `font-size-display-2xl` | 56px | 1.1 | -2% | 600 | Page titles, hero |
| `font-size-display-xl` | 48px | 1.15 | -1% | 600 | Section headers |
| `font-size-display-lg` | 40px | 1.2 | 0 | 600 | Large emphasis |

### Headings
Clear hierarchy for content structure.

| Token | Size | Line-height | Letter-spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `font-size-h1` | 32px | 1.25 | 0 | 600 | Page title |
| `font-size-h2` | 24px | 1.3 | 0 | 600 | Section header |
| `font-size-h3` | 20px | 1.35 | 0 | 600 | Subsection header |
| `font-size-h4` | 18px | 1.4 | 0 | 600 | Component header |

### Body
Optimized for long sessions and readability.

| Token | Size | Line-height | Letter-spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `font-size-body-lg` | 16px | 1.5 | 0 | 400 | Emphasized body |
| `font-size-body` | 14px | 1.5 | 0 | 400 | Default body text |
| `font-size-body-sm` | 13px | 1.5 | 0 | 400 | Compact body |

### Small / Meta
For metadata, captions, and supporting information.

| Token | Size | Line-height | Letter-spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `font-size-caption` | 12px | 1.4 | 0 | 400 | Caption, label |
| `font-size-overline` | 11px | 1.4 | 0.05em | 600 | Overline, category |
| `font-size-code` | 13px | 1.5 | 0 | 400 | Code blocks |

### Monospace
For code, file paths, and technical content.

| Token | Size | Line-height | Letter-spacing | Weight | Usage |
|-------|------|-------------|----------------|--------|-------|
| `font-size-mono-lg` | 14px | 1.5 | 0 | 400 | Large code |
| `font-size-mono` | 13px | 1.5 | 0 | 400 | Default code |
| `font-size-mono-sm` | 12px | 1.4 | 0 | 400 | Small code |

---

## Font Weights

| Token | Value | Usage |
|-------|-------|-------|
| `font-weight-light` | 300 | Rarely used—avoid |
| `font-weight-regular` | 400 | Body text, default |
| `font-weight-medium` | 500 | Emphasized body |
| `font-weight-semibold` | 600 | Headings, buttons |
| `font-weight-bold` | 700 | Strong emphasis |

**Usage notes:**
- Semibold (600) is the default for all headings
- Use weight shifts sparingly—prefer size changes
- Never use light weight (300) for body text

---

## Letter Spacing

| Token | Value | Usage |
|-------|-------|-------|
| `letter-spacing-tight` | -0.02em | Large display text |
| `letter-spacing-normal` | 0 | Default |
| `letter-spacing-wide` | 0.05em | Overline, small caps |

---

## Line Height

| Token | Value | Usage |
|-------|-------|-------|
| `line-height-tight` | 1.1 | Display text |
| `line-height-snug` | 1.25 | Headings |
| `line-height-normal` | 1.5 | Body text |
| `line-height-relaxed` | 1.75 | Long-form content |

---

## Text Styles

### Body Large
```css
font-size: var(--font-size-body-lg);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Lead paragraphs, introductions

### Body Default
```css
font-size: var(--font-size-body);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Standard body text

### Body Small
```css
font-size: var(--font-size-body-sm);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Compact lists, secondary content

### Code Inline
```css
font-family: var(--font-family-mono);
font-size: var(--font-size-mono);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
color: var(--color-text-primary);
background: var(--color-bg-elevated-2);
padding: 0.125rem 0.375rem;
border-radius: 3px;
```
Usage: Inline code, technical terms

### Code Block
```css
font-family: var(--font-family-mono);
font-size: var(--font-size-mono);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
color: var(--color-text-primary);
background: var(--color-bg-elevated-2);
padding: 1rem;
border-radius: 6px;
overflow-x: auto;
```
Usage: Multi-line code blocks

### H1
```css
font-size: var(--font-size-h1);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-snug);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Page titles

### H2
```css
font-size: var(--font-size-h2);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-snug);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Major sections

### H3
```css
font-size: var(--font-size-h3);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-snug);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Subsections

### H4
```css
font-size: var(--font-size-h4);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-snug);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-primary);
```
Usage: Component headers, card titles

### Overline
```css
font-size: var(--font-size-overline);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-wide);
text-transform: uppercase;
color: var(--color-text-secondary);
```
Usage: Categories, metadata labels

### Caption
```css
font-size: var(--font-size-caption);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-normal);
color: var(--color-text-secondary);
```
Usage: Image captions, form labels, helper text

---

## Text Alignment

| Token | Value | Usage |
|-------|-------|-------|
| `text-left` | left | Default for LTR |
| `text-center` | center | Headings, short text |
| `text-right` | right | Numbers, dates (RTL contexts) |
| `text-justify` | justify | Long-form columns only |

---

## Text Transform

| Token | Value | Usage |
|-------|-------|-------|
| `uppercase` | uppercase | Overlines, badges (rare) |
| `lowercase` | lowercase | Never use |
| `capitalize` | capitalize | Never use |
| `none` | none | Default |

**Rule:** Use uppercase sparingly and only for overlines or small badges. Never for body text or headings.

---

## Text Decoration

| Token | Value | Usage |
|-------|-------|-------|
| `underline` | underline | Links on hover |
| `none` | none | Default (links) |

**Links:**
- Default: no underline, orange color
- Hover: underline appears
- Focus: orange underline + focus ring

---

## Vertical Rhythm

Maintain consistent vertical spacing using the 4px base:

```css
/* Spacing scale aligns with line heights */
margin-bottom: var(--space-4);  /* 16px - body text */
margin-bottom: var(--space-6);  /* 24px - H3 */
margin-bottom: var(--space-8);  /* 32px - H2 */
margin-bottom: var(--space-12); /* 48px - H1 */
```

---

## Responsive Typography

### Mobile (< 768px)
- Display 2XL: 40px
- Display XL: 36px
- H1: 28px
- H2: 22px
- H3: 18px
- Body: 14px (unchanged)

### Tablet (768px - 1024px)
- Display 2XL: 48px
- Display XL: 42px
- H1: 30px
- H2: 24px
- H3: 20px

### Desktop (> 1024px)
- Use full scale as defined above

---

## Typography in Components

### Buttons
```css
/* Primary/Secondary/Destructive */
font-size: var(--font-size-body);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-normal);
letter-spacing: var(--letter-spacing-normal);
```

### Inputs
```css
font-size: var(--font-size-body);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
```

### Labels
```css
font-size: var(--font-size-caption);
font-weight: var(--font-weight-semibold);
line-height: var(--line-height-normal);
text-transform: none;
color: var(--color-text-primary);
```

### Helper Text
```css
font-size: var(--font-size-caption);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
color: var(--color-text-secondary);
```

### Navigation Items
```css
font-size: var(--font-size-body);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
```

### Tree View / File Names
```css
font-family: var(--font-family-mono);
font-size: var(--font-size-body-sm);
font-weight: var(--font-weight-regular);
line-height: var(--line-height-normal);
```

---

## Best Practices

### DO
- Use semibold (600) for all headings
- Maintain consistent line heights (1.5 for body)
- Use monospace for all technical content
- Scale by size, not weight
- Test readability at all sizes
- Respect the hierarchy—don't skip levels

### DON'T
- Use light weight (300)
- Overuse uppercase or bold
- Mix multiple font families
- Use display sizes for body text
- Create custom sizes outside the scale
- Use italic for emphasis (prefer bold or semibold)

---

## Icon + Text Combinations

When pairing icons with text:

| Icon Size | Text Size | Alignment |
|-----------|-----------|-----------|
| 16px | 14px (body) | Center vertical |
| 20px | 16px (body-lg) | Center vertical |
| 24px | 18px+ | Center vertical |

Spacing between icon and text: `var(--space-2)` (8px)

---

## Truncation

For text that may overflow:

```css
/* Single line truncation */
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;

/* Multi-line truncation (2 lines) */
display: -webkit-box;
-webkit-line-clamp: 2;
-webkit-box-orient: vertical;
overflow: hidden;
```

Usage: File names, card titles, metadata fields
