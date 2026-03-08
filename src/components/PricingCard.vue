<script setup lang="ts">
import AppButton from './ui/AppButton.vue';
import BgMultiPattern from './ui/BgMultiPattern.vue';

type PricingCardProps = {
  title: string;
  price: string;
  duration?: string;
  features: string[];
  recommended?: boolean;
  isCustom?: boolean;
};

const props = defineProps<PricingCardProps>();

const getButtonText = () => (props.isCustom ? 'Talk to us' : 'Subscribe Now');
</script>
<template>
  <component
    :is="recommended ? BgMultiPattern : 'div'"
    :variant="recommended ? 'glow' : 'default'">
    <article class="pricing-card" :class="{ recommended: recommended }">
      <div class="card-header">
        <h3 class="card-title text-preset-4">{{ title }}</h3>
        <div class="price-container">
          <span class="price text-preset-3">{{ price }}</span>
          <span class="duration">{{ duration }}</span>
        </div>
      </div>
      <div class="card-divider"></div>

      <ul class="features-list">
        <li class="list-item" v-for="(feature, index) in features" :key="index">
          {{ feature }}
        </li>
      </ul>

      <div class="card-footer">
        <AppButton :button-text="getButtonText()" />
      </div>
    </article>
  </component>
</template>
<style scoped>
.pricing-card {
  border: 1px solid var(--clr-neutral-200);
  border-radius: var(--radius-8);
  padding: var(--spacing-24);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-24);

  &.recommended {
    padding-block: var(--spacing-40);
    width: 350px;

    @media (max-width: 64rem) {
      width: 100%;
      padding-block: var(--spacing-24);
    }
  }

  & .card-header {
    & .card-title {
      margin-block-end: var(--spacing-24);
      color: var(--clr-neutral-900);
    }

    & .price-container {
      display: flex;
      align-items: center;
      gap: var(--spacing-8);
      & .price {
        color: var(--clr-neutral-900);
      }
    }
  }

  & .card-divider {
    height: 1px;
    background-color: var(--clr-neutral-200);
    margin-inline: -var(--spacing-24);
  }

  & .features-list {
    padding-left: 0;
    list-style: none;

    & .list-item {
      padding-left: var(--spacing-42);
      background-image: url('../assets/images/icon-check.svg');
      background-repeat: no-repeat;
      background-position: left center;

      &:not(:last-child) {
        margin-block-end: var(--spacing-16);
      }
    }
  }

  & .card-footer {
    margin-block-start: var(--spacing-8);

    &:deep(.btn) {
      width: 100%;
    }
  }
}
</style>
