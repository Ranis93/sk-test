<template lang="pug">
form.subscription__form(@submit.prevent="handleSubmit")
  .form-group
    label(for="name") Имя
    input#name(
      type="text"
      v-model="form.name"
      :class="{ error: errors.name }"
      @blur="validateField('name')"
      placeholder="Ваше имя"
    )
    .error-message(v-if="errors.name") {{ errors.name }}

  .form-group
    label(for="email") Email
    input#email(
      type="email"
      v-model="form.email"
      :class="{ error: errors.email }"
      @blur="validateField('email')"
      placeholder="your@email.com"
    )
    .error-message(v-if="errors.email") {{ errors.email }}

  .form-group
    label(for="message") Сообщение
    textarea#message(
      v-model="form.message"
      :class="{ error: errors.message }"
      @blur="validateField('message')"
      placeholder="Расскажите о вашем проекте..."
      rows="4"
    )
    .error-message(v-if="errors.message") {{ errors.message }}

  Button(
    type="submit"
    :disabled="!isFormValid"
    primary
    full-width
  ) {{ isSubmitting ? 'Отправка...' : 'Отправить заявку' }}

  .success-message(v-if="isSuccess") Спасибо! Мы свяжемся с вами в ближайшее время.
</template>

<script setup lang="ts">
import { ref, computed, reactive } from 'vue'
import Button from './Button.vue'



interface FormData {
  name: string
  email: string
  message: string
}

interface FormErrors {
  name?: string
  email?: string
  message?: string
}

const form = reactive<FormData>({
  name: '',
  email: '',
  message: ''
})

const errors = reactive<FormErrors>({})
const isSubmitting = ref(false)
const isSuccess = ref(false)

const validateField = (field: keyof FormData): void => {
  switch (field) {
    case 'name':
      errors.name = form.name.length >= 2 ? undefined : 'Имя должно содержать минимум 2 символа'
      break
    case 'email':
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      errors.email = emailRegex.test(form.email) ? undefined : 'Введите корректный email'
      break
    case 'message':
      errors.message = form.message.length >= 10 ? undefined : 'Сообщение должно содержать минимум 10 символов'
      break
  }
}

const isFormValid = computed((): boolean => {
  return Object.keys(errors).every(key => !errors[key as keyof FormErrors]) &&
    form.name.length >= 2 &&
    form.email.length > 0 &&
    form.message.length >= 10
})

const handleSubmit = async (): Promise<void> => {
  Object.keys(form).forEach(field => validateField(field as keyof FormData))

  if (!isFormValid.value) return

  isSubmitting.value = true

  // Имитация отправки
  await new Promise(resolve => setTimeout(resolve, 2000))

  isSubmitting.value = false
  isSuccess.value = true

  // Очистка
  Object.keys(form).forEach(key => {
    form[key as keyof FormData] = ''
  })

  setTimeout(() => {
    isSuccess.value = false
  }, 5000)
}
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.subscription__form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 500;
  margin-bottom: 0.5rem;
  color: $text-color;
}

input,
textarea {
  padding: 0.75rem;
  border: 2px solid $border-color;
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s ease;

  &:focus {
    outline: none;
    border-color: $primary-color;
  }

  &.error {
    border-color: $error-color;
  }
}

textarea {
  resize: vertical;
  font-family: inherit;
}

.error-message {
  color: $error-color;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.success-message {
  color: $success-color;
  text-align: center;
  font-weight: 500;
  padding: 1rem;
  background: rgba($success-color, 0.1);
  border-radius: 5px;
}
</style>
