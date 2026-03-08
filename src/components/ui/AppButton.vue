<script setup lang="ts">
defineProps<{
  buttonText?: string;
  icon?: 'arrow-down' | 'arrow-up';
}>();
</script>
<template>
  <a
    href="#"
    class="text-preset-6 btn"
    :class="{
      'btn-icon': icon,
      'icon-arrow-down': icon === 'arrow-down',
      'icon-arrow-up': icon === 'arrow-up',
    }"
    >{{ buttonText }}</a
  >
</template>
<style scoped>
.btn {
  display: inline-block;
  font-family: var(--ff-martian-mono);
  color: var(--clr-neutral-900);
  padding: var(--spacing-20) var(--spacing-24);
  border: 2px solid var(--clr-neutral-900);
  border-radius: var(--radius-8);
  background-color: var(--clr-light-salmon-50);
  text-transform: uppercase;
  text-align: center;

  &.btn-icon {
    padding-right: var(--spacing-64);
    background-repeat: no-repeat;
    background-position: right var(--spacing-24) center;
  }

  &.icon-arrow-down {
    background-image: url('../../assets/images/icon-arrow-down.svg');
  }

  &.icon-arrow-up {
    border-color: var(--clr-neutral-0);
    background-color: transparent;
    color: var(--clr-neutral-0);
    background-image: url('../../assets/images/icon-arrow-up.svg');
  }
}
</style>
