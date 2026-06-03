<template>
  <div class="min-h-screen bg-pink-50 text-slate-800">
    <TopBar />
    <HeroSection />
    <ProgressBar />
    <GridView />
    <FooterSection />
  </div>
</template>

<script setup>
import TopBar from './components/TopBar.vue';
import HeroSection from './components/HeroSection.vue';
import ProgressBar from './components/ProgressBar.vue';
import GridView from './components/GridView.vue';
import FooterSection from './components/FooterSection.vue';
</script>