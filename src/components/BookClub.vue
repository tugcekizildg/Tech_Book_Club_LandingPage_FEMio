<script setup lang="ts">
import H2 from './ui/H2.vue';
import SectionLayout from './ui/SectionLayout.vue';
import SectionPictures from './ui/SectionPictures.vue';
</script>
<template>
  <SectionLayout>
    <div class="container">
      <div class="grid-layout">
        <div class="book-club-content">
          <H2>Not your average book <span class="circle-orange">club</span></H2>
          <p>
            Connect with a community that speaks your language - from
            <b>Python</b> to <b>TypeScript</b> and everything in between. Our
            discussions blend technical depth with practical applications.
          </p>
        </div>
        <SectionPictures
          src="image-not-average-mobile"
          alt="People discussing books"
          width="686"
          height="638"
          srcsetDesktop="image-not-average-desktop"
          srcsetTablet="image-not-average-tablet" />
        <div class="pattern-logo"></div>
      </div>
    </div>
  </SectionLayout>
</template>
<style scoped>
.container {
  & .grid-layout {
    position: relative;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-80);
    align-items: center;

    @media (max-width: 64rem) {
      grid-template-columns: 1fr;
      gap: var(--spacing-64);
    }

    & .book-club-content {
      & .circle-orange {
        position: relative;
        display: inline-block;
        z-index: 10;

        &::before {
          content: url('../assets/images/pattern-circle.png');
          position: absolute;
          top: -1px;
          left: -16px;
        }

        @media (max-width: 40rem) {
          &::before {
            top: -10px;
            left: -20px;
          }
        }
      }
      & p {
        margin-block-start: var(--spacing-24);
        line-height: 1.6;
        text-wrap: unset;
      }
    }

    & .pattern-logo {
      position: absolute;
      background-image: url('../assets/images/logos-tech.svg');
      top: 50%;
      left: 52%;
      transform: translate(-50%, 50%);
      width: 120px;
      height: 138px;

      @media (max-width: 64rem) {
        transform: unset;
        left: unset;
        top: unset;
        right: 5%;
        bottom: 5%;
      }

      @media (max-width: 40rem) {
        display: none;
      }
    }
  }
}
</style>
