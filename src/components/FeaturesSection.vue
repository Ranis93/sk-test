<template lang="pug">
section#features.features
  .container
    h2.features__title Наши возможности
    .features__grid
      .feature__card(
        v-for="feature in features"
        :key="feature.id"
      )
        .feature__icon
          span {{ feature.icon }}
        h3.feature__title {{ feature.title }}
        p.feature__desc {{ feature.description }}
</template>

<script setup lang="ts">
interface Feature {
  id: number
  icon: string
  title: string
  description: string
}

const features: Feature[] = [
  {
    id: 1,
    icon: '🚀',
    title: 'Светозвуковая сигнализация',
    description: 'Ваш надежный страж покоя и безопасности. Светозвуковая сигнализация — мощь, которую нельзя игнорировать.'
  },
  {
    id: 2,
    icon: '🎨',
    title: 'Face ID',
    description: 'Ваше лицо — ваш пароль. Защита данных с помощью нейронной сети.'
  },
  {
    id: 3,
    icon: '📱',
    title: 'Тревожная кнопка',
    description: 'Тревожная кнопка. Ваша невидимая линия обороны в любой критической ситуации.'
  }
]
</script>
<script lang="ts">
export default {}
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.features {
  padding: 6rem 2rem;
  background: $light-bg;

  @include mobile {
    padding: 4rem 1rem;
  }
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.features__title {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: $text-color;

  @include mobile {
    font-size: 2rem;
    margin-bottom: 2rem;
  }
}

.features__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.feature__card {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;

  &:hover {
    transform: translateY(-5px);
  }
}

.feature__icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature__title {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: $text-color;
}

.feature__desc {
  color: $text-light;
  line-height: 1.6;
}
</style>
