<script setup lang="ts">
const props = defineProps<{ variant?: 'default' | 'glow' | 'dark' }>();
</script>
<template>
  <div
    class="bg-multi"
    :class="{
      default: variant === 'default' || !variant,
      glow: variant === 'glow',
      dark: variant === 'dark',
    }">
    <slot />
  </div>
</template>
<style scoped>
.bg-multi {
  /* shared styles */

  background-color: var(--bg-color, var(--clr-neutral-100));
  background-image: var(--bg-image);
  background-repeat: var(--bg-repeat, no-repeat);
  background-position: var(--bg-position, bottom -35rem right -35rem);

  /* variant styles */
  &.default {
    --bg-image:
      url('../../assets/images/pattern-light-bg.svg'),
      url('../../assets/images/pattern-glow.svg');

    --bg-repeat: repeat, no-repeat;

    --bg-position: center, bottom -35rem right -35rem;
  }

  &.glow {
    --bg-image: url('../../assets/images/pattern-glow.svg');
    --bg-position: bottom -40rem right -40rem;
    border-radius: var(--radius-8);
  }

  &.dark {
    --bg-color: var(--clr-neutral-900);
    --bg-image: url('../../assets/images/pattern-dark-bg.svg');
    --bg-repeat: repeat;
    --bg-position: center;
  }
}
</style>
