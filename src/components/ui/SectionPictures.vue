<script setup lang="ts">
defineProps<{
  src: ImageNames;
  alt: string;
  width: string | number;
  height: string | number;
  srcsetDesktop: ImageNames;
  srcsetTablet: ImageNames;
}>();

type ImageNames =
  | 'image-hero-mobile'
  | 'image-hero-tablet'
  | 'image-hero-desktop'
  | 'image-not-average-mobile'
  | 'image-not-average-tablet'
  | 'image-not-average-desktop'
  | 'image-read-together-mobile'
  | 'image-read-together-tablet'
  | 'image-read-together-desktop';

const getImageUrl = (name: ImageNames) => {
  return new URL(`../../assets/images/${name}.webp`, import.meta.url).href;
};
</script>
<template>
  <picture>
    <source media="(min-width: 64rem)" :srcset="getImageUrl(srcsetDesktop)" />
    <source media="(min-width: 40rem)" :srcset="getImageUrl(srcsetTablet)" />
    <img
      class="read-together-image"
      :src="getImageUrl(src)"
      :alt="alt"
      :width="width"
      :height="height" />
  </picture>
</template>
<style scoped>
.read-together-image {
  width: 100%;
  border-radius: var(--radius-20);
  @media (max-width: 64rem) {
    order: 0;
  }
}
</style>
