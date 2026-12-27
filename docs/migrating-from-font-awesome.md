# Migrating from Font Awesome to fmicon

This guide helps you move an existing project from Font Awesome (`@fortawesome/*` or the CSS webfont) to **fmicon**.

## Key differences

- **Inline SVG instead of an icon font:** fmicon ships tree-shakeable inline SVG components (`fmicon-react`, `fmicon-vue`, `fmicon-svelte`, `fmicon-react-native`, and `fmicon` for vanilla JS) — no webfont files, CSS stylesheets, or FOUT.
- **Sizing and colour via props or CSS:** Pass `size`, `color`, `strokeWidth`, and `variant` directly as props (or inherit `currentColor` from surrounding text).
- **10 styles included under MIT:** Every icon ships in `linear` (default), `outline`, `bold`, `bulk`, `twotone`, `broken`, `glass`, `glass-light`, `duotone`, and `color` — no Pro tier required.

## Style mapping

| Font Awesome style | fmicon `variant` | Notes |
| --- | --- | --- |
| Regular (`fa-regular`, `far`) | `linear` (default) or `outline` | `linear` is 1.5px stroke; `outline` uses closed outlined paths |
| Solid (`fa-solid`, `fas`) | `bold` | Solid filled shapes |
| Duotone (`fa-duotone`, `fad`) | `bulk` or `twotone` or `duotone` | `bulk` for filled two-tone, `twotone`/`duotone` for stroked |
| Thin / Light (`fal`, `fat`) | `linear` with `strokeWidth={1.25}` | Adjust stroke thickness on line styles (`linear`, `twotone`, `broken`, `duotone`) |

## Common icon name mapping

| Font Awesome | fmicon slug | React / Vue component |
| --- | --- | --- |
| `fa-house` / `fa-home` | `home` | `Home` |
| `fa-gear` / `fa-cog` | `setting-2` | `Setting2` |
| `fa-magnifying-glass` | `search-normal` | `SearchNormal` |
| `fa-trash` / `fa-trash-can` | `trash` | `Trash` |
| `fa-xmark` / `fa-circle-xmark` | `close-circle` | `CloseCircle` |
| `fa-plus` | `add` | `Add` |
| `fa-check` / `fa-circle-check` | `tick-circle` | `TickCircle` |
| `fa-user` | `user` | `User` |
| `fa-users` | `people` | `People` |
| `fa-bell` | `notification` | `Notification` |
| `fa-envelope` | `sms` | `Sms` |
| `fa-pen` / `fa-pen-to-square` | `edit-2` | `Edit2` |
| `fa-copy` | `copy` | `Copy` |
| `fa-download` | `document-download` | `DocumentDownload` |
| `fa-cart-shopping` | `shopping-cart` | `ShoppingCart` |
| `fa-heart` | `heart` | `Heart` |
| `fa-star` | `star` | `Star` |
| `fa-lock` / `fa-unlock` | `lock` / `unlock` | `Lock` / `Unlock` |
| `fa-eye` / `fa-eye-slash` | `eye` / `eye-slash` | `Eye` / `EyeSlash` |
| `fa-bars` | `menu` | `Menu` |
| `fa-arrow-right` / `fa-arrow-left` | `arrow-right` / `arrow-left` | `ArrowRight` / `ArrowLeft` |
| `fa-circle-info` | `info-circle` | `InfoCircle` |
| `fa-triangle-exclamation` | `warning-2` | `Warning2` |

Browse all 1,021 icons at [fmicon.dev/icons](https://fmicon.dev/icons).

## Before and after

### Plain HTML / CSS classes → Vanilla JS (`fmicon`)

**Before (Font Awesome webfont):**

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
<i class="fa-solid fa-gear fa-lg" style="color: #2563eb;"></i>
```

**After (`npm i fmicon`):**

```js
import { setting2, toSvg } from "fmicon";

document.querySelector("#settings-icon").innerHTML = toSvg(setting2, {
  size: 20,
  variant: "bold",
  color: "#2563eb",
});
```

Or use the CDN directly without a build step:

```html
<img src="https://cdn.fmicon.dev/svg/bold/setting-2.svg" width="20" height="20" alt="Settings" />
```

### React (`@fortawesome/react-fontawesome`) → `fmicon-react`

**Before:**

```tsx
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { faGear, faTrash } from "@fortawesome/free-solid-svg-icons";

export function Actions() {
  return (
    <>
      <FontAwesomeIcon icon={faGear} size="lg" color="#2563eb" />
      <FontAwesomeIcon icon={faTrash} />
    </>
  );
}
```

**After (`npm i fmicon-react`):**

```tsx
import { Setting2, Trash } from "fmicon-react";

export function Actions() {
  return (
    <>
      <Setting2 size={20} variant="bold" color="#2563eb" />
      <Trash size={16} variant="bold" />
    </>
  );
}
```

### Vue (`@fortawesome/vue-fontawesome`) → `fmicon-vue`

**After (`npm i fmicon-vue`):**

```vue
<script setup>
import { Setting2 } from "fmicon-vue";
</script>

<template>
  <Setting2 :size="20" variant="bold" color="#2563eb" />
</template>
```

## Removing Font Awesome

Once all icons are swapped, remove the Font Awesome packages and stylesheet link:

```sh
npm uninstall @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/free-regular-svg-icons @fortawesome/react-fontawesome
```
