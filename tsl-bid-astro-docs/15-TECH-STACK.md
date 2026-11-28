# 15 — Tech Stack

## Core
- Astro `7.4.13`
- Node.js `26.13.1` LTS dan npm `12.2.3`
- TypeScript `6.0.3` dan `@astrojs/check` `0.9.12`
- `@astrojs/sitemap` `3.7.6`
- Netlify
- GitHub

## Tooling desain
- Skill Hallmark (`nutlope/hallmark`) untuk pekerjaan desain.

## Content
- Astro Content Collections
- Markdown / MDX bila dibutuhkan

## UI
Gunakan native Astro/CSS lebih dahulu.
React/Svelte/Vue hanya jika island benar-benar membutuhkan interaktivitas.

## Client JS
Minimalkan.

Possible islands:
- MobileNavigation
- CurriculumFilter
- Search
- interactive FAQ search bila dibutuhkan

## Avoid
- SPA architecture,
- large UI library tanpa kebutuhan,
- state management global untuk website statis,
- database sebelum ada kebutuhan nyata.
