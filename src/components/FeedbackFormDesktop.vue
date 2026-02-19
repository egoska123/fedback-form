<script setup lang="ts">
import StarRating from '@/components/base/StarRating.vue'
import BaseInput from '@/components/base/BaseInput.vue'
import BaseChipGroup from '@/components/base/BaseChipGroup.vue'
import BaseButton from '@/components/base/BaseButton.vue'
import IconClose from '@/components/icons/IconClose.vue'

export interface GradeOption {
  value: string
  label: string
}

defineProps<{
  activeStars: number
  fio: string
  email: string
  phone: string
  test: string
  grade: string
  extra: string
  selectedChipPositive: string[]
  selectedChipNegative: string[]
  testOptions: GradeOption[]
  gradeOptions: GradeOption[]
}>()

const emit = defineEmits<{
  'update:activeStars': [value: number]
  'update:fio': [value: string]
  'update:email': [value: string]
  'update:phone': [value: string]
  'update:test': [value: string]
  'update:grade': [value: string]
  'update:extra': [value: string]
  'update:selectedChipPositive': [value: string[]]
  'update:selectedChipNegative': [value: string[]]
  submit: []
}>()
</script>

<template>
  <div class="feedback-form feedback-form--desktop">
    <button type="button" class="feedback-form__close" aria-label="Закрыть">
      <IconClose />
    </button>
    <form class="feedback-form__inner" @submit.prevent="emit('submit')">
      <div class="feedback-form__content">
        <div class="feedback-form__header">
          <div class="feedback-form__header-title">
            <h1>Форма обратной связи</h1>
            <p>Пожалуйста, оцените свой опыт прохождения тестового</p>
          </div>
          <div class="feedback-form__header-rating">
            <StarRating
              :model-value="activeStars"
              :maxStars="5"
              @update:model-value="emit('update:activeStars', $event)"
            />
          </div>
          <Transition name="chips-appear" mode="out-in">
            <BaseChipGroup
              v-if="activeStars > 0 && activeStars >= 4"
              key="positive"
              :model-value="selectedChipPositive"
              type="positive"
              @update:model-value="emit('update:selectedChipPositive', $event)"
            />
            <BaseChipGroup
              v-else-if="activeStars > 0 && activeStars <= 3"
              key="negative"
              :model-value="selectedChipNegative"
              type="negative"
              @update:model-value="emit('update:selectedChipNegative', $event)"
            />
          </Transition>
        </div>
        <div class="feedback-form__body">
          <div class="feedback-form__body-content">
            <div class="feedback-form__body-row">
              <BaseInput
                :model-value="fio"
                type="text"
                label="ФИО"
                placeholder="Иван Иванов"
                @update:model-value="emit('update:fio', $event)"
              />
              <BaseInput
                :model-value="email"
                type="text"
                label="Почта"
                placeholder="Текст"
                @update:model-value="emit('update:email', $event)"
              />
            </div>
            <div class="feedback-form__body-row">
              <BaseInput
                :model-value="phone"
                type="phone"
                label="Номер телефона"
                @update:model-value="emit('update:phone', $event)"
              />
              <BaseInput
                :model-value="test"
                type="select"
                label="Тест"
                placeholder="Выберите"
                :options="testOptions"
                @update:model-value="emit('update:test', $event)"
              />
            </div>
            <div class="feedback-form__body-row">
              <BaseInput
                :model-value="grade"
                type="select"
                label="Грейд"
                placeholder="Выберите"
                :options="gradeOptions"
                @update:model-value="emit('update:grade', $event)"
              />
            </div>
            <BaseInput
              :model-value="extra"
              type="textarea"
              label="Дополнительная информация"
              placeholder="Что понравилось и не понравилось"
              @update:model-value="emit('update:extra', $event)"
            />
          </div>
        </div>
      </div>
      <div class="feedback-form__footer">
        <BaseButton variant="secondary" type="button">Отменить</BaseButton>
        <BaseButton variant="primary" type="submit">Отправить</BaseButton>
      </div>
    </form>
  </div>
</template>

<style scoped>
.feedback-form {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 40px;
  padding: 44px;
  background: var(--vt-c-white);
  border-radius: 32px;
  width: 637px;
}

.feedback-form__close {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 32px;
  height: 32px;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-input-placeholder);
  transition: color 0.2s, background 0.2s;
  border-radius: 8px;
}

.feedback-form__close:hover {
  color: var(--color-input-label);
  background: var(--color-chip-inactive-bg);
}

.feedback-form__content {
  display: flex;
  flex-direction: column;
  gap: 36px;
}

.feedback-form__header {
  display: flex;
  flex-direction: column;
  gap: 20px;
  align-items: center;
}

.feedback-form__header-title {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.feedback-form__header-title h1 {
  font-family: var(--font-family-base);
  font-weight: 700;
  font-style: normal;
  font-size: var(--font-size-form-title);
  line-height: var(--line-height-form-title);
  letter-spacing: 0;
  text-align: center;
  color: var(--color-form-title);
  margin: 0;
}

.feedback-form__header-title p {
  font-family: var(--font-family-base);
  font-weight: 400;
  font-size: var(--font-size-label);
  line-height: var(--line-height-label);
  letter-spacing: 0;
  text-align: center;
  color: var(--color-form-subtitle);
  margin: 0;
}

.feedback-form__body-content {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.feedback-form__body-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
}

.feedback-form__inner {
  display: flex;
  flex-direction: column;
  gap: 40px;
  width: 100%;
}

.feedback-form__footer {
  display: flex;
  gap: 28px;
  justify-content: center;
}

.chips-appear-enter-active,
.chips-appear-leave-active {
  transition: opacity 0.5s cubic-bezier(0.4, 0, 0.2, 1),
    transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

.chips-appear-enter-from {
  opacity: 0;
  transform: translateY(-6px);
}

.chips-appear-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
