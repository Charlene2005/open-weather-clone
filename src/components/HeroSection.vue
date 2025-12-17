<template>
  <div class="relative h-96 bg-gradient-to-br from-blue-100 via-blue-50 to-white overflow-hidden">
    <div class="absolute inset-0">
      <!-- <img 
        src="/placeholder.svg?height=400&width=1920" 
        alt="Winter background"
        class="w-full h-full object-cover opacity-40"
      /> -->
      <!-- <div class="absolute inset-0 bg-gradient-to-b from-transparent to-white"></div> -->
    </div>

    <!-- <div class="absolute top-0 right-0 w-64 h-64 opacity-30">
      <img 
        src="/placeholder.svg?height=256&width=256" 
        alt="Pine branch"
        class="w-full h-full object-contain"
      />
    </div> -->
    <div class="absolute top-0 left-0 w-48 h-48 opacity-30">
      <img 
        src="/placeholder.svg?height=192&width=192" 
        alt="Pine branch"
        class="w-full h-full object-contain transform scale-x-[-1]"
      />
    </div>

    <div class="relative max-w-full mx-auto px-4 sm:px-6 lg:px-8 h-full flex flex-col justify-center items-center text-center">
      <h1 class="text-5xl md:text-6xl font-bold mb-4">
        <span class="text-orange-500">WeatherHUB</span>
      </h1>
      <p class="text-x md:text-2xl text-gray-700 max-w-2xl mb-8">
        Weather forecasts, nowcasts and history in a fast and elegant way
      </p>
    </div>
  </div>
</template>
