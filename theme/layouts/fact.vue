<script setup lang="ts">
defineOptions({
  inheritAttrs: false
})

const props = defineProps<{
  logo?: boolean
  class?: string
  layoutClass?: string
}>()
</script>

<template>
  <div class="slidev-layout fact" :class="props.layoutClass">
    <div v-if="logo !== false" class="logo">
      <img src="/logo.png" alt="" aria-hidden="true" />
    </div>
    <div class="content" :class="props.class">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.fact {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
  padding: 2.5rem 3rem;
  text-align: center;
}

.logo {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  height: 2rem;
  opacity: 0.7;
}

.logo img {
  height: 100%;
  width: auto;
}

.content {
  max-width: 80%;
}

.content :deep(h1) {
  font-size: 5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--color-primary);
}

.content :deep(p) {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--color-text);
}
</style>
