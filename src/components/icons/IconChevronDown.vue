<script setup lang="ts">
defineProps<{
  active?: boolean
  className?: string
  style?: Record<string, string> | string
}>()
</script>

<template>
  <svg
    class="icon-chevron-down"
    :class="[className, { 'icon-chevron-down--active': active }]"
    :style="style"
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <path
      d="M6 9L12 15L18 9"
      stroke="currentColor"
      stroke-width="1.5"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>

<style lang="scss" scoped>
.icon-chevron-down {
  display: block;
  color: var(--color-input-placeholder);
  transition: color 0.2s ease, transform 0.2s ease;
}

.icon-chevron-down--active {
  color: var(--color-select-active);
}
</style>
