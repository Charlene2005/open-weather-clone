<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 -mt-20 relative z-10">
    <div class="bg-white rounded-xl shadow-lg p-6 mb-8">
      <div class="flex gap-4">
        <input
          v-model="searchCity"
          type="text"
          placeholder="Search city"
          class="flex-1 px-4 py-3 border-2 border-gray-300 rounded-lg focus:outline-none focus:border-orange-500 transition"
        />
        <button
          class="px-8 py-3 bg-gray-700 text-white rounded-lg hover:bg-gray-800 transition font-medium"
        >
          Search
        </button>
      </div>
      <div
        class="flex items-center justify-center gap-6 mt-4 text-sm text-gray-600"
      >
        <label class="flex items-center gap-2 cursor-pointer">
          <input
            type="radio"
            name="weather"
            value="different"
            class="text-orange-500"
          />
          <span>Different Weather?</span>
        </label>
        <span>Metric: °C, m/s</span>
        <span>Imperial: °F, mph</span>
      </div>
    </div>

    <div class="bg-white rounded-xl shadow-lg overflow-hidden">
      <div class="grid lg:grid-cols-2 gap-6 p-6">
        <div>
          <div
            class="bg-teal-100 text-teal-800 px-4 py-2 rounded-lg inline-flex items-center gap-2 mb-4"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="w-4 h-4"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
              />
            </svg>
            <span class="text-sm"
              >Location unavailable. Displaying default location: London</span
            >
          </div>

          <div class="mb-4">
            <p class="text-orange-500 text-sm mb-1">Dec 15, 10:30am</p>
            <h2 class="text-3xl font-bold text-gray-800">London, GB</h2>
          </div>

          <div class="flex items-center gap-4 mb-6">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="w-16 h-16 text-gray-600"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"
              />
            </svg>
            <div>
              <p class="text-5xl font-bold text-gray-800">11°C</p>
              <p class="text-gray-600">
                Feels like 10°C. Overcast clouds. Gentle Breeze
              </p>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-4 text-sm">
            <div class="flex items-center gap-2">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-4 h-4 text-gray-600"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M14 5l7 7m0 0l-7 7m7-7H3"
                />
              </svg>
              <span>3.6m/s</span>
            </div>
            <div class="flex items-center gap-2">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-4 h-4 text-gray-600"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"
                />
              </svg>
              <span>1007hPa</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="font-medium">Humidity: 84%</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="font-medium">UV: 0</span>
            </div>
            <div class="flex items-center gap-2">
              <span>Dew point: 8°C</span>
            </div>
            <div class="flex items-center gap-2">
              <span>Visibility: 10.0km</span>
            </div>
          </div>
        </div>

        <div class="relative bg-gray-100 rounded-xl overflow-hidden h-80">
          <img
            src="https://images.pexels.com/photos/1118873/pexels-photo-1118873.jpeg?auto=compress&cs=tinysrgb&h=320&w=500"
            alt="Weather map"
            class="w-full h-full object-cover"
          />

          <div class="absolute top-4 right-4 bg-white rounded-lg shadow-lg p-3">
            <p class="text-sm font-medium mb-2">
              No precipitation within an hour
            </p>
            <div class="flex items-center gap-2 text-xs text-gray-600">
              <span>Now</span>
              <div class="flex-1 h-1 bg-gray-300 rounded"></div>
              <span>1 hour</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const searchCity = ref("");
</script>
