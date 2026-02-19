<script setup lang="ts">
import BaseButton from '@/components/base/BaseButton.vue'
import IconClose from '@/components/icons/IconClose.vue'
import IconCloseMobile from '@/components/icons/IconCloseMobile.vue'
import IconError from '@/components/icons/IconError.vue'
import IconSuccess from '@/components/icons/IconSuccess.vue'

export type ModalType = 'error' | 'success'

withDefaults(
  defineProps<{
    type?: ModalType
  }>(),
  { type: 'error' }
)

defineEmits<{
  close: []
}>()
</script>

<template>
  <div class="modal">
    <div class="modal__card">
      <button
        type="button"
        class="modal__close"
        aria-label="Закрыть"
        @click="$emit('close')"
      >
        <IconClose class="modal__close-icon modal__close-icon--desktop" />
        <IconCloseMobile class="modal__close-icon modal__close-icon--mobile" />
      </button>
      <div class="modal__content">
        <div class="modal__header">
          <template v-if="type === 'error'">
            <h2 class="modal__title">Что-то пошло не так</h2>
            <p class="modal__subtitle">Попробуйте заполнить форму позже</p>
          </template>
          <template v-else>
            <h2 class="modal__title">Спасибо, ваш ответ отправлен</h2>
            <p class="modal__subtitle">Свяжемся с вами в ближайшее время</p>
          </template>
        </div>
        <div class="modal__icon">
          <IconError v-if="type === 'error'" />
          <IconSuccess v-else />
        </div>
        <div class="modal__actions">
          <template v-if="type === 'error'">
            <BaseButton variant="primary" type="button" @click="$emit('close')">
              Попробовать снова
            </BaseButton>
            <BaseButton variant="secondary" type="button" @click="$emit('close')">
              Закрыть
            </BaseButton>
          </template>
          <div v-else class="modal__action-single">
            <BaseButton variant="primary" type="button" @click="$emit('close')">
              На главную
            </BaseButton>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@use '../assets/styles/variables' as *;

.modal {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: var(--color-modal-overlay);
  box-sizing: border-box;
}

.modal__card {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 44px;
  min-height: 320px;
  width: 637px;
  max-width: 100%;
  background: var(--vt-c-white);
  border-radius: 32px;
  box-sizing: border-box;
}

.modal__close {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 32px;
  height: 32px;
  padding: 0;
  border: none;
  border-radius: 8px;
  background: transparent;
  color: var(--color-input-label);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, color 0.2s;
}

.modal__close:hover {
  background: var(--color-chip-active-bg);
  color: var(--color-chip-active-text);
}

.modal__close-icon--mobile {
  display: none;
}

.modal__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 86px;
  width: 100%;
}

.modal__header {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.modal__title {
  font-family: 'DM Sans', sans-serif;
  font-weight: 700;
  font-style: normal;
  font-size: 34px;
  line-height: 46px;
  letter-spacing: 0;
  text-align: center;
  color: var(--color-form-title);
  margin: 0;
}

.modal__subtitle {
  font-family: 'DM Sans', sans-serif;
  font-weight: 400;
  font-style: normal;
  font-size: 14px;
  line-height: 20px;
  letter-spacing: 0;
  text-align: center;
  color: var(--color-modal-subtitle);
  margin: 0;
}

.modal__icon {
  margin: 8px 0;
  width: 157.359375px;
  height: 143.41476440429688px;
  opacity: 1;
}

.modal__icon :deep(svg) {
  width: 157.359375px;
  height: 143.41476440429688px;
  display: block;
}

.modal__actions {
  display: flex;
  gap: 28px;
  justify-content: center;
  width: 100%;
  margin-top: 8px;
}

.modal__action-single {
  width: 260.5px;
}

.modal__action-single :deep(button) {
  width: 100%;
}

@media (max-width: $breakpoint-mobile-max) {
  .modal {
    padding: 28px 11px 28px 11px;
    align-items: flex-start;
  }

  .modal__card {
    width: 297px;
    max-width: 100%;
    padding: 20px 20px 16px 12px;
    border-radius: 16px;
    min-height: auto;
    opacity: 1;
  }

  .modal__content {
    gap: 44px;
  }

  .modal__title {
    font-family: 'DM Sans', sans-serif;
    font-weight: 700;
    font-style: normal;
    font-size: 18px;
    line-height: 24px;
    letter-spacing: 0;
    text-align: center;
  }

  .modal__subtitle {
    font-family: 'DM Sans', sans-serif;
    font-weight: 400;
    font-style: normal;
    font-size: 12px;
    line-height: 16px;
    letter-spacing: 0;
    text-align: center;
  }

  .modal__icon {
    width: 99.99999237060547px;
    height: 91.13838195800781px;
  }

  .modal__icon :deep(svg) {
    width: 99.99999237060547px;
    height: 91.13838195800781px;
  }

  .modal__actions {
    flex-direction: column;
    gap: 20px;
    width: 100%;
  }

  .modal__actions :deep(button) {
    width: 100%;
  }

  .modal__close {
    top: 3px;
    right: 3px;
    width: 36px;
    height: 36px;
  }

  .modal__close-icon--desktop {
    display: none;
  }

  .modal__close-icon--mobile {
    display: block;
  }
}
</style>
