<script setup lang="ts">
import HeroSection from './components/HeroSection.vue';
import ReadTogether from './components/ReadTogether.vue';
import BookClub from './components/BookClub.vue';
import MainLayout from './layouts/MainLayout.vue';
import ReadingJourney from './components/ReadingJourney.vue';
import MembershipOptions from './components/MembershipOptions.vue';
import Testimonials from './components/Testimonials.vue';
</script>

<template>
  <MainLayout>
    <HeroSection />
    <ReadTogether />
    <BookClub />
    <ReadingJourney />
    <MembershipOptions />
    <Testimonials />
  </MainLayout>
</template>

<style scoped></style>
