<script setup lang="ts"></script>
<template>
  <img
    v-for="n in 5"
    :key="n"
    src="../../assets/images/icon-star.svg"
    alt="star icon"
    width="24"
    height="24" />
</template>
<style scoped>
img {
  display: inline-block;
}
</style>
