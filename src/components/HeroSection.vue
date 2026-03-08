<script setup lang="ts">
import HeroHeader from './HeroHeader.vue';
import AppButton from './ui/AppButton.vue';
import UserStats from './UserStats.vue';
import SectionPictures from './ui/SectionPictures.vue';
import BgMultiPattern from './ui/BgMultiPattern.vue';
</script>
<template>
  <section id="hero">
    <BgMultiPattern>
      <div class="hero-layout container">
        <HeroHeader />
        <div class="hero-content">
          <div class="hero-grid">
            <div class="hero-text">
              <h1 class="text-preset-1">Join the ultimate tech book club</h1>
              <p class="hero-description">
                Turn your reading time into learning time with fellow tech
                enthusiasts. Get curated recommendations, join vibrant
                discussions, and level up your skills one chapter at a time.
              </p>
              <AppButton
                button-text="REVIEW MEMBERSHIP OPTIONS"
                icon="arrow-down" />
              <UserStats />
            </div>

            <SectionPictures
              src="image-hero-mobile"
              alt="People reading books"
              width="686"
              height="744"
              srcsetDesktop="image-hero-desktop"
              srcsetTablet="image-hero-tablet" />
          </div>
        </div>
      </div>
    </BgMultiPattern>
  </section>
</template>

<style scoped>
#hero {
  .hero-layout {
    & .hero-header {
      padding-top: var(--spacing-32);
    }

    & .hero-content {
      padding-block: var(--spacing-80);

      & .hero-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: var(--spacing-64);
        align-items: center;

        & .hero-text {
          & .text-preset-1 {
            background-image: var(--clr-text-gradient);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            -webkit-text-fill-color: transparent;
          }
          & .hero-description {
            margin-block: var(--spacing-32);
          }
        }

        & .hero-image {
          border-radius: var(--radius-8);
          overflow: hidden;
        }
      }
    }
  }
}
</style>
