<template>
  <nav class="bg-gray-800 border-b border-gray-700">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        
        <!-- Logo -->
        <div class="flex items-center">
          <div class="w-8 h-8 bg-orange-500 rounded-full flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z" />
            </svg>
          </div>
          <span class="text-white font-semibold text-xl">WeatherHUB</span>
        </div>

        <!-- Search bar (desktop) -->
        <div class="flex-1 mx-4 md:mx-8">
  <div class="relative w-full">
    <input
      type="text"
      placeholder="Weather in your city"
      class="w-full pr-10 px-4 py-3 bg-gray-700 text-white rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-500 sm:text-sm"
    />
    <svg xmlns="http://www.w3.org/2000/svg"
      class="absolute right-3 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400"
      fill="none"
      viewBox="0 0 24 24"
      stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
        d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
    </svg>
  </div>
</div>

        <!-- Desktop menu -->
        <div class="hidden lg:flex items-center gap-x-6">
          <a href="#" class="text-gray-300 hover:text-white transition">Guide</a>
          <a href="#" class="text-gray-300 hover:text-white transition">API</a>
          <a href="#" class="text-gray-300 hover:text-white transition">Dashboards</a>
          <a href="#" class="text-gray-300 hover:text-white transition">Marketplace</a>
          <a href="#team" class="text-gray-300 hover:text-white transition font-medium">Our Team</a>
          <button class="px-5 py-6 bg-orange-500 text-white rounded-lg hover:bg-orange-600 transition">
            Sign in
          </button>
        </div>

        <!-- Mobile menu button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="lg:hidden p-2 text-gray-300 hover:text-white"
        >
          <svg v-if="!mobileMenuOpen" xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile menu -->
    <transition name="slide-fade">
      <div v-show="mobileMenuOpen" class="lg:hidden bg-gray-800">
        <div class="px-4 pt-4 pb-6 space-x-5 flex flex-col">
          <a href="#" class="block text-gray-300 hover:text-white transition">Guide</a>
          <a href="#" class="block text-gray-300 hover:text-white transition">API</a>
          <a href="#" class="block text-gray-300 hover:text-white transition">Dashboards</a>
          <a href="#" class="block text-gray-300 hover:text-white transition">Marketplace</a>
          <a href="#team" class="block text-gray-300 hover:text-white transition">Our Team</a>
          <button class="w-full px-4 py-2 bg-orange-500 text-white rounded-lg hover:bg-orange-600 transition">
            Sign in
          </button>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const mobileMenuOpen = ref(false)
</script>

<style>
/* Simple slide-down transition for mobile menu */
.slide-fade-enter-active, .slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from, .slide-fade-leave-to {
  transform: translateY(-10px);
  opacity: 0;
}
</style>
