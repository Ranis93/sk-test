<template lang="pug">
section.hero
  .hero__content
    h1.hero__title Инновационные решения для вашего бизнеса
    p.hero__desc Защита имущества, контроль доступа на объект,повышение уровня безопасности для сотрудников.
    .hero__partnership
      Button(primary @click="scrollToContact") Начать сотрудничество
  .hero__image
    img(
      src="https://avatars.mds.yandex.net/i?id=eb82a05be2fd7360fde175617bb85bb4_sr-10160381-images-thumbs&n=13"
      alt="Современные технологии для бизнеса"
      loading="lazy"
    )
</template>

<script setup lang="ts">
import Button from './Button.vue'

const scrollToContact = (): void => {
  const contactSection = document.getElementById('contact')
  contactSection?.scrollIntoView({ behavior: 'smooth' })
}
</script>
<script lang="ts">
export default {}
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  min-height: 20vh;
  padding: 8rem 2rem 4rem;
  max-width: 1200px;
  margin: 0 auto;

  @include tablet {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 2rem;
  }

  @include mobile {
    padding: 6rem 1rem 2rem;
  }
}

.hero__content {
  animation: fadeInUp 1s ease;

  @include tablet {
    order: 2;
  }
}

.hero__title {
  font-size: 3rem;
  font-weight: 700;
  color: $text-color;
  margin-bottom: 1.5rem;
  line-height: 1.2;

  @include mobile {
    font-size: 2rem;
  }
}

.hero__desc {
  font-size: 1.2rem;
  color: $text-light;
  margin-bottom: 2rem;
  line-height: 1.6;

  @include mobile {
    font-size: 1rem;
  }
}

.hero__partnership {
  display: flex;
  gap: 1rem;

  @include tablet {
    justify-content: center;
  }

  @include mobile {
    flex-direction: column;
    align-items: center;
  }
}

.hero__image {
  animation: fadeIn 1s ease 0.5s both;

  img {
    width: 100%;
    height: auto;
    border-radius: 10px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);

    @include tablet {
      max-width: 500px;
      margin: 0 auto;
    }
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
</style>
