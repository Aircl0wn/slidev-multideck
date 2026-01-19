---
theme: ./theme
title: Accessibility Training
description: Internal training on web accessibility best practices
date: 2025-01-20
tags: [accessibility, training]
listed: false
transition: slide-left
mdc: true
layout: cover
subtitle: Internal Training · January 2025
---

# Web Accessibility Training

Building inclusive web experiences

---
src: ../../slides/intro/about-me.md
---

---

# Training Objectives

<KeyPoints
  :points="[
    'Understand why accessibility matters',
    'Learn WCAG guidelines and principles',
    'Practice identifying common issues',
    'Implement fixes in your workflow'
  ]"
/>

---
src: ../../slides/topics/accessibility-basics.md
---

---

# Hands-on Exercise

<div class="grid grid-cols-2 gap-8">

<div>

### Before

```html
<div onclick="submit()">Submit</div>
<img src="icon.png">
<input placeholder="Email">
```

</div>

<div v-click>

### After

```html
<button type="submit">Submit</button>
<img src="icon.png" alt="Search">
<label for="email">Email</label>
<input id="email" type="email">
```

</div>

</div>

---

# Testing Tools

<v-clicks>

- **Browser DevTools** - Lighthouse, Accessibility panel
- **Screen Readers** - VoiceOver, NVDA, JAWS
- **axe DevTools** - Browser extension
- **WAVE** - Web accessibility evaluation tool

</v-clicks>

---
src: ../../slides/closing/questions.md
---

---
layout: center
class: text-center
---

# Thank You!

<div class="mt-8">

### Internal Resources

[Wiki](#) · [Slack: #accessibility](#) · [Office Hours](#)

</div>

<div class="mt-8 text-sm opacity-50">

Next session: February 15th

</div>
