<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
    <div class="grid lg:grid-cols-2 gap-12 items-center">
      <div>
        <p class="text-orange-500 font-semibold mb-2">Weather data</p>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-6">
          Weather for <span class="text-orange-500">any</span> geographic coordinates on the globe
        </h2>
        <p class="text-gray-600 mb-8 leading-relaxed">
          For each point on the globe, we provide historical, current and forecasted weather data via light-speed APIs.
        </p>

        <div class="space-y-6">
          <div>
            <h4 class="font-bold text-gray-800 mb-2">Minute-by-minute forecast</h4>
          </div>
          
          <div>
            <h4 class="font-bold text-gray-800 mb-2">Other forecasts:</h4>
            <p class="text-gray-600">hourly (4-day), daily (16-day), 30-day climatic forecast</p>
          </div>

          <div>
            <h4 class="font-bold text-gray-800 mb-2">Historical data</h4>
            <p class="text-gray-600">with 46+ years archive for any coordinates</p>
          </div>
        </div>
      </div>

      <div class="flex justify-center">
        <div class="relative w-80 h-80">
          <svg class="w-full h-full" viewBox="0 0 200 200">
            <path
              d="M 100 30 A 70 70 0 0 1 165 75"
              fill="none"
              stroke="#10B981"
              stroke-width="25"
            />
            <path
              d="M 165 75 A 70 70 0 0 1 165 125"
              fill="none"
              stroke="#F97316"
              stroke-width="25"
            />
            <path
              d="M 165 125 A 70 70 0 0 1 100 170"
              fill="none"
              stroke="#3B82F6"
              stroke-width="25"
            />
            <path
              d="M 100 170 A 70 70 0 0 1 35 125"
              fill="none"
              stroke="#3B82F6"
              stroke-width="25"
            />
            <path
              d="M 35 125 A 70 70 0 0 1 35 75"
              fill="none"
              stroke="#3B82F6"
              stroke-width="25"
            />
            <path
              d="M 35 75 A 70 70 0 0 1 100 30"
              fill="none"
              stroke="#3B82F6"
              stroke-width="25"
            />
          </svg>

          <div class="absolute top-8 left-1/2 -translate-x-1/2 text-center">
            <p class="text-sm font-semibold text-green-600">historical</p>
            <p class="text-xs text-gray-600">weather data</p>
          </div>
          
          <div class="absolute top-1/2 right-0 -translate-y-1/2 text-center">
            <p class="text-sm font-semibold text-orange-600">current</p>
            <p class="text-xs text-gray-600">weather data</p>
          </div>
          
          <div class="absolute bottom-8 left-1/2 -translate-x-1/2 text-center">
            <p class="text-sm font-semibold text-blue-600">forecasted</p>
            <p class="text-xs text-gray-600">weather data</p>
          </div>
        </div>
      </div>
    </div>

    <div class="mt-12 bg-gray-800 rounded-xl p-6">
      <div class="flex items-center justify-between text-white">
        <span class="text-sm">45+ years</span>
        <div class="flex-1 h-2 bg-gray-700 rounded-full mx-4">
          <div class="h-full w-2/3 bg-orange-500 rounded-full"></div>
        </div>
        <span class="text-sm">Up to 30 days</span>
      </div>
    </div>
  </div>
</template>
