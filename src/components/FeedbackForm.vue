<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import FeedbackFormDesktop from './FeedbackFormDesktop.vue'
import FeedbackFormMobile from './FeedbackFormMobile.vue'
import { BREAKPOINT_DESKTOP_MIN } from '@/constants/breakpoints'

const activeStars = ref(0)
const fio = ref('')
const email = ref('')
const phone = ref('')
const test = ref('')
const grade = ref('')
const extra = ref('')
const selectedChipPositive = ref<string[]>([])
const selectedChipNegative = ref<string[]>([])

const testOptions = [
  { value: 'test1', label: 'Тестовое задание 1' },
  { value: 'test2', label: 'Тестовое задание 2' },
]

const gradeOptions = [
  { value: 'junior', label: 'Junior' },
  { value: 'middle', label: 'Middle' },
  { value: 'senior', label: 'Senior' },
]

const isMobile = ref(false)

function checkBreakpoint(): void {
  isMobile.value = window.innerWidth < BREAKPOINT_DESKTOP_MIN
}

onMounted(() => {
  checkBreakpoint()
  window.addEventListener('resize', checkBreakpoint)
})
onUnmounted(() => {
  window.removeEventListener('resize', checkBreakpoint)
})

const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
const PHONE_FULL_LENGTH = 18

function validate(): boolean {
  const allFilled =
    activeStars.value > 0 &&
    fio.value.trim() !== '' &&
    email.value.trim() !== '' &&
    phone.value.length === PHONE_FULL_LENGTH &&
    test.value !== '' &&
    grade.value !== '' &&
    extra.value.trim() !== ''
  if (!allFilled) return false
  if (!EMAIL_REGEX.test(email.value.trim())) return false
  if (phone.value.length !== PHONE_FULL_LENGTH) return false
  return true
}

const emit = defineEmits<{
  validationError: []
  submitSuccess: []
}>()

function onSubmit(): void {
  if (!validate()) {
    emit('validationError')
    return
  }
  emit('submitSuccess')
}
</script>

<template>
  <FeedbackFormDesktop
    v-if="!isMobile"
    v-model:active-stars="activeStars"
    v-model:fio="fio"
    v-model:email="email"
    v-model:phone="phone"
    v-model:test="test"
    v-model:grade="grade"
    v-model:extra="extra"
    v-model:selected-chip-positive="selectedChipPositive"
    v-model:selected-chip-negative="selectedChipNegative"
    :test-options="testOptions"
    :grade-options="gradeOptions"
    @submit="onSubmit"
  />
  <FeedbackFormMobile
    v-else
    v-model:active-stars="activeStars"
    v-model:fio="fio"
    v-model:email="email"
    v-model:phone="phone"
    v-model:test="test"
    v-model:grade="grade"
    v-model:extra="extra"
    v-model:selected-chip-positive="selectedChipPositive"
    v-model:selected-chip-negative="selectedChipNegative"
    :test-options="testOptions"
    :grade-options="gradeOptions"
    @submit="onSubmit"
  />
</template>
