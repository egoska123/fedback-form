<script setup lang="ts">
defineProps<{
  className?: string
  style?: Record<string, string> | string
}>()
</script>

<template>
  <svg
    class="icon-error"
    :class="className"
    :style="style"
    width="157.359375"
    height="143.41476440429688"
    viewBox="0 0 158 144"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <rect opacity="0.5" x="14.0488" width="51.5427" height="51.5427" rx="10" class="icon-error__soft"/>
    <rect opacity="0.5" x="128" y="32.8701" width="29.3594" height="29.3594" rx="10" class="icon-error__dark"/>
    <rect opacity="0.5" y="74.8701" width="31.5329" height="31.5329" rx="8" class="icon-error__dark"/>
    <rect opacity="0.5" x="114.287" y="106.821" width="36.5935" height="36.5935" rx="8" class="icon-error__mute"/>
    <circle cx="83.1797" cy="78" r="60" class="icon-error__main"/>
    <g :filter="`url(#filter0_d_icon_error)`">
      <path d="M67.1797 94.4513L99.631 62M99.631 94.4513L67.1797 62" stroke="white" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/>
    </g>
    <defs>
      <filter id="filter0_d_icon_error" x="33.1797" y="32" width="100.451" height="100.451" filterUnits="userSpaceOnUse" color-interpolation-filters="sRGB">
        <feFlood flood-opacity="0" result="BackgroundImageFix"/>
        <feColorMatrix in="SourceAlpha" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0" result="hardAlpha"/>
        <feOffset dy="4"/>
        <feGaussianBlur stdDeviation="15"/>
        <feColorMatrix type="matrix" values="0 0 0 0 0.290196 0 0 0 0 0.227451 0 0 0 0 1 0 0 0 0.3 0"/>
        <feBlend mode="normal" in2="BackgroundImageFix" result="effect1_dropShadow_4_3244"/>
        <feBlend mode="normal" in="SourceGraphic" in2="effect1_dropShadow_4_3244" result="shape"/>
      </filter>
    </defs>
  </svg>
</template>

<style scoped>
.icon-error {
  display: block;
}

.icon-error__soft {
  fill: var(--color-icon-error-soft);
}

.icon-error__dark {
  fill: var(--color-icon-error-dark);
}

.icon-error__mute {
  fill: var(--color-icon-error-mute);
}

.icon-error__main {
  fill: var(--color-icon-error-main);
}
</style>
