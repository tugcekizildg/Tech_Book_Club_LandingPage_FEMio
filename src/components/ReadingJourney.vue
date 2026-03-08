<script setup lang="ts">
import BgMultiPattern from './ui/BgMultiPattern.vue';
import H2 from './ui/H2.vue';
import SectionLayout from './ui/SectionLayout.vue';
</script>
<template>
  <SectionLayout>
    <div class="container">
      <BgMultiPattern>
        <div class="section-paddings">
          <H2>Your tech reading journey</H2>
          <ol class="list-items text-preset-6">
            <li class="list-item"><span>1</span>Choose your membership tier</li>
            <li class="list-item">
              <span>2</span>Get your monthly book selection
            </li>
            <li class="list-item"><span>3</span>Join our discussion forums</li>
            <li class="list-item"><span>4</span>Attend exclusive meetups</li>
          </ol>
        </div>
      </BgMultiPattern>
    </div>
  </SectionLayout>
</template>
<style scoped>
.container {
  & .section-paddings {
    padding-block: var(--spacing-80) 4.375rem;
    padding-inline: 3.75rem;

    @media (max-width: 64rem) {
      padding-block-end: var(--spacing-80);
      padding-inline: var(--spacing-32);
    }

    @media (max-width: 40rem) {
      padding-block: var(--spacing-64);
      padding-inline: var(--spacing-16);
    }

    & h2 {
      text-align: center;
      max-width: 20ch;
      margin-inline: auto;
      margin-block-end: var(--spacing-64);

      @media (max-width: 64rem) {
        margin-block-end: var(--spacing-48);
        text-align: left;
        margin-inline: unset;
        max-width: 23ch;
        text-wrap: unset;
      }
    }

    & .list-items {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: var(--spacing-40);
      list-style: none;
      padding-left: 0;
      font-family: var(--ff-martian-mono);
      color: var(--clr-neutral-900);

      @media (max-width: 64rem) {
        grid-template-columns: 1fr;
        gap: var(--spacing-32);
      }

      & .list-item {
        display: flex;
        flex-direction: column;
        gap: var(--spacing-20);

        &:not(:last-child) {
          background-image: url('../assets/images/pattern-arrow.svg');
          background-repeat: no-repeat;
          background-position: top right;

          @media (max-width: 64rem) {
            background-image: none;
          }
        }

        & span {
          display: inline-block;
          border: 2px solid var(--clr-neutral-900);
          border-radius: var(--radius-4);
          width: 40px;
          height: 40px;
          display: flex;
          align-items: center;
          justify-content: center;
        }
      }
    }
  }
}

.bg-multi {
  border-radius: var(--radius-12);
}
</style>
