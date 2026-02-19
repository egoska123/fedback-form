<script setup lang="ts">
export type BaseButtonVariant = 'primary' | 'secondary'

export interface BaseButtonProps {
  variant?: BaseButtonVariant
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
  className?: string
  style?: Record<string, string> | string
}

withDefaults(defineProps<BaseButtonProps>(), {
  variant: 'primary',
  type: 'button',
})
</script>

<template>
  <button
    class="base-button"
    :class="[className, `base-button--${variant}`]"
    :style="style"
    :type="type"
    :disabled="disabled"
  >
    <slot />
  </button>
</template>

<style lang="scss" scoped>
@use '../../assets/styles/variables' as *;

.base-button {
  flex: 1 1 0;
  min-width: 0;
  padding: var(--btn-padding);
  font-family: var(--font-family-base);
  font-weight: 400;
  font-size: 16px;
  line-height: 28px;
  letter-spacing: 0;
  border-radius: var(--btn-border-radius);
  border: none;
  cursor: pointer;
  transition:
    opacity 0.2s ease,
    background-color 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease;
}

.base-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.base-button--primary {
  color: var(--color-btn-primary-text);
  background: var(--color-btn-primary-bg);
}

.base-button--primary:hover:not(:disabled) {
  opacity: 0.9;
}

.base-button--primary:focus-visible {
  outline: 2px solid var(--color-btn-primary-bg);
  outline-offset: 2px;
}

.base-button--secondary {
  color: var(--color-btn-secondary-text);
  background: var(--color-btn-secondary-bg);
  border: 1px solid var(--color-btn-secondary-border);
}

.base-button--secondary:hover:not(:disabled) {
  opacity: 0.9;
}

.base-button--secondary:focus-visible {
  outline: 2px solid var(--color-btn-secondary-border);
  outline-offset: 2px;
}

@media (max-width: $breakpoint-mobile-max) {
  .base-button {
    gap: 8px;
    padding: 10px 8px;
    border-radius: 8px;
    opacity: 1;
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 14px;
    line-height: 20px;
    letter-spacing: 0;
  }
}
</style>
