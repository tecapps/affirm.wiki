# Styling

Affirm styles everything with [Tailwind CSS v4](https://tailwindcss.com/) and [DaisyUI 5](https://daisyui.com/), themed
with the [Catppuccin](https://github.com/catppuccin) Mocha palette.

## Why this stack

- Tailwind gives flexibility for layout and spacing.
- DaisyUI adds a component library on top, so nobody builds every button from scratch. It doesn't dick about with a paid
  pro tier either; the open-source version is the full package.
- Nuxt UI isn't used. DaisyUI covers the same ground.

These are recommendations rather than rules. If you have a better idea, raise it.

## How it's wired up

The Tailwind Vite plugin loads in `nuxt.config.ts`, and `app/assets/css/tailwind.css` is the entry point:

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes: false;
}
@plugin "./catppuccin-mocha.ts";
```

`themes: false` turns off DaisyUI's built-in themes. `catppuccin-mocha.ts` then registers Catppuccin Mocha as the default
theme through `@catppuccin/daisyui`:

```ts
import { createCatppuccinPlugin } from "@catppuccin/daisyui";

export default createCatppuccinPlugin("mocha", {}, { default: true });
```

## Writing styles

Use Tailwind utilities for layout and DaisyUI component classes for UI elements:

```vue
<template>
  <button class="btn btn-primary mt-4">Click me</button>

  <div class="card bg-base-200 shadow-xl p-6">
    <h2 class="card-title">Hello</h2>
    <p>This uses DaisyUI's card component.</p>
  </div>
</template>
```

Prefer the theme's semantic colours, such as `primary`, `secondary`, `accent`, `base-100` to `base-300`, and
`base-content`, over raw colour values. They follow the Catppuccin palette, so the app stays consistent.

## Stick with Catppuccin Mocha

Keep to the Mocha palette. Catppuccin publishes dedicated packages for
[the palette itself](https://github.com/catppuccin/palette), [DaisyUI](https://github.com/catppuccin/daisyui), and
[Tailwind](https://github.com/catppuccin/tailwindcss) if you need colours outside DaisyUI's semantic set.

## References

- [DaisyUI components](https://daisyui.com/components/)
- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Catppuccin palette](https://catppuccin.com/palette)
