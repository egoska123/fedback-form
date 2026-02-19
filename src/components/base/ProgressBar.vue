<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    value?: number
  }>(),
  { value: 0 },
)

const percent = computed(() => Math.min(100, Math.max(0, props.value)))
const isSecondActive = computed(() => percent.value >= 100)
</script>

<template>
  <div
    class="progress-bar"
    role="progressbar"
    :aria-valuenow="percent"
    aria-valuemin="0"
    aria-valuemax="100"
  >
    <span class="progress-bar__circle progress-bar__circle--active">1</span>
    <div class="progress-bar__track">
      <div class="progress-bar__fill" :style="{ width: percent + '%' }" />
    </div>
    <span class="progress-bar__circle" :class="{ 'progress-bar__circle--active': isSecondActive }">
      2
    </span>
  </div>
</template>

<style scoped>
.progress-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  opacity: 1;
}

.progress-bar__circle {
  flex-shrink: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  padding: 8px 14px;
  box-sizing: border-box;
  border-radius: 17px;
  font-family: 'DM Sans', sans-serif;
  font-weight: 500;
  font-style: normal;
  font-size: 16px;
  line-height: 18px;
  letter-spacing: 0;
  background: var(--color-chip-inactive-bg);
  color: var(--color-form-subtitle);
  transition:
    background-color 0.35s ease-out,
    color 0.35s ease-out;
}

.progress-bar__circle--active {
  background: var(--color-btn-primary-bg);
  color: var(--color-btn-primary-text);
}

.progress-bar__gap {
  width: 16px;
  flex-shrink: 0;
}

.progress-bar__track {
  height: 6px;
  width: 98px;
  background: var(--color-chip-inactive-bg);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar__fill {
  height: 100%;
  background: var(--color-btn-primary-bg);
  border-radius: 2px;
  transition: width 0.35s ease-out;
}
</style>
