<script setup lang="ts">
import { computed } from 'vue'

export interface ChipOption {
  value: string
  label: string
}

export type ChipGroupType = 'positive' | 'negative'

const POSITIVE_OPTIONS: ChipOption[] = [
  { value: 'interesting', label: 'Интересно' },
  { value: 'easy', label: 'Легко' },
  { value: 'quick', label: 'Быстро сделал' },
  { value: 'beautiful', label: 'Красиво' },
  { value: 'detailed', label: 'Подробно описано' },
  { value: 'clear', label: 'Все понятно и по делу' },
]

const NEGATIVE_OPTIONS: ChipOption[] = [
  { value: 'unclear', label: 'Не понятно' },
  { value: 'monotonous', label: 'Однообразно' },
  { value: 'boring', label: 'Скучно' },
  { value: 'inconvenient', label: 'Неудобно' },
  { value: 'understood-nothing', label: 'Ничего не понял' },
  { value: 'too-complex', label: 'Слишком сложно для тестового' },
]

const MOBILE_OPTIONS: ChipOption[] = [
  { value: 'normik', label: 'Нормик' },
  { value: 'easy', label: 'Легко' },
  { value: 'quick', label: 'Быстро сделал' },
  { value: 'long-time', label: 'Долго разбирался' },
  { value: 'disliked', label: 'Не понравилось' },
]

export interface BaseChipGroupProps {
  type: ChipGroupType
  mobile?: boolean
  className?: string
  style?: Record<string, string> | string
}

const props = withDefaults(defineProps<BaseChipGroupProps>(), {
  mobile: false,
})

const model = defineModel<string[]>({ default: () => [] })

const options = computed((): ChipOption[] => {
  if (props.mobile) return MOBILE_OPTIONS
  return props.type === 'positive' ? POSITIVE_OPTIONS : NEGATIVE_OPTIONS
})

function toggle(value: string): void {
  const arr = [...model.value]
  const index = arr.indexOf(value)
  if (index === -1) {
    arr.push(value)
  } else {
    arr.splice(index, 1)
  }
  model.value = arr
}

function isActive(value: string): boolean {
  return model.value.includes(value)
}
</script>

<template>
  <div
    class="chip-group"
    :class="className"
    :style="style"
    role="group"
    aria-label="Выбор варианта"
  >
    <button
      v-for="opt in options"
      :key="opt.value"
      type="button"
      class="chip-group__chip"
      :class="{ 'chip-group__chip--active': isActive(opt.value) }"
      :aria-pressed="isActive(opt.value)"
      :aria-label="opt.label"
      @click="toggle(opt.value)"
    >
      {{ opt.label }}
    </button>
  </div>
</template>

<style lang="scss" scoped>
@use '../../assets/styles/variables' as *;

.chip-group {
  display: flex;
  flex-wrap: wrap;
  gap: var(--chip-gap);
}

.chip-group__chip {
  padding: var(--chip-padding);
  font-family: var(--font-family-base);
  font-weight: 400;
  font-size: var(--font-size-input);
  line-height: var(--line-height-input);
  letter-spacing: 0;
  color: var(--color-chip-inactive-text);
  background: var(--color-chip-inactive-bg);
  border: none;
  border-radius: var(--chip-border-radius);
  cursor: pointer;
  transition:
    color 0.2s ease,
    background-color 0.2s ease;
}

.chip-group__chip:hover {
  opacity: 0.9;
}

.chip-group__chip:focus-visible {
  outline: 2px solid var(--color-select-active);
  outline-offset: 2px;
}

.chip-group__chip--active {
  color: var(--color-chip-active-text);
  background: var(--color-chip-active-bg);
}

@media (max-width: $breakpoint-mobile-max) {
  .chip-group {
    gap: 8px;
  }

  .chip-group__chip {
    padding: 8px 12px;
    border-radius: 100px;
    opacity: 1;
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 12px;
    line-height: 16px;
    letter-spacing: 0;
  }
}
</style>
