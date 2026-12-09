<p align="center"><a href="https://boxicons.com"><img src="https://boxicons.com/apple-icon.png" width="64" alt="Boxicons"></a></p>

# Boxicons

**High quality icons for websites and apps.** Boxicons v4 has 2,141 icons drawn on a 24px grid: 1,789 icons in each of 7 packs (Basic, Filled, Duotone, Duotone Solid, Duotone Mix, Stroke, Stroke Duotone) plus 352 brand logos, in 7 corner styles and 5 weights.

- **Free:** 3,800+ icons (Basic, Filled and Brands, Regular style) for personal and commercial projects. No credit required. [Boxicons Free Licence](https://boxicons.com/pages/free-licence)
- **Pro:** every pack, style and weight (200,000+ variations), animated icons, badges and slashes, and your own icon library. [Pricing](https://boxicons.com/pricing)
- **AI agents:** connect Claude, Cursor, VS Code or Codex to the [Boxicons MCP server](https://boxicons.com/mcp) (`https://mcp.boxicons.com/mcp`) to find icons and write the code.

| Package | Install |
| --- | --- |
| React | `npm install @boxicons/react` |
| Vue | `npm install @boxicons/vue` |
| Svelte | `npm install @boxicons/svelte` |
| JavaScript (this repo) | `npm install @boxicons/js` |
| Icon font, CLI, plugins | [docs.boxicons.com](https://docs.boxicons.com) |

> The old unscoped `boxicons` npm package (v2) is no longer updated. Use the `@boxicons/*` packages above.

Browse icons: [boxicons.com/icons](https://boxicons.com/icons) · Docs: [docs.boxicons.com](https://docs.boxicons.com) · Compare: [vs Lucide](https://boxicons.com/compare/lucide), [vs Phosphor](https://boxicons.com/compare/phosphor)

---

# @boxicons/js

JavaScript library for Boxicons with full tree-shaking support. Inspired by [Lucide](https://lucide.dev/guide/packages/lucide).

## Installation

```bash
npm install @boxicons/js
# or
yarn add @boxicons/js
# or
pnpm add @boxicons/js
```

## Usage

### With ESModules (Recommended)

To reduce bundle size, @boxicons/js is built to be fully tree-shakable. The `getIcons` function will search for HTMLElements with the attribute `data-bx` and replace them with the SVG from the given icon name.

```html
<!-- Your HTML file -->
<i data-bx="menu"></i>
<i data-bx="arrow-right"></i>
<i data-bx="globe"></i>
```

```javascript
import { getIcons, Menu, ArrowRight, Globe } from '@boxicons/js';

// Recommended way, to include only the icons you need.
getIcons({
  icons: {
    Menu,
    ArrowRight,
    Globe
  }
});
```

### With unpkg (CDN)

```html
<!DOCTYPE html>
<body>
  <i data-bx="menu" class="my-class"></i>
  <i data-bx="home"></i>
  <i data-bx="alarm"></i>

  <script src="https://unpkg.com/@boxicons/js@latest"></script>
  <script>
    // When using CDN, all icons are available
    boxicons.getIcons({ icons: boxicons.icons });
  </script>
</body>
```

### Custom Element Binding

```javascript
import { createElement, Menu } from '@boxicons/js';

const menuIcon = createElement(Menu); // Returns HTMLElement (svg)

// Append HTMLElement in the DOM
const myApp = document.getElementById('app');
myApp.appendChild(menuIcon);
```

### Custom Element Binding with Custom Attributes

```javascript
import { createElement, Menu } from '@boxicons/js';

const menuIcon = createElement(Menu, {
  className: 'my-custom-class icon',
  fill: '#333',
  size: 'lg'
}); // Returns HTMLElement (svg)

// Append HTMLElement in the DOM
const myApp = document.getElementById('app');
myApp.appendChild(menuIcon);
```

## Advanced Usage

### Additional Options

In the `getIcons` function you can pass some extra parameters:

- `nameAttr` - adjust the attribute name to look for (default: `data-bx`)
- `attrs` - pass additional custom attributes to all icons
- `root` - provide a custom DOM element or shadow root to search within
- `inTemplates` - also replace icons inside `<template>` tags

```javascript
import { getIcons, Menu, Home } from '@boxicons/js';

getIcons({
  icons: { Menu, Home },
  attrs: {
    className: 'my-custom-class icon',
    fill: '#333'
  },
  nameAttr: 'data-bx',
  root: document.getElementById('app'),
  inTemplates: true
});
```

### Shadow DOM Support

You can use icons inside Shadow DOM by passing the shadow root as the `root` option:

```javascript
import { getIcons, Menu, Home } from '@boxicons/js';

// Create a custom element with shadow DOM
class MyComponent extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.innerHTML = `
      <i data-bx="menu"></i>
      <i data-bx="home"></i>
    `;
    
    // Replace icons inside the shadow root
    getIcons({
      icons: { Menu, Home },
      root: shadow
    });
  }
}

customElements.define('my-component', MyComponent);
```

### Template Tags Support

To replace icons inside `<template>` tags, set `inTemplates: true`:

```javascript
import { getIcons, Menu, Home } from '@boxicons/js';

getIcons({
  icons: { Menu, Home },
  inTemplates: true
});
```

```html
<template id="my-template">
  <i data-bx="menu"></i>
  <i data-bx="home"></i>
</template>
```

### Icon Packs

Each icon can have multiple variants:

- **basic** - Outline/regular style icons (default for most icons)
- **filled** - Solid/filled style icons  
- **brands** - Brand/logo icons (default for brand icons)

```html
<i data-bx="alarm"></i>
<i data-bx="alarm" data-bx-pack="filled"></i>
```

### Sizing

#### Size Presets

```html
<i data-bx="alarm" data-bx-size="xs"></i>   <!-- 16px -->
<i data-bx="alarm" data-bx-size="sm"></i>   <!-- 20px -->
<i data-bx="alarm" data-bx-size="base"></i> <!-- 24px (default) -->
<i data-bx="alarm" data-bx-size="md"></i>   <!-- 36px -->
<i data-bx="alarm" data-bx-size="lg"></i>   <!-- 48px -->
<i data-bx="alarm" data-bx-size="xl"></i>   <!-- 64px -->
<i data-bx="alarm" data-bx-size="2xl"></i>  <!-- 96px -->
<i data-bx="alarm" data-bx-size="3xl"></i>  <!-- 128px -->
<i data-bx="alarm" data-bx-size="4xl"></i>  <!-- 256px -->
<i data-bx="alarm" data-bx-size="5xl"></i>  <!-- 512px -->
```

#### Custom Sizing

```html
<i data-bx="alarm" data-bx-width="32" data-bx-height="32"></i>
```

### Transformations

```html
<!-- Flip -->
<i data-bx="alarm" data-bx-flip="horizontal"></i>
<i data-bx="alarm" data-bx-flip="vertical"></i>

<!-- Rotate -->
<i data-bx="alarm" data-bx-rotate="45"></i>
<i data-bx="alarm" data-bx-rotate="90"></i>
```

### Styling

```html
<!-- Custom fill color -->
<i data-bx="alarm" data-bx-fill="#ff0000"></i>

<!-- Opacity -->
<i data-bx="alarm" data-bx-opacity="0.5"></i>

<!-- Remove padding -->
<i data-bx="alarm" data-bx-remove-padding></i>
```

### Programmatic Usage

```javascript
import { createElement, createSvgString, Menu } from '@boxicons/js';

// Get SVG as a string
const svgString = createSvgString(Menu, { size: 'lg', fill: '#ff0000' });

// Get SVG as an element
const svgElement = createElement(Menu, { size: 'lg', fill: '#ff0000' });
document.body.appendChild(svgElement);
```

## Accessibility

By default, icons are hidden from screen readers using `aria-hidden="true"`.

You can add accessibility attributes using aria-labels:

```html
<i data-bx="home" aria-label="Home icon"></i>
```

## API Reference

### Core Functions

| Function | Description |
|----------|-------------|
| `getIcons(options)` | Scan DOM for `data-bx` elements and replace with SVGs |
| `createElement(icon, options)` | Create an SVG DOM element from an icon |
| `createSvgString(icon, options)` | Create an SVG string from an icon |

### GetIconsOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `icons` | `IconsRecord` | required | Object containing icons to use |
| `nameAttr` | `string` | `'data-bx'` | Attribute name to look for |
| `attrs` | `IconOptions` | `{}` | Default attributes for all icons |
| `root` | `Element \| Document \| ShadowRoot` | `document` | Root element to search within (supports Shadow DOM) |
| `inTemplates` | `boolean` | `false` | Also replace icons inside `<template>` tags |

### Data Attributes

| Attribute | Description |
|-----------|-------------|
| `data-bx` | Icon name (required) |
| `data-bx-pack` | Icon pack: 'basic', 'filled', 'brands' |
| `data-bx-size` | Size preset: 'xs', 'sm', 'base', 'md', 'lg', 'xl', '2xl', '3xl', '4xl', '5xl' |
| `data-bx-width` | Custom width |
| `data-bx-height` | Custom height |
| `data-bx-fill` | Fill color |
| `data-bx-opacity` | Opacity (0-1) |
| `data-bx-flip` | Flip direction: 'horizontal', 'vertical' |
| `data-bx-rotate` | Rotation in degrees |
| `data-bx-remove-padding` | Remove icon padding (presence = true) |

## TypeScript

Full TypeScript support with exported types:

```typescript
import type { 
  IconDefinition, 
  IconOptions, 
  IconPack, 
  IconSize, 
  FlipDirection,
  GetIconsOptions,
  IconsRecord
} from '@boxicons/js';
```

## Tree Shaking

This library is fully tree-shakeable. Only the icons you import will be included in your final bundle:

```javascript
// ✅ Only Menu and Home are bundled
import { getIcons, Menu, Home } from '@boxicons/js';

getIcons({ icons: { Menu, Home } });

// ❌ This bundles ALL icons - avoid in production
import { getIcons, icons } from '@boxicons/js';
getIcons({ icons });
```

## License

The code in this repository is MIT licensed (see [LICENSE](LICENSE)). The icons are not: the free icons are under the [Boxicons Free Licence](https://boxicons.com/pages/free-licence) and Pro icons under the [Boxicons Pro Licence](https://boxicons.com/pages/licence).
