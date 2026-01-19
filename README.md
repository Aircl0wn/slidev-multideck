# Slidev Multideck

A multi-presentation [Slidev](https://sli.dev) monorepo setup that allows you to maintain a shared library of reusable slides, components, and assets across multiple presentations.

## Features

- **Reusable Slide Library** - Create slides once, use them in multiple presentations
- **Multiple Entry Points** - Each presentation has its own `slides.md` that can mix includes and custom content
- **Shared Resources** - Components, layouts, styles, and assets are shared across all presentations
- **WCAG 2.2 AA Theme** - Custom accessible theme with proper contrast ratios and focus states
- **Flexible Visibility** - Control which presentations appear on the public landing page
- **Single & Batch Builds** - Build one presentation for development or all at once for deployment
- **GitHub Pages Ready** - Includes workflow for automatic deployment

## Project Structure

```
talks-slidev/
├── slides/                    # Reusable slide library
│   ├── intro/                 # Introduction slides
│   │   ├── title.md
│   │   ├── about-me.md
│   │   └── agenda.md
│   ├── topics/                # Topic-specific slides
│   │   ├── vue-intro.md       # Can contain multiple slides
│   │   └── accessibility-basics.md
│   └── closing/               # Closing slides
│       ├── questions.md
│       └── thank-you.md
├── presentations/             # Presentation entry points
│   ├── my-talk/
│   │   ├── slides.md          # Main entry point
│   │   ├── components/        # (optional) Presentation-specific components
│   │   └── public/            # (optional) Presentation-specific assets
│   └── another-talk/
│       └── slides.md
├── theme/                     # Custom WCAG 2.2 AA theme
│   ├── layouts/               # Theme layouts
│   ├── styles/                # Theme styles
│   └── setup/                 # Shiki code highlighting config
├── components/                # Shared Vue components
├── layouts/                   # Shared Slidev layouts
├── public/                    # Shared static assets (logo, images)
├── styles/                    # Additional shared CSS styles
├── landing/
│   └── config.json            # Landing page configuration
├── scripts/
│   ├── build.js               # Build orchestrator
│   └── generate-landing.js    # Landing page generator
├── .github/workflows/
│   └── deploy.yml             # GitHub Pages deployment
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm

### Installation

```bash
pnpm install
```

### Development

Start the dev server for a specific presentation:

```bash
pnpm run dev <presentation-name>

# Example
pnpm run dev vue-fundamentals
```

List available presentations:

```bash
pnpm run list
```

### Building

Build a single presentation:

```bash
pnpm run build <presentation-name>
```

Build all presentations + landing page:

```bash
pnpm run build:all
```

### Export to PDF

```bash
pnpm run export <presentation-name>
```

## Creating a New Presentation

1. Create a new directory under `presentations/`:

```bash
mkdir presentations/my-new-talk
```

2. Create `slides.md` with frontmatter and content:

```md
---
title: My New Talk
description: A brief description for the landing page
date: 2025-01-20
tags: [tag1, tag2]
listed: true
theme: seriph
transition: slide-left
---

# Welcome

This is the first slide.

---
src: ../../slides/intro/about-me.md

---

# Custom Content

Mix library slides with custom content.

---
src: ../../slides/closing/questions.md
```

## Presentation Frontmatter Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `title` | string | folder name | Presentation title |
| `description` | string | - | Description shown on landing page |
| `date` | string | - | Date (YYYY-MM-DD), used for sorting |
| `tags` | array | [] | Tags shown on landing page |
| `listed` | boolean | true | Whether to show on landing page |
| `theme` | string | default | Slidev theme to use |
| `transition` | string | - | Slide transition effect |

Plus all standard [Slidev frontmatter options](https://sli.dev/custom/#frontmatter-configures).

## Including Slides from the Library

Use the `src` frontmatter to include slides from the library:

```md
---
src: ../../slides/intro/about-me.md
---
```

Each library slide file can contain:
- A single slide
- Multiple slides (separated by `---`)
- Its own frontmatter for layout, transitions, etc.

### Example Library Slide (Single)

```md
<!-- slides/closing/questions.md -->
---
layout: center
class: text-center
---

# Questions?
```

### Example Library Slide (Multiple)

```md
<!-- slides/topics/vue-intro.md -->
---
layout: default
---

# What is Vue.js?

Content here...

---

# Vue Components

More content...
```

## Shared Components

Place Vue components in the `components/` directory to make them available in all presentations:

```vue
<!-- components/Speaker.vue -->
<script setup>
defineProps<{
  name: string
  role?: string
}>()
</script>

<template>
  <div class="speaker">
    <h3>{{ name }}</h3>
    <p v-if="role">{{ role }}</p>
  </div>
</template>
```

Use in any slide:

```md
<Speaker name="Jane Doe" role="Developer" />
```

### Presentation-Specific Components

Create a `components/` folder inside your presentation directory to add components only available to that presentation. These override shared components with the same name.

## Custom Theme

The project includes a custom WCAG 2.2 AA conformant theme in the `theme/` directory.

### Using the Theme

Reference the theme in your presentation's frontmatter:

```md
---
theme: ./theme
layout: cover
title: My Presentation
---
```

### Theme Features

- **WCAG 2.2 AA Compliant** - All color combinations meet minimum contrast requirements
- **Atkinson Hyperlegible Font** - Designed for maximum legibility
- **Dark Mode Support** - Automatic light/dark mode with proper contrast
- **Reduced Motion** - Respects `prefers-reduced-motion` preference
- **Focus Indicators** - Clear visible focus states for keyboard navigation

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | `#dd3636` | Headings, links, accents |
| Primary Dark | `#aa3636` | Hover states, gradients |
| Body Text | `#4B5563` | Paragraph text (5.9:1 contrast) |
| Background | `#ffffff` | Main background |
| Background Alt | `#F9FAFB` | Section backgrounds |
| Success | `#428645` | Success badges (white text) |
| Info | `#2564EC` | Info badges (white text) |
| Error | `#dd3636` | Error badges (white text) |

### Available Layouts

The theme includes 19 layouts with consistent styling:

#### Content Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `default` | Standard content slide | `logo`, `class`, `layoutClass` |
| `center` | Centered content | `logo`, `class`, `layoutClass` |
| `full` | Full canvas, no padding | `class`, `layoutClass` |
| `none` | No styling at all | `class`, `layoutClass` |

#### Title & Section Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `cover` | Title slide with gradient bar | `logo`, `subtitle`, `class`, `layoutClass` |
| `intro` | Introduction slide (left-aligned) | `logo`, `class`, `layoutClass` |
| `section` | Section divider with alt background | `class`, `layoutClass` |
| `end` | Closing slide with gradient bars | `logo`, `class`, `layoutClass` |

#### Statement Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `fact` | Large number/statistic display | `logo`, `class`, `layoutClass` |
| `statement` | Bold statement text | `logo`, `class`, `layoutClass` |
| `quote` | Styled quote with attribution | `logo`, `author`, `class`, `layoutClass` |

#### Multi-Column Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `two-cols` | Two equal columns | `logo`, `class`, `layoutClass` |
| `two-cols-header` | Header + two columns + footer | `logo`, `class`, `layoutClass` |

#### Image Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `image` | Full image with optional overlay | `image`, `imageAlt`, `class`, `layoutClass` |
| `image-left` | Image left, content right | `logo`, `image`, `imageAlt`, `class`, `layoutClass` |
| `image-right` | Content left, image right | `logo`, `image`, `imageAlt`, `class`, `layoutClass` |

#### Iframe Layouts

| Layout | Description | Props |
|--------|-------------|-------|
| `iframe` | Embedded web page | `url`, `class`, `layoutClass` |
| `iframe-left` | Iframe left, content right | `logo`, `url`, `class`, `layoutClass` |
| `iframe-right` | Content left, iframe right | `logo`, `url`, `class`, `layoutClass` |

### Layout Props

All layouts support these common props:

| Prop | Type | Description |
|------|------|-------------|
| `class` | string | CSS classes applied to content area |
| `layoutClass` | string | CSS classes applied to root element |
| `logo` | boolean | Show/hide logo (default: `true`) |

### Layout Examples

#### Cover Slide

```md
---
layout: cover
subtitle: Conference Name · Date
---

# Presentation Title

Subtitle or description
```

#### Two Columns

```md
---
layout: two-cols
---

# Left Column

Content here

::right::

# Right Column

More content
```

#### Two Columns with Header

```md
---
layout: two-cols-header
---

# Header spanning both columns

::left::

Left column content

::right::

Right column content

::bottom::

Optional footer content
```

#### Quote

```md
---
layout: quote
author: Ada Lovelace
---

The more I study, the more insatiable do I feel my genius for it to be.
```

#### Fact/Statistic

```md
---
layout: fact
---

# 99.9%

Uptime guaranteed
```

#### Statement

```md
---
layout: statement
---

# Code should be written for humans first, machines second.
```

#### Image Layouts

```md
---
layout: image-right
image: /screenshot.png
imageAlt: Screenshot of the application
---

# Feature Overview

Description of what you're showing...

---
layout: image
image: /diagram.png
imageAlt: Architecture diagram
---

Optional caption overlay
```

#### Iframe (Embed Website)

```md
---
layout: iframe-right
url: https://example.com
---

# Live Demo

Explanation of what we're looking at...
```

#### Section Divider

```md
---
layout: section
---

# Part 2

Advanced Topics

---
layout: end
---

# Thank You!

Questions?
```

### Logo

Place your logo at `public/logo.png`. It will automatically appear on slides. To hide the logo on a specific slide:

```md
---
logo: false
---
```

### Utility Classes

```md
<!-- Gradient text -->
<span class="gradient-text">Highlighted text</span>

<!-- Badges -->
<span class="badge-success">Passed</span>
<span class="badge-info">Note</span>
<span class="badge-error">Failed</span>

<!-- Muted text -->
<span class="text-muted">Secondary information</span>

<!-- Alt background section -->
<div class="bg-alt p-4">
  Content with gray background
</div>
```

## Landing Page Configuration

Edit `landing/config.json` to customize the landing page:

```json
{
  "title": "My Presentations",
  "description": "A collection of talks and workshops.",
  "author": "Your Name",
  "links": [
    { "label": "GitHub", "url": "https://github.com/username" },
    { "label": "Twitter", "url": "https://twitter.com/username" }
  ]
}
```

## Deployment

### GitHub Pages

The included workflow (`.github/workflows/deploy.yml`) automatically builds and deploys to GitHub Pages on push to `main`.

To enable:
1. Push your repository to GitHub
2. Go to Settings > Pages
3. Set Source to "GitHub Actions"

### Manual Deployment

Build all presentations:

```bash
pnpm run build:all
```

The `dist/` folder contains:
- `index.html` - Landing page
- `<presentation-name>/` - Each presentation as a standalone SPA

Deploy the `dist/` folder to any static hosting (Netlify, Vercel, etc.).

## Commands Reference

| Command | Description |
|---------|-------------|
| `pnpm run list` | List all available presentations |
| `pnpm run dev <name>` | Start dev server for a presentation |
| `pnpm run build <name>` | Build a single presentation |
| `pnpm run build:all` | Build all presentations + landing page |
| `pnpm run export <name>` | Export presentation to PDF |
| `pnpm run preview <name>` | Preview built presentation |

## Tips

### Organizing Your Slide Library

Structure your `slides/` folder by topic or purpose:

```
slides/
├── intro/           # Opening slides (title, about, agenda)
├── topics/          # Subject-specific content
│   ├── frontend/
│   ├── backend/
│   └── devops/
├── demos/           # Live demo slides
├── exercises/       # Workshop exercises
└── closing/         # Q&A, thank you, contact
```

### Slide Variants

If you need slightly different versions of a slide for different contexts, create variants:

```
slides/intro/
├── about-me.md           # Default version
├── about-me-short.md     # Condensed version
└── about-me-detailed.md  # Extended version
```

### Presentation-Specific Assets

Place images or files specific to one presentation in that presentation's `public/` folder:

```
presentations/my-talk/
├── slides.md
└── public/
    └── demo-screenshot.png
```

Reference in slides: `![Demo](/demo-screenshot.png)`

## Resources

- [Slidev Documentation](https://sli.dev)
- [Slidev GitHub](https://github.com/slidevjs/slidev)
- [UnoCSS](https://unocss.dev) - Utility CSS framework used by Slidev
- [Vue.js](https://vuejs.org) - Components are Vue SFCs
