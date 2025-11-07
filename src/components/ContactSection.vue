<template lang="pug">
section#contact.contact
  .container
    h2.contact__title Свяжитесь с нами
    .contact__content
      .contact__info
        h3 Начните сотрудничать уже сегодня
        p Готовы обсудить ваши идеи? Оставьте заявку и мы свяжемся с вами в течение 24 часов.
        .contact__details
          .contact__item
            strong Email:
            span test@sarmatconnect.ru
          .contact__item
            strong Телефон:
            span +7 (999) 999-99-99
      SubscriptionForm
</template>

<script setup lang="ts">
import SubscriptionForm from './SubscriptionForm.vue'
</script>
<script lang="ts">
export default {}
</script>
<style lang="scss" scoped>
@use '../styles/variables' as *;

.contact {
  padding: 6rem 2rem;

  @include mobile {
    padding: 4rem 1rem;
  }
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;

  @include tablet {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

.contact__title {
  grid-column: 1 / -1;
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 2rem;
  color: $text-color;

  @include mobile {
    font-size: 2rem;
  }
}

.contact__info {
  h3 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
    color: $text-color;
  }

  p {
    color: $text-light;
    line-height: 1.6;
    margin-bottom: 2rem;
  }
}

.contact__details {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact__item {
  display: flex;
  gap: 0.5rem;

  strong {
    color: $text-color;
  }

  span {
    color: $text-light;
  }
}
</style>
