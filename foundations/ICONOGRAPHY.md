# o11n Iconography System

## Philosophy
Simple, geometric, consistent. Icons are technical and utilitarian, not playful.

No rounded, bouncy, or over-illustrated icons. Every icon serves a function.

---

## Icon Style

### Stroke & Fill
- **Stroke weight**: 1.5px (default), 2px (small icons)
- **Corner radius**: 2px (subtle, never fully rounded)
- **Style**: Outline (stroke) by default, fill only when semantically required

### Grid
- **Base grid**: 24x24px
- **Safe area**: 2px padding on all sides
- **Active area**: 20x20px for the icon itself

### Sizing Scale
| Token | Size | Usage |
|-------|------|-------|
| `icon-size-xs` | 12px | Tiny indicators |
| `icon-size-sm` | 16px | Inline text, buttons |
| `icon-size-md` | 20px | Default UI elements |
| `icon-size-lg` | 24px | Large buttons, headers |
| `icon-size-xl` | 32px | Feature emphasis |
| `icon-size-2xl` | 48px | Hero sections (rare) |

---

## Icon Categories

### Navigation
- Arrow left/right/up/down
- Chevron left/right/up/down
- Caret (dropdown)
- Menu (hamburger)
- More (vertical dots)
- External link

### Actions
- Add / Plus
- Remove / Minus
- Close / X
- Check / Checkmark
- Search
- Filter
- Sort
- Edit / Pencil
- Delete / Trash
- Copy
- Paste
- Cut
- Save
- Download
- Upload
- Share
- Refresh
- Settings / Gear

### Files & Folders
- File
- Folder
- Folder open
- Document
- Image
- Video
- Audio
- Archive/Zip
- Code
- File with specific format badges

### Status
- Success / Check circle
- Error / X circle
- Warning / Alert
- Info / Info circle
- Loading / Spinner
- Offline
- Online
- Syncing

### Communication
- Bell / Notification
- Mail / Email
- Chat / Message
- Comment
- At mention
- Hashtag
- Link

### Version Control
- Branch
- Pull request
- Merge
- Commit
- Diff
- Fork
- Star
- Issue/bug
- Tag

### Development
- Terminal / Console
- Code / Brackets
- Database
- API
- Cloud
- Server
- Lock / Secure
- Unlock
- Key
- Token
- Webhook

### User
- User / Person
- Users / Group
- Organization
- Account
- Profile
- Sign out / Log out

### UI Controls
- Eye / Show
- Eye off / Hide
- Expand
- Collapse
- Drag handle
- Grip
- More vertical
- More horizontal
- Calendar
- Clock / Time

---

## Icon Usage Guidelines

### Sizing Context

**With Text (Buttons, Labels)**
```
[16px icon] [14px text]
Gap: 8px
```

**With Text (Large Buttons)**
```
[20px icon] [16px text]
Gap: 8px
```

**Standalone (Buttons)**
```
[16px icon]
Button: 32x32px
```

**Standalone (Actions)**
```
[20px icon]
Button: 40x40px
```

### Color States

**Default**
```css
color: var(--color-text-secondary);
```

**Hover/Active**
```css
color: var(--color-text-primary);
```

**Muted/Disabled**
```css
color: var(--color-text-muted);
```

**Accent (Orange)**
```css
color: var(--color-orange-500);
```

**Semantic Colors**
```css
/* Success */
color: var(--color-olive-500);

/* Error */
color: var(--color-error-text);

/* Warning */
color: var(--color-warning-text);

/* Info */
color: var(--color-info-text);
```

---

## Icon Pairings

### Icon + Text (Horizontal)
```css
.icon-text {
  display: flex;
  align-items: center;
  gap: var(--space-2);  /* 8px */
}
```

**Examples:**
- Button with icon
- Menu item
- List item with icon
- Tree view item

### Icon + Badge
```css
.icon-badge {
  position: relative;
}

.icon-badge .badge {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 16px;
  height: 16px;
  padding: 0 4px;
  background: var(--color-error-border);
  color: white;
  font-size: 10px;
  font-weight: 600;
  border-radius: 8px;
}
```

### Icon Stack
```css
.icon-stack {
  position: relative;
  width: 24px;
  height: 24px;
}

.icon-stack .icon-back {
  position: absolute;
  top: 0;
  left: 0;
}

.icon-stack .icon-front {
  position: absolute;
  bottom: 0;
  right: 0;
}
```

---

## Icon Spinners

### Loading Spinner
```css
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.icon-spin {
  animation: spin 0.8s linear infinite;
}
```

**Usage:**
- Loading states
- Refresh action
- Sync action

---

## Icon Button Patterns

### Icon-Only Button
```css
.btn-icon {
  width: 32px;
  height: 32px;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-icon .icon {
  width: 16px;
  height: 16px;
}
```

### Button with Icon (Left)
```css
.btn-icon-left {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  flex-direction: row;
}

.btn-icon-left .icon {
  order: -1;
}
```

### Button with Icon (Right)
```css
.btn-icon-right {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  flex-direction: row;
}

.btn-icon-right .icon {
  order: 1;
}
```

---

## Icon in Context

### In Inputs
```css
.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  left: 12px;
  width: 16px;
  height: 16px;
  color: var(--color-text-muted);
  pointer-events: none;
}

.input-with-icon {
  padding-left: 36px;  /* 12px + 16px + 8px */
}
```

### In Status Indicators
```css
.status-icon {
  width: 16px;
  height: 16px;
  margin-right: 8px;
}

.status-success .status-icon {
  color: var(--color-olive-500);
}

.status-error .status-icon {
  color: var(--color-error-text);
}
```

### In Tree Views
```css
.tree-icon {
  width: 16px;
  height: 16px;
  margin-right: 8px;
  flex-shrink: 0;
}

.tree-chevron {
  width: 12px;
  height: 12px;
  margin-right: 4px;
  transition: transform var(--duration-fast) var(--ease-out);
}

.tree-item.expanded .tree-chevron {
  transform: rotate(90deg);
}
```

---

## Icon Guidelines

### DO
- Use consistent stroke weight (1.5px)
- Maintain 2px corner radius (never fully rounded)
- Use outline style by default
- Align to 24x24px grid
- Provide semantic meaning
- Include aria-label for accessibility
- Use consistent sizing contexts

### DON'T
- Use filled icons unless semantically required
- Create rounded, playful icons
- Mix stroke weights
- Use icons as decoration only
- Overuse icons—when in doubt, text first
- Create custom icons outside the system
- Use icons that compete for attention

---

## Accessibility

### ARIA Labels
```html
<!-- Icon-only button -->
<button aria-label="Close dialog">
  <svg class="icon icon-close"></svg>
</button>

<!-- Icon with text (no label needed) -->
<button>
  <svg class="icon icon-add"></svg>
  Add item
</button>
```

### Icon Fonts vs SVG
**Prefer inline SVG** for:
- Better accessibility
- Custom styling
- No flicker on load
- Smaller bundle (tree shaking)

**Use icon font only if:**
- Legacy system requirement
- Dynamic icon swapping (rare)

### Hidden Icons
```css
/* Visually hidden but accessible to screen readers */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

---

## Icon Library

### Recommended Libraries
- **Heroicons** (6px stroke variant)
- **Lucide** (stroke weight customizable)
- **Tabler Icons** (consistent 2px stroke)

Avoid:
- Feather Icons (too light)
- Material Icons (filled, not our style)
- Font Awesome (inconsistent styles)

### Custom Icons
When creating custom icons:
1. Start from 24x24px grid
2. Use 1.5px stroke
3. Maintain 2px corner radius
4. Keep it geometric
5. Test at small sizes
6. Ensure optical alignment

---

## Icon Testing

### Visual Testing Checklist
- [ ] Clear at 16px size
- [ ] Recognizable at 12px size
- [ ] Balanced optically
- [ ] Consistent stroke weight
- [ ] Consistent corner radius
- [ ] Works in dark mode
- [ ] Works with color variations

### Accessibility Testing
- [ ] Has aria-label if icon-only
- [ ] Screen reader announces correctly
- [ ] Keyboard accessible
- [ ] Has visible focus state
- [ ] Color contrast sufficient (4.5:1)
