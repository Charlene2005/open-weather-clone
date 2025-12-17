<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="grid lg:grid-cols-2 gap-8">
      <div class="bg-white rounded-xl shadow-lg p-6">
        <h3 class="text-xl font-bold text-gray-800 mb-6">Hourly forecast</h3>
        <div class="relative h-48 mb-4">
          <svg class="w-full h-full" viewBox="0 0 600 200">
            <polyline
              points="50,100 100,95 150,90 200,85 250,80 300,85 350,95 400,110 450,120 550,130"
              fill="none"
              stroke="#E87448"
              stroke-width="2"
              class="drop-shadow-md"
            />
            <text x="50" y="90" class="text-xs fill-gray-600">12°</text>
            <text x="200" y="75" class="text-xs fill-gray-600">10°</text>
            <text x="400" y="100" class="text-xs fill-gray-600">8°</text>
          </svg>
        </div>
        <div class="flex justify-between text-xs text-gray-500 border-t pt-4">
          <span>10am</span>
          <span>11am</span>
          <span>12pm</span>
          <span>1pm</span>
          <span>2pm</span>
          <span>3pm</span>
          <span>4pm</span>
          <span>5pm</span>
          <span>6pm</span>
        </div>
        <div class="flex justify-between text-xs text-gray-500 mt-2">
          <span>overcast</span>
          <span>overcast</span>
          <span>overcast</span>
          <span>overcast</span>
          <span>overcast</span>
        </div>
      </div>

      <div class="bg-white rounded-xl shadow-lg p-6">
        <h3 class="text-xl font-bold text-gray-800 mb-6">8-day forecast</h3>
        <div class="space-y-3">
          <div 
            v-for="day in forecast" 
            :key="day.date"
            class="flex items-center justify-between py-3 border-b border-gray-100 last:border-0"
          >
            <div class="flex items-center gap-3 flex-1">
              <component :is="day.icon" class="w-5 h-5 text-gray-600" />
              <span class="text-sm font-medium text-gray-700 w-32">{{ day.date }}</span>
            </div>
            <div class="flex items-center gap-3">
              <span class="text-sm font-bold text-gray-800">{{ day.temp }}</span>
              <span class="text-xs text-gray-500 w-24">{{ day.condition }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { h } from 'vue'

const CloudIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', fill: 'none', viewBox: '0 0 24 24', stroke: 'currentColor' }, [
  h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z' })
])

const CloudRainIcon = () => h('svg', { xmlns: 'http://www.w3.org/2000/svg', fill: 'none', viewBox: '0 0 24 24', stroke: 'currentColor' }, [
  h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z' }),
  h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M7 19v2m5-2v2m5-2v2' })
])

const forecast = [
  { date: 'Mon, Dec 15', temp: '11° / 10°C', condition: 'overcast clouds', icon: CloudIcon },
  { date: 'Tue, Dec 16', temp: '11° / 7°C', condition: 'light rain', icon: CloudRainIcon },
  { date: 'Wed, Dec 17', temp: '8° / 5°C', condition: 'broken clouds', icon: CloudIcon },
  { date: 'Thu, Dec 18', temp: '12° / 8°C', condition: 'light rain', icon: CloudRainIcon },
  { date: 'Fri, Dec 19', temp: '10° / 6°C', condition: 'light rain', icon: CloudRainIcon },
  { date: 'Sat, Dec 20', temp: '8° / 4°C', condition: 'overcast clouds', icon: CloudIcon },
  { date: 'Sun, Dec 21', temp: '8° / 6°C', condition: 'overcast clouds', icon: CloudIcon },
]
</script>
