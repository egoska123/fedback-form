<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import IconChevronDown from '@/components/icons/IconChevronDown.vue'

export type BaseInputType = 'text' | 'phone' | 'select' | 'textarea'

export interface SelectOption {
  value: string
  label: string
}

export interface BaseInputProps {
  type?: BaseInputType
  label?: string
  placeholder?: string
  name?: string
  disabled?: boolean
  options?: SelectOption[]
  className?: string
  style?: Record<string, string> | string
}

const props = withDefaults(defineProps<BaseInputProps>(), {
  type: 'text',
  options: () => [],
})

const model = defineModel<string>({ default: '' })

const inputId = `base-input-${Math.random().toString(36).slice(2, 9)}`
const isSelectOpen = ref(false)
const selectTriggerRef = ref<HTMLElement | null>(null)
const selectTriggerButtonRef = ref<HTMLButtonElement | null>(null)
const selectDropdownRef = ref<HTMLElement | null>(null)
const dropdownPosition = ref({ top: 0, left: 0, width: 0 })

function updateDropdownPosition(): void {
  const btn = selectTriggerButtonRef.value
  if (!btn) return
  const rect = btn.getBoundingClientRect()
  dropdownPosition.value = {
    top: rect.bottom + 4,
    left: rect.left,
    width: rect.width,
  }
}

function handleScrollOrResize(): void {
  if (isSelectOpen.value) updateDropdownPosition()
}

watch(isSelectOpen, (open) => {
  if (open) {
    updateDropdownPosition()
    window.addEventListener('scroll', handleScrollOrResize, true)
    window.addEventListener('resize', handleScrollOrResize)
  } else {
    window.removeEventListener('scroll', handleScrollOrResize, true)
    window.removeEventListener('resize', handleScrollOrResize)
  }
})

const selectedLabel = computed((): string => {
  if (!model.value) return ''
  const opt = props.options.find((o) => o.value === model.value)
  return opt ? opt.label : ''
})

function formatPhone(value: string): string {
  const digits = value.replace(/\D/g, '').slice(0, 11)
  let rest = digits
  if (rest.startsWith('8')) rest = rest.slice(1)
  if (rest.startsWith('7')) rest = rest.slice(1)
  rest = rest.slice(0, 10)
  if (rest.length === 0) return ''
  const a = rest.slice(0, 3)
  const b = rest.slice(3, 6)
  const c = rest.slice(6, 8)
  const d = rest.slice(8, 10)
  let out = '+7'
  if (a) out += ` (${a}`
  if (b) out += `) ${b}`
  if (c) out += ` ${c}`
  if (d) out += ` ${d}`
  return out
}

function onPhoneInput(e: Event): void {
  const target = e.target as HTMLInputElement
  const formatted = formatPhone(target.value)
  model.value = formatted
}

function toggleSelect(): void {
  if (props.disabled) return
  isSelectOpen.value = !isSelectOpen.value
}

function selectOption(value: string): void {
  model.value = value
  isSelectOpen.value = false
}

function handleClickOutside(e: MouseEvent): void {
  const target = e.target as Node
  if (
    isSelectOpen.value &&
    selectTriggerRef.value &&
    !selectTriggerRef.value.contains(target) &&
    selectDropdownRef.value &&
    !selectDropdownRef.value.contains(target)
  ) {
    isSelectOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
  window.removeEventListener('scroll', handleScrollOrResize, true)
  window.removeEventListener('resize', handleScrollOrResize)
})
</script>

<template>
  <div class="base-input" :class="[className, `base-input--${type}`]" :style="style">
    <label v-if="label" :for="inputId" class="base-input__label">{{ label }}</label>

    <input
      v-if="type === 'text'"
      :id="inputId"
      v-model="model"
      type="text"
      class="base-input__field"
      :name="name"
      :placeholder="placeholder"
      :disabled="disabled"
      :aria-label="label"
    />

    <input
      v-else-if="type === 'phone'"
      :id="inputId"
      :value="model"
      type="tel"
      class="base-input__field"
      :name="name"
      :placeholder="placeholder || '+7 (000) 000 00 00'"
      :disabled="disabled"
      :aria-label="label"
      maxlength="18"
      @input="onPhoneInput"
    />

    <div v-else-if="type === 'select'" class="base-input__select" ref="selectTriggerRef">
      <button
        ref="selectTriggerButtonRef"
        :id="inputId"
        type="button"
        class="base-input__field base-input__field--select-trigger"
        :class="{
          'base-input__field--empty': !model,
          'base-input__field--open': isSelectOpen,
        }"
        :disabled="disabled"
        :aria-label="label"
        :aria-expanded="isSelectOpen"
        aria-haspopup="listbox"
        @click="toggleSelect"
      >
        <span class="base-input__select-value">
          {{ selectedLabel || placeholder || 'Выберите' }}
        </span>
        <IconChevronDown class="base-input__select-arrow" :active="isSelectOpen" />
      </button>
      <input type="hidden" :name="name" :value="model" />
      <Teleport to="body">
        <Transition name="base-input__dropdown">
          <ul
            v-show="isSelectOpen"
            ref="selectDropdownRef"
            class="base-input__dropdown base-input__dropdown--floating"
            role="listbox"
            :aria-labelledby="inputId"
            :style="{
              top: dropdownPosition.top + 'px',
              left: dropdownPosition.left + 'px',
              width: dropdownPosition.width + 'px',
            }"
          >
            <li
              v-for="opt in options"
              :key="opt.value"
              class="base-input__dropdown-option"
              role="option"
              :aria-selected="model === opt.value"
              @click="selectOption(opt.value)"
            >
              {{ opt.label }}
            </li>
          </ul>
        </Transition>
      </Teleport>
    </div>

    <textarea
      v-else-if="type === 'textarea'"
      :id="inputId"
      v-model="model"
      class="base-input__field base-input__field--textarea"
      :name="name"
      :placeholder="placeholder"
      :disabled="disabled"
      :aria-label="label"
      rows="4"
    />
  </div>
</template>

<style lang="scss" scoped>
@use '../../assets/styles/variables' as *;

.base-input {
  display: flex;
  flex-direction: column;
  gap: var(--input-label-gap);
  width: 100%;
}

.base-input__label {
  font-family: var(--font-family-base);
  font-weight: 400;
  font-style: normal;
  font-size: var(--font-size-label);
  line-height: var(--line-height-label);
  letter-spacing: 0;
  color: var(--color-input-label);
}

.base-input__field {
  width: 100%;
  height: var(--input-height);
  padding: var(--input-padding);
  font-family: var(--font-family-base);
  font-weight: 400;
  font-size: var(--font-size-input);
  line-height: var(--line-height-input);
  letter-spacing: 0;
  color: var(--color-input-text);
  background: var(--color-input-bg);
  border: 1px solid var(--color-input-border);
  border-radius: var(--input-border-radius);
  transition: border-color 0.15s ease;
  box-sizing: border-box;
}

.base-input__field::placeholder {
  font-family: var(--font-family-base);
  font-weight: 400;
  font-size: var(--font-size-input);
  line-height: var(--line-height-input);
  letter-spacing: 0;
  color: var(--color-input-placeholder);
}

.base-input__field:hover:not(:disabled):not(:focus) {
  border-color: var(--color-border-hover);
}

.base-input__field:focus {
  outline: none;
  border-color: var(--color-select-active);
}

.base-input__field:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.base-input__select {
  position: relative;
  width: 100%;
}

.base-input__field--select-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  width: 100%;
  height: var(--input-height);
  padding: var(--input-padding);
  padding-right: 2.5rem;
  text-align: left;
  cursor: pointer;
}

.base-input__field--select-trigger.base-input__field--empty {
  color: var(--color-input-placeholder);
}

.base-input__field--select-trigger.base-input__field--open {
  border-color: var(--color-select-active);
}

.base-input__field--select-trigger.base-input__field--open.base-input__field--empty {
  color: var(--color-input-text);
}

.base-input__select-value {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.base-input__select-arrow {
  flex-shrink: 0;
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  transition: transform 0.2s ease;
}

.base-input__field--select-trigger.base-input__field--open .base-input__select-arrow {
  transform: translateY(-50%) rotate(180deg);
}

.base-input__dropdown {
  position: absolute;
  z-index: 100;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  max-height: 216px;
  margin: 0;
  padding: 0.5rem 0;
  list-style: none;
  background: var(--color-dropdown-bg);
  border-radius: var(--input-border-radius);
  box-shadow: 0 4px 20px var(--color-shadow);
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--color-scrollbar-thumb) var(--color-scrollbar-track);
}

.base-input__dropdown--floating {
  position: fixed;
  top: 0;
  left: 0;
  right: auto;
  box-shadow: 0 8px 24px var(--color-shadow-strong);
}

.base-input__dropdown::-webkit-scrollbar {
  width: 6px;
}

.base-input__dropdown::-webkit-scrollbar-track {
  background: var(--color-scrollbar-track);
  border-radius: 3px;
}

.base-input__dropdown::-webkit-scrollbar-thumb {
  background: var(--color-scrollbar-thumb);
  border-radius: 3px;
}

.base-input__dropdown::-webkit-scrollbar-thumb:hover {
  background: var(--color-input-placeholder);
}

.base-input__dropdown-option {
  padding: 0.75rem 1rem;
  font-family: var(--font-family-base);
  font-size: var(--font-size-input);
  line-height: var(--line-height-input);
  color: var(--color-input-text);
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.base-input__dropdown-option:hover {
  background: var(--color-input-bg);
}

.base-input__dropdown-enter-active,
.base-input__dropdown-leave-active {
  transition:
    opacity 0.15s ease,
    transform 0.15s ease;
}

.base-input__dropdown-enter-from,
.base-input__dropdown-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

.base-input__field--textarea {
  height: auto;
  min-height: 120px;
  resize: none;
  scrollbar-width: thin;
  scrollbar-color: var(--color-scrollbar-thumb) var(--color-scrollbar-track);
}

.base-input__field--textarea::-webkit-scrollbar {
  width: 6px;
}

.base-input__field--textarea::-webkit-scrollbar-track {
  background: var(--color-scrollbar-track);
  border-radius: 3px;
}

.base-input__field--textarea::-webkit-scrollbar-thumb {
  background: var(--color-scrollbar-thumb);
  border-radius: 3px;
}

.base-input__field--textarea::-webkit-scrollbar-thumb:hover {
  background: var(--color-input-placeholder);
}

@media (max-width: $breakpoint-mobile-max) {
  .base-input {
    gap: 4px;
    opacity: 1;
  }

  .base-input__label {
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 14px;
    line-height: 20px;
    letter-spacing: 0;
    color: var(--color-input-label);
  }

  .base-input__field {
    padding: 10px 16px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 14px;
    line-height: 20px;
    letter-spacing: 0;
    min-height: 40px;
    height: auto;
  }

  .base-input__field::placeholder {
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
    letter-spacing: 0;
  }

  .base-input__field--select-trigger {
    padding: 10px 16px;
    padding-right: 2.5rem;
    min-height: 40px;
    height: auto;
    font-size: 14px;
    line-height: 20px;
  }

  .base-input__field--textarea {
    padding: 10px 16px;
    height: 76px;
  }

  .base-input__dropdown-option {
    font-size: 14px;
    line-height: 20px;
  }
}
</style>
