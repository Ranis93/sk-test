<template lang="pug">
footer.footer
  .container
    .footer__content
      .footer__section
        h3 Sarmat Connect
        p Защита имущества, контроль доступа на объект, повышение уровня безопасности для сотрудников.
      .footer__section
        h4 Контакты
        p hello@sarmatconnect.ru
        p +7 (999) 123-45-67
      .footer__section
        h4 Социальные сети
        .social__links
          a.social__link(href="#") Twitter
          a.social__link(href="#") LinkedIn
          a.social__link(href="#") GitHub
    .footer__bottom
      p &copy; 2025 Sarmat Connect. Все права защищены.
</template>

<script setup lang="ts">
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.footer {
  background: $dark-bg;
  color: white;
  padding: 3rem 2rem 1rem;

  @include mobile {
    padding: 2rem 1rem 1rem;
  }
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.footer__content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer__section {

  h3,
  h4 {
    margin-bottom: 1rem;
  }

  p {
    color: rgba(255, 255, 255, 0.8);
    line-height: 1.6;
  }
}

.social__links {
  display: flex;
  gap: 1rem;
}

.social__link {
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  transition: color 0.3s ease;

  &:hover {
    color: white;
  }
}

.footer__bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding-top: 1rem;
  text-align: center;
  color: rgba(255, 255, 255, 0.6);
}
</style>
