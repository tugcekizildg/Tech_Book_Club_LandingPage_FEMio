<script setup lang="ts"></script>
<template>
  <section class="section-layout container">
    <slot />
  </section>
</template>
<style scoped>
.section-layout {
  margin-block: var(--spacing-120);

  @media (max-width: 64rem) {
    margin-block: var(--spacing-80);
  }

  @media (max-width: 40rem) {
    margin-block: var(--spacing-64);
  }
}
</style>
