<script setup lang="ts">
import SectionLayout from './ui/SectionLayout.vue';
import H2 from './ui/H2.vue';
import SectionPictures from './ui/SectionPictures.vue';
</script>
<template>
  <SectionLayout>
    <div class="container">
      <div class="grid-container">
        <SectionPictures
          src="image-read-together-mobile"
          alt="Reading together"
          width="686"
          height="638"
          srcsetDesktop="image-read-together-desktop"
          srcsetTablet="image-read-together-tablet" />
        <div class="read-together-content">
          <H2>Read together, grow together</H2>
          <ul class="list-items">
            <li class="list-item">
              Monthly curated tech reads selected by industry experts
            </li>
            <li class="list-item">
              Virtual in-person meetups for deep-dive discussions
            </li>
            <li class="list-item">Early access to new tech book releases</li>
            <li class="list-item">
              Another Q&A sessions with tech thought leaders
            </li>
          </ul>
        </div>
      </div>
    </div>
  </SectionLayout>
</template>
<style scoped>
.container {
  & .grid-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-80);
    align-items: center;

    @media (max-width: 64rem) {
      grid-template-columns: 1fr;
      gap: var(--spacing-64);
    }

    & .read-together-content {
      @media (max-width: 64rem) {
        order: -1;
      }

      & .list-items {
        margin-block-start: var(--spacing-32);
        list-style: none;
        padding-left: 0;
        & .list-item {
          padding-left: var(--spacing-42);
          background-image: url('../assets/images/icon-check.svg');
          background-repeat: no-repeat;
          background-position: left center;
          margin-block-end: var(--spacing-24);

          @media (max-width: 40rem) {
            margin-block-end: var(--spacing-16);
          }
        }
      }
    }
  }
}
</style>
