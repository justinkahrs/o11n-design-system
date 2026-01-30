# o11n Component States & Variants

## Philosophy
Every component must have all states defined. Consistency builds trust. No state is left undefined.

---

## Universal States

All interactive components share these states:

### State Definitions
| State | Description | Trigger |
|-------|-------------|---------|
| **Default** | Resting state | Component is rendered |
| **Hover** | Mouse over cursor | User hovers |
| **Active** | Being pressed | Mouse/touch down |
| **Focus** | Keyboard navigation | Tab or click focus |
| **Disabled** | Unavailable | Disabled attribute |
| **Loading** | In progress | Async operation |
| **Error** | Validation failed | Error state |
| **Success** | Validation passed | Success state |

### Universal Focus Style
```css
:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
  border-radius: 3px;
}

/* Focus within containers */
.focus-within:focus-within {
  border-color: var(--color-orange-500);
  box-shadow: 0 0 0 3px rgba(255, 152, 0, 0.15);
}
```

---

## Buttons

### Primary Button

All states must be defined:

```css
/* Default */
.btn-primary {
  background: var(--color-orange-500);
  color: var(--color-text-inverse);
  border: none;
  padding: 8px 12px;
  font-weight: 600;
}

/* Hover */
.btn-primary:hover {
  background: var(--color-orange-600);
}

/* Active */
.btn-primary:active {
  background: var(--color-orange-700);
  transform: translateY(1px);
}

/* Focus */
.btn-primary:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.btn-primary:disabled {
  background: var(--color-orange-300);
  opacity: 0.4;
  cursor: not-allowed;
  transform: none;
}

/* Loading */
.btn-primary.loading {
  background: var(--color-orange-600);
  cursor: wait;
  position: relative;
}
```

**Sizes:**
- Small: 6px padding, 13px font
- Default: 8px padding, 14px font
- Large: 10px padding, 16px font

### Secondary Button

```css
/* Default */
.btn-secondary {
  background: transparent;
  color: var(--color-text-primary);
  border: 1px solid var(--color-border-default);
}

/* Hover */
.btn-secondary:hover {
  background: var(--color-bg-hover);
  border-color: var(--color-border-strong);
}

/* Active */
.btn-secondary:active {
  background: var(--color-bg-active);
  transform: translateY(1px);
}

/* Focus */
.btn-secondary:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.btn-secondary:disabled {
  color: var(--color-text-muted);
  border-color: var(--color-border-disabled);
  cursor: not-allowed;
  background: transparent;
}
```

### Tertiary (Ghost) Button

```css
/* Default */
.btn-tertiary {
  background: transparent;
  color: var(--color-text-primary);
  border: none;
}

/* Hover */
.btn-tertiary:hover {
  background: var(--color-bg-hover);
}

/* Active */
.btn-tertiary:active {
  background: var(--color-bg-active);
}

/* Focus */
.btn-tertiary:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: -2px;
}

/* Disabled */
.btn-tertiary:disabled {
  color: var(--color-text-muted);
  background: transparent;
  cursor: not-allowed;
}
```

### Destructive Button

```css
/* Default */
.btn-destructive {
  background: var(--color-error-border);
  color: var(--color-text-primary);
  border: none;
}

/* Hover */
.btn-destructive:hover {
  background: #D32F2F;
}

/* Active */
.btn-destructive:active {
  background: var(--color-error-border);
  transform: translateY(1px);
}

/* Focus */
.btn-destructive:focus-visible {
  outline: 2px solid var(--color-error-border);
  outline-offset: 2px;
}

/* Disabled */
.btn-destructive:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  transform: none;
}
```

### Icon-Only Button

```css
/* Default */
.btn-icon {
  background: transparent;
  color: var(--color-text-secondary);
  border: none;
  padding: 8px;
  width: 32px;
  height: 32px;
}

/* Hover */
.btn-icon:hover {
  background: var(--color-bg-hover);
  color: var(--color-text-primary);
}

/* Active */
.btn-icon:active {
  background: var(--color-bg-active);
}

/* Focus */
.btn-icon:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.btn-icon:disabled {
  color: var(--color-text-muted);
  background: transparent;
  cursor: not-allowed;
}
```

---

## Inputs

### Text Input

All states defined:

```css
/* Default */
.input {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  color: var(--color-text-primary);
  padding: 8px 12px;
  font-size: 14px;
}

/* Hover */
.input:hover {
  border-color: var(--color-border-strong);
}

/* Focus */
.input:focus {
  border-color: var(--color-border-focus);
  border-width: 2px;
  padding: 7px 11px; /* Adjust for 2px border */
  box-shadow: 0 0 0 3px rgba(255, 152, 0, 0.15);
}

/* Disabled */
.input:disabled {
  background: var(--color-bg-disabled);
  border-color: var(--color-border-disabled);
  color: var(--color-text-muted);
  cursor: not-allowed;
}

/* Error */
.input.error {
  border-color: var(--color-border-error);
}

.input.error:focus {
  border-color: var(--color-border-error);
  box-shadow: 0 0 0 3px rgba(229, 115, 115, 0.15);
}

/* Success */
.input.success {
  border-color: var(--color-border-success);
}
```

**States:**
- Default: gray border
- Hover: darker border
- Focus: orange border + glow
- Disabled: muted border + background
- Error: red border + glow
- Success: green border

### Textarea

```css
/* Inherits all input states */
.textarea {
  min-height: 80px;
  resize: vertical;
}
```

### Search Input

```css
/* Default */
.input-search {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  padding: 8px 12px 8px 36px; /* Space for icon */
  background-image: url('search-icon.svg');
  background-position: 12px center;
  background-repeat: no-repeat;
}

/* Hover */
.input-search:hover {
  border-color: var(--color-border-strong);
}

/* Focus */
.input-search:focus {
  border-color: var(--color-border-focus);
  box-shadow: 0 0 0 3px rgba(255, 152, 0, 0.15);
}

/* Disabled */
.input-search:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

---

## Selection Controls

### Checkbox

```css
/* Default */
.checkbox {
  width: 16px;
  height: 16px;
  border: 1px solid var(--color-border-default);
  background: var(--color-bg-elevated);
  border-radius: 3px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Hover */
.checkbox:hover {
  border-color: var(--color-border-strong);
}

/* Checked */
.checkbox.checked {
  background: var(--color-orange-500);
  border-color: var(--color-orange-500);
}

/* Focus */
.checkbox:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.checkbox:disabled {
  background: var(--color-bg-disabled);
  border-color: var(--color-border-disabled);
  cursor: not-allowed;
}

/* Disabled + Checked */
.checkbox:disabled.checked {
  background: var(--color-orange-300);
  border-color: var(--color-orange-300);
}

/* Indeterminate */
.checkbox.indeterminate {
  background: var(--color-orange-500);
  border-color: var(--color-orange-500);
}
```

**States:**
- Unchecked: empty, gray border
- Checked: filled orange
- Indeterminate: orange with dash
- Hover: darker border
- Focus: orange ring
- Disabled: muted colors

### Radio Button

```css
/* Default */
.radio {
  width: 16px;
  height: 16px;
  border: 1px solid var(--color-border-default);
  background: var(--color-bg-elevated);
  border-radius: 50%;
  cursor: pointer;
  position: relative;
}

/* Hover */
.radio:hover {
  border-color: var(--color-border-strong);
}

/* Checked */
.radio.checked::after {
  content: '';
  width: 8px;
  height: 8px;
  background: var(--color-orange-500);
  border-radius: 50%;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Focus */
.radio:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.radio:disabled {
  border-color: var(--color-border-disabled);
  cursor: not-allowed;
}

/* Disabled + Checked */
.radio:disabled.checked::after {
  background: var(--color-orange-300);
}
```

### Switch / Toggle

```css
/* Default */
.switch {
  width: 40px;
  height: 24px;
  background: var(--color-border-default);
  border-radius: 12px;
  position: relative;
  cursor: pointer;
  transition: background 0.15s ease;
}

/* Handle (default) */
.switch::after {
  content: '';
  width: 18px;
  height: 18px;
  background: #FFFFFF;
  border-radius: 50%;
  position: absolute;
  top: 3px;
  left: 3px;
  transition: transform 0.15s ease;
}

/* Hover */
.switch:hover {
  background: var(--color-border-strong);
}

/* Checked (On) */
.switch.checked {
  background: var(--color-orange-500);
}

.switch.checked::after {
  transform: translateX(16px);
}

/* Focus */
.switch:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}

/* Disabled */
.switch:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Disabled + Checked */
.switch:disabled.checked {
  background: var(--color-orange-300);
}
```

**States:**
- Off: gray track, handle left
- On: orange track, handle right
- Hover: darker track
- Focus: orange ring
- Disabled: 40% opacity

---

## Navigation

### Sidebar Item

```css
/* Default */
.sidebar-item {
  padding: 8px 12px;
  color: var(--color-text-secondary);
  border-radius: 4px;
  cursor: pointer;
}

/* Hover */
.sidebar-item:hover {
  background: var(--color-bg-hover);
  color: var(--color-text-primary);
}

/* Active (selected) */
.sidebar-item.active {
  background: var(--color-bg-hover);
  color: var(--color-text-primary);
  font-weight: 600;
}

/* Focus */
.sidebar-item:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: -2px;
}

/* Disabled */
.sidebar-item:disabled {
  color: var(--color-text-muted);
  cursor: not-allowed;
}
```

### Tree View Item

```css
/* Default */
.tree-item {
  padding: 4px 8px;
  color: var(--color-text-primary);
  cursor: pointer;
  border-radius: 3px;
}

/* Hover */
.tree-item:hover {
  background: var(--color-bg-hover);
}

/* Selected */
.tree-item.selected {
  background: rgba(85, 122, 85, 0.15); /* Olive tint */
  color: var(--color-olive-400);
}

/* Focus */
.tree-item:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: -2px;
}

/* Expanded */
.tree-item.expanded > .toggle-icon {
  transform: rotate(90deg);
}
```

### Tabs

```css
/* Default */
.tab {
  padding: 8px 12px;
  color: var(--color-text-secondary);
  border-bottom: 2px solid transparent;
  cursor: pointer;
}

/* Hover */
.tab:hover {
  color: var(--color-text-primary);
  background: var(--color-bg-hover);
}

/* Active */
.tab.active {
  color: var(--color-orange-500);
  border-bottom-color: var(--color-orange-500);
}

/* Focus */
.tab:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: -4px;
}

/* Disabled */
.tab:disabled {
  color: var(--color-text-muted);
  cursor: not-allowed;
}
```

---

## Menus

### Dropdown Menu Item

```css
/* Default */
.menu-item {
  padding: 8px 12px;
  color: var(--color-text-primary);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

/* Hover */
.menu-item:hover {
  background: var(--color-bg-hover);
}

/* Selected */
.menu-item.selected {
  background: var(--color-bg-hover);
  color: var(--color-orange-500);
}

/* Focus */
.menu-item:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: -2px;
  background: var(--color-bg-hover);
}

/* Disabled */
.menu-item:disabled {
  color: var(--color-text-muted);
  cursor: not-allowed;
}

/* Destructive */
.menu-item.destructive {
  color: var(--color-error-text);
}

.menu-item.destructive:hover {
  background: rgba(229, 115, 115, 0.1);
}
```

### Context Menu

Same states as dropdown menu, positioned at cursor.

---

## Feedback

### Tooltip

```css
/* Default */
.tooltip {
  background: var(--color-bg-elevated-2);
  border: 1px solid var(--color-border-default);
  padding: 8px;
  border-radius: 4px;
  max-width: 280px;
}

/* No hover states - appears on hover/trigger */
```

### Toast / Notification

```css
/* Default */
.toast {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  padding: 12px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
}

/* Info */
.toast.info {
  border-color: var(--color-info-border);
}

/* Success */
.toast.success {
  border-color: var(--color-border-success);
}

/* Warning */
.toast.warning {
  border-color: var(--color-warning-border);
}

/* Error */
.toast.error {
  border-color: var(--color-border-error);
}

/* Dismissible */
.toast.dismissible {
  cursor: pointer;
}

.toast.dismissible:hover {
  border-color: var(--color-border-strong);
}
```

### Inline Message

```css
/* Default */
.inline-message {
  padding: 8px 12px;
  border-radius: 4px;
  display: flex;
  align-items: flex-start;
  gap: 8px;
}

/* Info */
.inline-message.info {
  background: var(--color-info-bg);
  border-left: 3px solid var(--color-info-border);
}

/* Success */
.inline-message.success {
  background: var(--color-success-bg);
  border-left: 3px solid var(--color-border-success);
}

/* Warning */
.inline-message.warning {
  background: var(--color-warning-bg);
  border-left: 3px solid var(--color-warning-border);
}

/* Error */
.inline-message.error {
  background: var(--color-error-bg);
  border-left: 3px solid var(--color-border-error);
}
```

### Empty State

```css
/* Default */
.empty-state {
  padding: 48px 24px;
  text-align: center;
  color: var(--color-text-secondary);
}

.empty-state-icon {
  margin-bottom: 16px;
  opacity: 0.5;
}

.empty-state-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
  color: var(--color-text-primary);
}

.empty-state-description {
  font-size: 14px;
  margin-bottom: 16px;
}
```

---

## Containers

### Card

```css
/* Default */
.card {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  border-radius: 6px;
  padding: 16px;
}

/* Hover (if interactive) */
.card.interactive:hover {
  border-color: var(--color-border-strong);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

/* Active (if clickable) */
.card.interactive:active {
  transform: translateY(1px);
}

/* Focus */
.card.focusable:focus-visible {
  outline: 2px solid var(--color-orange-500);
  outline-offset: 2px;
}
```

### Modal

```css
/* Backdrop */
.modal-backdrop {
  background: rgba(10, 10, 10, 0.85);
  position: fixed;
  inset: 0;
}

/* Modal */
.modal {
  background: var(--color-bg-elevated);
  border: 1px solid var(--color-border-default);
  border-radius: 8px;
  padding: 24px;
  max-width: 560px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.6);
}

/* Focus trap */
.modal:focus-within {
  border-color: var(--color-orange-500);
}
```

### Drawer

```css
/* Drawer */
.drawer {
  background: var(--color-bg-elevated);
  border-right: 1px solid var(--color-border-default);
  width: 280px;
  height: 100%;
}

/* Closed state */
.drawer.closed {
  transform: translateX(-100%);
}

/* Open state */
.drawer.open {
  transform: translateX(0);
}
```

---

## Loading States

### Spinner

```css
.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid var(--color-border-default);
  border-top-color: var(--color-orange-500);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

### Skeleton Loading

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-bg-elevated) 0%,
    var(--color-bg-hover) 50%,
    var(--color-bg-elevated) 100%
  );
  background-size: 200% 100%;
  animation: skeleton 1.5s ease-in-out infinite;
  border-radius: 3px;
}

@keyframes skeleton {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## Best Practices

### DO
- Define all states for every component
- Use consistent hover/active patterns
- Always include focus states for accessibility
- Show disabled states clearly
- Provide loading feedback for async actions
- Use semantic colors for error/success/warning

### DON'T
- Leave any state undefined
- Use hover as the only interaction feedback
- Forget focus states for keyboard users
- Mix metaphors (e.g., gray button for primary action)
- Overuse animation—keep it subtle
- Create one-off state patterns

---

## State Checklist

For every new component, verify:

- [ ] Default state
- [ ] Hover state
- [ ] Active state
- [ ] Focus state (keyboard accessible)
- [ ] Disabled state
- [ ] Loading state (if applicable)
- [ ] Error state (if applicable)
- [ ] Success state (if applicable)
- [ ] All variants (size, color, type)
