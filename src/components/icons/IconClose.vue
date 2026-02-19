<script setup lang="ts">
defineProps<{
  className?: string
  style?: Record<string, string> | string
}>()
</script>

<template>
  <svg
    class="icon-close"
    :class="className"
    :style="style"
    width="32"
    height="32"
    viewBox="0 0 32 32"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <path
      d="M24 8L8 24M8 8L24 24"
      stroke="currentColor"
      stroke-width="1.5"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>

<style scoped>
.icon-close {
  display: block;
}
</style>
