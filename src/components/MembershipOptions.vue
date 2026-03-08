<script setup lang="ts">
import { ref } from 'vue';
import SectionLayout from './ui/SectionLayout.vue';
import H2 from './ui/H2.vue';
import PricingCard from './PricingCard.vue';

type PricingPlan = {
  title: string;
  price: string;
  duration?: string;
  features: string[];
  recommended?: boolean;
  isCustom?: boolean;
};

const pricingPlans = ref<PricingPlan[]>([
  {
    title: 'Starter',
    price: '$19',
    duration: '/month',
    features: ['1 book/month', 'Online forums'],
  },
  {
    title: 'Pro',
    price: '$29',
    duration: '/month',
    features: ['2 books/month', 'Virtual meetups'],
    recommended: true,
  },
  {
    title: 'Enterprise',
    price: 'Custom',
    features: ['Team access', 'Private sessions'],
    isCustom: true,
  },
]);
</script>
<template>
  <SectionLayout>
    <div class="container">
      <H2>Membership Options</H2>
      <div class="pricing-grid">
        <PricingCard
          v-for="plan in pricingPlans"
          :key="plan.title"
          v-bind="plan" />
      </div>
    </div>
  </SectionLayout>
</template>
<style scoped>
.container {
  & h2 {
    text-align: center;
    margin-block-end: var(--spacing-64);

    @media (max-width: 64rem) {
      text-align: left;
      margin-block-end: var(--spacing-40);
    }

    @media (max-width: 40rem) {
      margin-block-end: var(--spacing-24);
    }
  }

  & .pricing-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(286px, auto));
    gap: var(--spacing-24);
    justify-content: center;
    align-items: center;

    @media (max-width: 64rem) {
      justify-content: stretch;
    }
  }
}
</style>
