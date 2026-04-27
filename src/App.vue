<template>
  <div class="app">
    <NavBar />
    <main>
      <HeroSection />
      <AboutSection />
      <FeaturesSection />
      <AiToolsSection />
      <FunToolsSection />
      <StatsSection />
    </main>
    <FooterSection />
  </div>
</template>

<script setup lang="ts">
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import AiToolsSection from './components/AiToolsSection.vue'
import FunToolsSection from './components/FunToolsSection.vue'
import StatsSection from './components/StatsSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
}
</style>
