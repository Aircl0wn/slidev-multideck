---
layout: default
---

# What is Vue.js?

Vue is a progressive JavaScript framework for building user interfaces.

<v-clicks>

- **Approachable** - Builds on standard HTML, CSS, and JavaScript
- **Performant** - Reactive system with minimal overhead
- **Versatile** - Scales between library and framework

</v-clicks>

---

# Vue Single File Components

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <button @click="count++">
    Count: {{ count }}
  </button>
</template>

<style scoped>
button {
  padding: 1rem 2rem;
  font-size: 1.25rem;
}
</style>
```

<!--
This is a multi-slide module covering Vue basics.
Include it with: src: ../slides/topics/vue-intro.md
-->
