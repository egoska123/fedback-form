<script setup lang="ts">
import { ref, computed } from 'vue'
import BaseInput from '@/components/base/BaseInput.vue'
import BaseButton from '@/components/base/BaseButton.vue'
import BaseChipGroup from '@/components/base/BaseChipGroup.vue'
import StarRating from '@/components/base/StarRating.vue'
import ProgressBar from '@/components/base/ProgressBar.vue'
import IconCloseMobile from '@/components/icons/IconCloseMobile.vue'

const PHONE_FULL_LENGTH = 18

export interface GradeOption {
  value: string
  label: string
}

const props = defineProps<{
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

const currentStep = ref(1)
const stepTransitionName = ref<'step-forward' | 'step-backward'>('step-forward')

const progressPercent = computed(() => {
  const filled = [
    props.fio.trim() !== '',
    props.email.trim() !== '',
    props.phone.length === PHONE_FULL_LENGTH,
    props.test !== '',
    props.activeStars > 0,
    props.grade !== '',
    props.extra.trim() !== '',
  ]
  const count = filled.filter(Boolean).length
  return Math.round((count / 7) * 100)
})

function goNext(): void {
  stepTransitionName.value = 'step-forward'
  currentStep.value = 2
}

function goBack(): void {
  stepTransitionName.value = 'step-backward'
  currentStep.value = 1
}
</script>

<template>
  <div class="feedback-form feedback-form--mobile">
    <button type="button" class="feedback-form-mobile__close" aria-label="Закрыть">
      <IconCloseMobile />
    </button>

    <form
      class="feedback-form-mobile__form"
      @submit.prevent="currentStep === 2 ? emit('submit') : goNext()"
    >
      <Transition :name="stepTransitionName" mode="out-in">
        <div v-if="currentStep === 1" key="step1" class="feedback-form-mobile__step">
          <div class="feedback-form-mobile__top">
            <div class="feedback-form-mobile__head">
              <h1 class="feedback-form-mobile__title">Форма обратной связи</h1>
              <p class="feedback-form-mobile__subtitle">
                Пожалуйста, оцените свой опыт <br />
                прохождения тестового
              </p>
            </div>
            <div class="feedback-form-mobile__fields">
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
          </div>
          <div class="feedback-form-mobile__bottom">
            <ProgressBar :value="progressPercent" class="feedback-form-mobile__progress" />
            <div class="feedback-form-mobile__actions">
              <BaseButton variant="secondary" type="button">Отменить</BaseButton>
              <BaseButton variant="primary" type="submit">Далее</BaseButton>
            </div>
          </div>
        </div>
        <div v-else key="step2" class="feedback-form-mobile__step">
          <div class="feedback-form-mobile__top">
            <div class="feedback-form-mobile__head-content">
              <div class="feedback-form-mobile__head">
                <h1 class="feedback-form-mobile__title">Форма обратной связи</h1>
                <p class="feedback-form-mobile__subtitle">
                  Пожалуйста, оцените свой опыт <br />
                  прохождения тестового
                </p>
              </div>
              <div class="feedback-form-mobile__rating">
                <StarRating
                  :model-value="activeStars"
                  :maxStars="5"
                  @update:model-value="emit('update:activeStars', $event)"
                />
              </div>
            </div>
            <div class="feedback-form-mobile__fields">
              <div
                class="feedback-form-mobile__chips-wrap"
                :class="{ 'feedback-form-mobile__chips-wrap--visible': activeStars > 0 }"
              >
                <Transition name="chips-appear" mode="out-in">
                  <BaseChipGroup
                    v-if="activeStars > 0 && activeStars >= 4"
                    key="positive"
                    :model-value="selectedChipPositive"
                    type="positive"
                    mobile
                    @update:model-value="emit('update:selectedChipPositive', $event)"
                  />
                  <BaseChipGroup
                    v-else-if="activeStars > 0 && activeStars <= 3"
                    key="negative"
                    :model-value="selectedChipNegative"
                    type="negative"
                    mobile
                    @update:model-value="emit('update:selectedChipNegative', $event)"
                  />
                </Transition>
              </div>
              <BaseInput
                :model-value="grade"
                type="select"
                label="Грейд"
                placeholder="Выберите"
                :options="gradeOptions"
                @update:model-value="emit('update:grade', $event)"
              />
              <BaseInput
                :model-value="extra"
                type="textarea"
                label="Дополнительная информация"
                placeholder="Что понравилось и не понравилось"
                @update:model-value="emit('update:extra', $event)"
              />
            </div>
          </div>
          <div class="feedback-form-mobile__bottom">
            <ProgressBar :value="progressPercent" class="feedback-form-mobile__progress" />
            <div class="feedback-form-mobile__actions">
              <BaseButton variant="secondary" type="button" @click.prevent="goBack">
                Назад
              </BaseButton>
              <BaseButton variant="primary" type="submit">Отправить</BaseButton>
            </div>
          </div>
        </div>
      </Transition>
    </form>
  </div>
</template>

<style scoped>
.feedback-form--mobile {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  width: 297px;
  height: 538px;
  max-width: 100%;
  min-height: 400px;
  padding: 20px 20px 16px 12px;
  background: var(--vt-c-white);
  border-radius: 16px;
  box-sizing: border-box;
  opacity: 1;
}

.feedback-form-mobile__close {
  position: absolute;
  top: 3px;
  right: 3px;
  width: 36px;
  height: 36px;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.feedback-form-mobile__form {
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex: 1;
  min-height: 0;
}

.feedback-form-mobile__step {
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex: 1;
  min-height: 0;
}

.step-forward-enter-active,
.step-forward-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}

.step-forward-enter-from {
  opacity: 0;
  transform: translateX(12px);
}

.step-forward-leave-to {
  opacity: 0;
  transform: translateX(-12px);
}

.step-backward-enter-active,
.step-backward-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}

.step-backward-enter-from {
  opacity: 0;
  transform: translateX(-12px);
}

.step-backward-leave-to {
  opacity: 0;
  transform: translateX(12px);
}

.feedback-form-mobile__bottom {
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex-shrink: 0;
}

.feedback-form-mobile__top {
  display: flex;
  flex-direction: column;
  gap: 16px;
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}

.feedback-form-mobile__head {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.feedback-form-mobile__head-content {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.feedback-form-mobile__title {
  font-family: 'DM Sans', sans-serif;
  font-weight: 700;
  font-style: normal;
  font-size: 18px;
  line-height: 24px;
  letter-spacing: 0;
  text-align: center;
  color: var(--color-form-title);
  margin: 0;
}

.feedback-form-mobile__subtitle {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-style: normal;
  font-size: 12px;
  line-height: 16px;
  letter-spacing: 0;
  text-align: center;
  color: var(--color-modal-subtitle);
  margin: 0;
}

.feedback-form-mobile__fields {
  display: flex;
  flex-direction: column;
  gap: 16px;
  transition: gap 0.55s cubic-bezier(0.4, 0, 0.2, 1);
}

.feedback-form-mobile__chips-wrap {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.55s cubic-bezier(0.4, 0, 0.2, 1);
}

.feedback-form-mobile__chips-wrap--visible {
  max-height: 140px;
}

.chips-appear-enter-active,
.chips-appear-leave-active {
  transition:
    opacity 0.5s cubic-bezier(0.4, 0, 0.2, 1),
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

.feedback-form-mobile__rating {
  display: flex;
  justify-content: center;
}

.feedback-form-mobile__progress {
  flex-shrink: 0;
}

.feedback-form-mobile__actions {
  display: flex;
  gap: 12px;
  justify-content: center;
}
</style>
