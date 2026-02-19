<script setup lang="ts">
defineProps<{
  className?: string
  style?: Record<string, string> | string
}>()
</script>

<template>
  <svg
    class="icon-close-mobile"
    :class="className"
    :style="style"
    width="36"
    height="36"
    viewBox="0 0 36 36"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <rect width="36" height="36" rx="18" class="icon-close-mobile__bg"/>
    <path
      class="icon-close-mobile__stroke"
      d="M23 13L13 23M13 13L23 23"
      stroke-width="1.5"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>

<style scoped>
.icon-close-mobile {
  display: block;
}

.icon-close-mobile__bg {
  fill: var(--color-chip-inactive-bg);
}

.icon-close-mobile__stroke {
  stroke: var(--color-input-placeholder);
}
</style>
