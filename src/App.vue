<script setup lang="ts">
import { ref } from 'vue'
import FeedbackForm from './components/FeedbackForm.vue'
import Modal from './components/Modal.vue'

type ModalType = 'error' | 'success'
const modalType = ref<ModalType | null>(null)
const formKey = ref(0)

function onValidationError(): void {
  modalType.value = 'error'
}

function onSubmitSuccess(): void {
  modalType.value = 'success'
}

function closeModal(): void {
  const wasSuccess = modalType.value === 'success'
  modalType.value = null
  if (wasSuccess) {
    formKey.value += 1
  }
}
</script>

<template>
  <div class="app">
    <Transition name="fade" mode="out-in">
      <FeedbackForm
        v-if="modalType === null"
        :key="formKey"
        @validation-error="onValidationError"
        @submit-success="onSubmitSuccess"
      />
      <Modal
        v-else-if="modalType"
        :key="'modal-' + modalType"
        :type="modalType"
        @close="closeModal"
      />
    </Transition>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  justify-content: center;
  padding: 28px 0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
