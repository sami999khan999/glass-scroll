<div align="center">

# glass-scroll

**A glass overlay scrollbar for React, in one component.**

Drop <code>&lt;GlassScroll /&gt;</code> into your root layout and every scrollbar on the site becomes a translucent, blurred pill that fades in when you need it and takes no layout width. TypeScript-first, SSR-safe and themeable.

![npm](https://img.shields.io/npm/v/glass-scroll?style=for-the-badge&logo=npm&logoColor=f7768e&labelColor=292e42&color=1a1b26) ![React](https://img.shields.io/badge/React-18_·_19-1a1b26?style=for-the-badge&logo=react&logoColor=7dcfff&labelColor=292e42) ![TypeScript](https://img.shields.io/badge/TypeScript-first-1a1b26?style=for-the-badge&logo=typescript&logoColor=6b8fe0&labelColor=292e42) ![Size](https://img.shields.io/badge/size-under_7_kB-1a1b26?style=for-the-badge&labelColor=292e42)

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">The scrollbar you'd design, without giving up the page's width.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Zero layout width</b><br><sub>The page's bar is an overlay: no gutter, no shift when content starts to overflow.</sub></td>
    <td width="33%" align="center" valign="top"><b>Every bar themed</b><br><sub>Nested scrollers get native bars in the same colours, with no JavaScript at all.</sub></td>
    <td width="33%" align="center" valign="top"><b>Auto-hide</b><br><sub>Fades out after a quiet moment and back in when you scroll or hover.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Themeable</b><br><sub>Glass, minimal or solid presets, any value overridden, light and dark that follow your toggle.</sub></td>
    <td align="center" valign="top"><b>SSR-safe</b><br><sub>Styles render inline, so nothing flashes on the first server paint.</sub></td>
    <td align="center" valign="top"><b>Any React framework</b><br><sub>Next.js, Vite, Remix, Gatsby or Astro; a framework-free core besides.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Install it, then mount it once, anywhere in the tree.</p>

```sh
npm install glass-scroll
```

```tsx
// app/layout.tsx (or App.tsx, _app.tsx, root.tsx)
import { GlassScroll } from 'glass-scroll'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <GlassScroll />
      </body>
    </html>
  )
}
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Usage</h3>
<p align="center">The rest is optional.</p>

```tsx
<GlassScroll scope="document" />                 // only the page's bar, nested ones untouched

<GlassScroll preset="glass"
  theme={{ thumbBg: 'rgba(99, 102, 241, .55)', thumbSize: 8 }} />

import { GlassScrollArea } from 'glass-scroll'    // the overlay on one pane of your own
<GlassScrollArea className="h-96">{longContent}</GlassScrollArea>
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">How it works</h3>
<p align="center">Two systems: a JavaScript overlay where width matters, themed native bars everywhere else.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>The page</b><br><sub>The native bar is hidden and a positioned thumb drawn over the content, kept in step by observers.</sub></td>
    <td width="33%" align="center" valign="top"><b>Nested bars</b><br><sub>Dropdowns, dialogs and tables get native bars styled to match, costing nothing.</sub></td>
    <td width="33%" align="center" valign="top"><b>Your panes</b><br><sub><code>GlassScrollArea</code> gives one container the full overlay, blur and all.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The full design, props and theming tokens are in <a href="docs/SPEC.md">docs/SPEC.md</a>.</p>

```sh
pnpm build          # tsup, then the standalone CSS
pnpm test           # Vitest
pnpm test:e2e       # Playwright on Chromium, Firefox and WebKit
pnpm size           # size-limit
pnpm changeset      # describe a change; pnpm release publishes
```

```
src/core/           framework-free: controller, metrics, observers, styles
src/react/          GlassScroll, GlassScrollArea, useGlassScroll
examples/           a Next.js app and a Vite app
tests/              unit and end-to-end tests
docs/               the spec, and how it works in plain words
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">glass-scroll</h3>
<p align="center"><a href="#glass-scroll">Back to top</a> &nbsp;·&nbsp; <a href="https://www.npmjs.com/package/glass-scroll">npm</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/glass-scroll/issues">Report an issue</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a> &nbsp;·&nbsp; <a href="LICENSE">MIT licence</a></sub></p>
