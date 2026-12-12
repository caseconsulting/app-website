<template>
  <div class="mb-6">
    <title-header main="true">
      <template #title>We've worked hard to get where we are today.</template>
    </title-header>
    <history class="mb-8" />
    <v-container>
      <timeline class="mb-8" />
    </v-container>
  </div>
</template>

<script setup>
import History from '@/components/about-us/History.vue';
import TitleHeader from '@/components/shared/TitleHeader.vue';
import Timeline from '@/components/about-us/Timeline.vue';
</script>
