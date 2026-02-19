<script setup lang="ts">
import IconStarFilled from '@/components/icons/IconStarFilled.vue'
import IconStarOutline from '@/components/icons/IconStarOutline.vue'

export interface StarRatingProps {
  maxStars?: number
  className?: string
  style?: Record<string, string> | string
}

const props = withDefaults(defineProps<StarRatingProps>(), {
  maxStars: 5,
})

const model = defineModel<number>({ default: 0 })

function selectStar(index: number): void {
  const value = index + 1
  model.value = value
}

function isActive(index: number): boolean {
  return index < model.value
}
</script>

<template>
  <div
    class="star-rating"
    :class="className"
    :style="style"
    role="group"
    aria-label="Оценка звёздами"
  >
    <button
      v-for="(_, index) in maxStars"
      :key="index"
      type="button"
      class="star-rating__star"
      :class="{ 'star-rating__star--active': isActive(index) }"
      :aria-label="`${index + 1} из ${maxStars}`"
      :aria-pressed="isActive(index)"
      @click="selectStar(index)"
    >
      <IconStarFilled v-if="isActive(index)" class="star-rating__icon" />
      <IconStarOutline v-else class="star-rating__icon" />
    </button>
  </div>
</template>

<style lang="scss" scoped>
@use '../../assets/styles/variables' as *;

.star-rating {
  display: inline-flex;
  gap: 22px;
  align-items: center;
}

.star-rating__star {
  width: 44px;
  height: 44px;
  padding: 0;
  border: none;
  background: none;
  cursor: pointer;
  color: var(--color-star-inactive);
  display: flex;
  align-items: center;
  justify-content: center;
  transition:
    color 0.15s ease,
    transform 0.15s ease;
}

.star-rating__star:hover {
  color: var(--color-star-active);
  transform: scale(1.1);
}

.star-rating__star:focus-visible {
  outline: 2px solid var(--color-star-active);
  outline-offset: 2px;
}

.star-rating__star--active {
  color: var(--color-star-active);
}

.star-rating__icon {
  width: 33px;
  height: 33px;
  flex-shrink: 0;
  display: block;
}

@media (max-width: $breakpoint-mobile-max) {
  .star-rating {
    gap: 8px;
  }

  .star-rating__star {
    width: 32px;
    height: 32px;
  }

  .star-rating__icon {
    width: 24px;
    height: 24px;
  }
}
</style>
