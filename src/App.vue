<template>
  <div class="min-h-screen bg-gray-50">
    <WeatherNav />
    <HeroSection />
    <WeatherDisplay />
    <ForecastSection />
    <ProfessionalCollections />
    <WeatherDataInfo />
    <!-- Added TeamSection component and removed TeamModal -->
    <TeamSection />
    <WeatherAssistant />
  </div>
</template>

<script setup>
import WeatherNav from './components/WeatherNav.vue'
import HeroSection from './components/HeroSection.vue'
import WeatherDisplay from './components/WeatherDisplay.vue'
import ForecastSection from './components/ForecastSection.vue'
import ProfessionalCollections from './components/ProfessionalCollections.vue'
import WeatherDataInfo from './components/WeatherDataInfo.vue'
import WeatherAssistant from './components/WeatherAssistant.vue'
import TeamSection from './components/TeamSection.vue'
import placeholder400 from '/placeholder.svg?height=400&width=1920'
</script>
