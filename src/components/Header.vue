<template lang="pug">
header.header
  nav.nav
    .nav__brand
      h1.logo Sarmat Connect
    .nav__menu
      a.nav__link(href="#features") Возможности
      a.nav__link(href="#contact") Контакты
</template>

<script setup lang="ts">
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.header {
  position: fixed;
  top: 0;
  width: 100%;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  z-index: 1000;
  padding: 1rem 0;
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;

  @include mobile {
    flex-direction: column;
    gap: 1rem;
  }
}

.logo {
  color: $primary-color;
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0;
}

.nav__menu {
  display: flex;
  gap: 2rem;

  @include mobile {
    gap: 1rem;
  }
}

.nav__link {
  color: $text-color;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s ease;

  &:hover {
    color: $primary-color;
  }
}
</style>
