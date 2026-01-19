---
layout: default
---

# Why Accessibility Matters

<v-clicks>

- **15%** of the world's population has some form of disability
- **Legal requirements** in many countries (WCAG, ADA, EAA)
- **Better UX** for everyone, not just users with disabilities
- **SEO benefits** from semantic HTML

</v-clicks>

---
layout: two-cols
---

# WCAG Principles

<v-clicks>

### POUR

1. **Perceivable** - Information must be presentable
2. **Operable** - Interface must be navigable
3. **Understandable** - Information must be clear
4. **Robust** - Content works across technologies

</v-clicks>

::right::

<div class="mt-12" v-click>

### Levels

- **A** - Minimum level
- **AA** - Standard target (most regulations)
- **AAA** - Highest level

</div>

---

# Quick Wins

```html
<!-- Use semantic HTML -->
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/">Home</a></li>
  </ul>
</nav>

<!-- Add alt text to images -->
<img src="chart.png" alt="Sales increased 25% in Q4" />

<!-- Label form inputs -->
<label for="email">Email</label>
<input type="email" id="email" name="email" />
```

<!--
Multi-slide module covering accessibility fundamentals.
-->
