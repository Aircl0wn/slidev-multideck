---
theme: ./theme
title: Vue.js Fundamentals
description: An introduction to building modern web apps with Vue.js
date: 2025-01-15
tags: [vue, javascript, frontend]
listed: true
transition: slide-left
mdc: true
layout: cover
subtitle: Tech Meetup · January 2025
---

# Vue.js Fundamentals

Building modern web applications

---
src: ../../slides/intro/about-me.md
---

---

# Today's Agenda

<KeyPoints
  :points="[
    'What is Vue.js and why use it?',
    'Core concepts: reactivity, components',
    'Building your first Vue app',
    'Next steps and resources'
  ]"
/>

---
src: ../../slides/topics/vue-intro.md
---

---

# Live Demo

Let's build something together!

```vue {monaco-run}
import { ref } from 'vue'

const message = ref('Hello Vue!')

console.log(message.value)
```

---
src: ../../slides/closing/questions.md
---

---
src: ../../slides/closing/thank-you.md
---
