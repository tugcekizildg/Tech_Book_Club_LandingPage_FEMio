<script setup lang="ts">
import FiveStars from './ui/FiveStars.vue';
import SectionLayout from './ui/SectionLayout.vue';
</script>
<template>
  <SectionLayout>
    <div class="container">
      <div class="testimonial-container">
        <FiveStars />
        <figure class="quote">
          <blockquote>
            <p class="text-preset-3">
              "This book club transformed my technical reading from a solitary
              activity into an enriching community experience. The discussions
              are gold!"
            </p>
          </blockquote>
          <figcaption>Sarah Chen, Software Architect</figcaption>
        </figure>
      </div>
    </div>
  </SectionLayout>
</template>
<style scoped>
.container {
  & .testimonial-container {
    text-align: center;

    @media (max-width: 64rem) {
      text-align: left;
    }
    & .quote {
      & blockquote {
        margin-block: var(--spacing-32);

        & .text-preset-3 {
          color: var(--clr-neutral-900);
        }
      }
    }
  }
}
</style>
