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
  <div class="slidev-layout end" :class="props.layoutClass">
    <div class="gradient-bar-top" aria-hidden="true"></div>
    <div class="content" :class="props.class">
      <div v-if="logo !== false" class="logo">
        <img src="/logo.png" alt="" aria-hidden="true" />
      </div>
      <div class="main">
        <slot />
      </div>
    </div>
    <div class="gradient-bar-bottom" aria-hidden="true"></div>
  </div>
</template>

<style scoped>
.end {
  display: flex;
  flex-direction: column;
  height: 100%;
  background-color: var(--color-bg);
}

.gradient-bar-top,
.gradient-bar-bottom {
  height: 8px;
  background: var(--color-primary-gradient);
  flex-shrink: 0;
}

.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 3rem;
}

.logo {
  margin-bottom: 2rem;
  height: 4rem;
}

.logo img {
  height: 100%;
  width: auto;
}

.main :deep(h1) {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.main :deep(p) {
  font-size: 1.25rem;
  color: var(--color-text-muted);
}
</style>
