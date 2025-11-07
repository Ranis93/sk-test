<template lang="pug">
button.button(
  :class="classes"
  :disabled="disabled"
  @click="$emit('click')"
)
  slot
</template>

<script setup lang="ts">
import { computed, defineEmits, withDefaults, defineProps } from 'vue'

interface Props {
  primary?: boolean
  disabled?: boolean
  fullWidth?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  primary: false,
  disabled: false,
  fullWidth: false
})

defineEmits<{
  click: []
}>()

const classes = computed(() => ({
  'button--primary': props.primary,
  'button--disabled': props.disabled,
  'button--full-width': props.fullWidth
}))
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.button {
  padding: 0.75rem 1.5rem;
  border: 2px solid $primary-color;
  background: transparent;
  color: $primary-color;
  font-size: 1rem;
  font-weight: 500;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  display: inline-block;
  text-align: center;

  &:hover:not(.button--disabled) {
    background: $primary-color;
    color: white;
  }

  &--primary {
    background: $primary-color;
    color: white;

    &:hover:not(.button--disabled) {
      background: $primary-color;
      border-color: $primary-color;
    }
  }

  &--disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  &--full-width {
    width: 100%;
  }
}
</style>
