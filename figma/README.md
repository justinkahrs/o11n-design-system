# Figma Token Files

This directory contains design token JSON files that can be imported into Figma or used with design token tools.

## Files

### `tokens-colors.json`
Complete color system including:
- Primary palette (orange)
- Secondary palette (olive)
- Neutral colors (backgrounds, borders, text)
- Semantic colors (success, error, warning, info)

**Import into Figma:**
- Use Tokens Studio plugin
- Or import via Figma's Variables panel (manual)

### `tokens-typography.json`
Typography tokens including:
- Font families (sans and mono)
- Font sizes (display, headings, body, small/meta, mono)
- Font weights
- Line heights
- Letter spacing
- Composite text styles

### `tokens-spacing.json`
Spacing and sizing tokens including:
- Spacing scale (0-24, based on 4px units)
- Border radius values
- Icon sizing
- Component sizing (buttons, inputs)
- Z-index scale

## Using with Figma

### Method 1: Tokens Studio Plugin (Recommended)

1. Install [Tokens Studio](https://tokens.studio/) plugin
2. Open the plugin in Figma
3. Import JSON files
4. Apply tokens to your components

### Method 2: Figma Variables (Manual)

1. Open Variables panel (Mac: Cmd+Opt+Shift+V, Win: Ctrl+Alt+Shift+V)
2. Create variable collections matching the JSON structure
3. Manually enter values from the JSON files
4. Apply variables to component properties

### Method 3: Style Dictionary

If you're using Style Dictionary for code:

```bash
npm install style-dictionary
```

```javascript
// style-dictionary.config.js
module.exports = {
  source: ['figma/tokens-*.json'],
  platforms: {
    css: {
      transformGroup: 'css',
      buildPath: 'build/css/',
      files: [{
        destination: 'variables.css',
        format: 'css/variables'
      }]
    }
  }
};
```

## Token Naming Convention

Tokens follow a hierarchical naming structure:

```
category/subcategory/variant
```

Examples:
- `colors/orange/500`
- `colors/bg/primary`
- `font-sizes/body`
- `spacing/4`

## Token Types

- **color**: Hex color values
- **dimension**: Pixel values (spacing, sizing)
- **fontFamily**: Font family names
- **number**: Numeric values (weights, opacity, line-height)
- **typography**: Composite font properties

## Updating Tokens

When updating tokens:

1. Update the JSON files in this directory
2. Re-import into Tokens Studio or update Figma Variables
3. Update components to use new token values
4. Re-publish component library
5. Document breaking changes

## Token References

See main documentation:
- [COLOR.md](../tokens/COLOR.md) - Color system details
- [TYPOGRAPHY.md](../tokens/TYPOGRAPHY.md) - Typography system
- [SPACING.md](../tokens/SPACING.md) - Spacing and layout
