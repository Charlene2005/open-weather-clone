<template>
  <div class="bg-gradient-to-br from-orange-500 to-orange-600 py-16 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">
          Use our <span class="underline">Professional collections</span> to get extended weather data for any coordinates on the globe
        </h2>
        <p class="text-orange-100 text-lg max-w-3xl mx-auto">
          For professionals and specialists with middle and large sized projects, we recommend our Professional collections. 
          They include either an extended data set, or various tools for receiving and displaying data and more.
        </p>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-5 gap-8 mb-12">
        <div class="text-center">
          <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
          </div>
          <h4 class="text-white font-semibold mb-1">current weather</h4>
          <p class="text-orange-100 text-sm">(current)</p>
        </div>

        <div class="text-center">
          <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
          <h4 class="text-white font-semibold mb-1">hourly forecast</h4>
          <p class="text-orange-100 text-sm">(4 days)</p>
        </div>

        <div class="text-center">
          <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
          </div>
          <h4 class="text-white font-semibold mb-1">daily forecast</h4>
          <p class="text-orange-100 text-sm">(16 days)</p>
        </div>

        <div class="text-center">
          <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z" />
            </svg>
          </div>
          <h4 class="text-white font-semibold mb-1">climatic forecast</h4>
          <p class="text-orange-100 text-sm">(30 days)</p>
        </div>

        <div class="text-center">
          <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-10 h-10 text-gray-700" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
            </svg>
          </div>
          <h4 class="text-white font-semibold mb-1">historical weather</h4>
          <p class="text-orange-100 text-sm">(40+ years back)</p>
        </div>
      </div>

      <div class="text-center">
        <p class="text-white mb-4">
          <span class="font-semibold">Called by:</span> geographic coordinates, zip/post code, city name, city ID, 
          number of cities (only in current weather and forecast APIs)
        </p>
        <button class="px-8 py-3 bg-white text-orange-500 rounded-lg font-semibold hover:bg-orange-50 transition shadow-lg">
          Learn more
        </button>
      </div>
    </div>
  </div>
</template>
