
<script setup>
import { ref, onMounted, computed } from 'vue'
import HourlyChart from './HourlyChart.vue'

const city = ref('Raleigh')
const searchCity = ref('')
const currentView = ref('Current Weather')
const weather = ref(null)
const loading = ref(false)
const error = ref('')

const savedLocations = ref(
  JSON.parse(localStorage.getItem('skyside-locations') || '[]')
)


const apiKey = import.meta.env.VITE_WEATHER_API_KEY

const weatherBackground = computed(() => {
  const condition = weather.value?.current?.condition?.text || ''

  const isRainy = /rain|drizzle|shower|thunder|snow|sleet/i.test(condition)

  const imageName = isRainy ? 'rainy.jpg' : 'sunny.jpg'

  return `${import.meta.env.BASE_URL}images/${imageName}`
})

async function getWeather(location) {
  if (!location.trim()) {
    error.value = 'Please enter a city name.'
    return
  }

  loading.value = true
  error.value = ''

  try {
    if (!apiKey) {
      throw new Error('Weather API key is missing.')
    }

    const url = `https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=${encodeURIComponent(location)}&days=3&aqi=no&alerts=no`

    const response = await fetch(url)
    const data = await response.json()

    if (!response.ok) {
      throw new Error(data.error?.message || 'Unable to load weather.')
    }

    weather.value = data
    city.value = data.location.name
  } catch (err) {
    error.value = err.message || 'Something went wrong.'
  } finally {
    loading.value = false
  }
}

function searchWeather() {
  getWeather(searchCity.value)
  searchCity.value = ''
}


function saveLocation() {
  if (!weather.value) return

  const location = weather.value.location

  const newLocation = {
    id: `${location.lat},${location.lon}`,
    name: location.name,
    region: location.region,
    country: location.country
  }

  const alreadySaved = savedLocations.value.some(
    item => item.id === newLocation.id
  )

  if (!alreadySaved) {
    savedLocations.value.push(newLocation)
    updateSavedLocations()
  }
}

function selectLocation(location) {
  getWeather(location.name)
}

function removeLocation(id) {
  savedLocations.value = savedLocations.value.filter(
    location => location.id !== id
  )

  updateSavedLocations()
}

function updateSavedLocations() {
  localStorage.setItem(
    'skyside-locations',
    JSON.stringify(savedLocations.value)
  )
}

onMounted(() => {
  getWeather(city.value)
})
</script>

<template>
  
<div
  class="app"
  :style="{
    backgroundImage: `linear-gradient(rgba(237, 244, 248, 0.78), rgba(237, 244, 248, 0.88)), url('${weatherBackground}')`
  }"
>

    <header>
      <h1>SkySide</h1>
      <p>A little look at the sky.</p>
    </header>

    <main class="container">
      <form class="search-box" @submit.prevent="searchWeather">
        <input
          v-model="searchCity"
          type="text"
          placeholder="Search for a city..."
          aria-label="City name"
        />
        <button type="submit" :disabled="loading">
          Search
        </button>
      </form>

      <nav aria-label="Weather views">
        <button
          v-for="view in ['Current Weather', 'Hourly', '3-Day Forecast']"
          :key="view"
          type="button"
          :class="{ active: currentView === view }"
          @click="currentView = view"
        >
          {{ view }}
        </button>
      </nav>

      <p v-if="loading" class="message" role="status">
        Loading weather...
      </p>

      <p v-if="error" class="error" role="alert">
        {{ error }}
      </p>

      <section v-if="weather" class="weather-card">
        <h2>{{ weather.location.name }}</h2>

        <p class="location">
          {{ [weather.location.region, weather.location.country]
            .filter(Boolean).join(', ') }}
        </p>

        <div v-if="currentView === 'Current Weather'">
          <img
            class="weather-icon"
            :src="'https:' + weather.current.condition.icon"
            :alt="weather.current.condition.text"
          />

          <h3 class="temperature">
            {{ Math.round(weather.current.temp_f) }}°F
          </h3>

          <p class="condition">
            {{ weather.current.condition.text }}
          </p>

          <div class="temperature-range">
            <span>
              High:
              {{ Math.round(weather.forecast.forecastday[0].day.maxtemp_f) }}°F
            </span>
            <span>
              Low:
              {{ Math.round(weather.forecast.forecastday[0].day.mintemp_f) }}°F
            </span>
          </div>
           <button
      type="button"
      class="save-button"
      @click="saveLocation"
    >
      ☆ Save Location
    </button>

  </div>

  

        
<div v-else-if="currentView === 'Hourly'">
  <HourlyChart
    :hourlyData="weather.forecast.forecastday[0].hour"
  />
</div>
        
<div v-else>
  <h3>3-Day Forecast</h3>

  <div class="forecast-table-wrapper">
    <table class="forecast-table">
      <thead>
        <tr>
          <th>Day</th>
          <th>Conditions</th>
          <th>High</th>
          <th>Low</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="day in weather.forecast.forecastday"
          :key="day.date"
        >
          <td>
            {{ new Date(day.date + 'T12:00:00')
              .toLocaleDateString('en-US', {
                weekday: 'short',
                month: 'short',
                day: 'numeric'
              }) }}
          </td>

          <td>
            <div class="forecast-condition">
              <img
                :src="'https:' + day.day.condition.icon"
                :alt="day.day.condition.text"
              />
              <span>{{ day.day.condition.text }}</span>
            </div>
          </td>

          <td>{{ Math.round(day.day.maxtemp_f) }}°F</td>
          <td>{{ Math.round(day.day.mintemp_f) }}°F</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
</section>

      <p v-else-if="!loading && !error" class="message">
        Search for a city to view the weather.
      </p>


<section class="saved-locations">
  <h3>Saved Locations</h3>

  <p v-if="savedLocations.length === 0">
    No saved locations yet.
  </p>

  <ul v-else class="saved-list">
    <li
      v-for="location in savedLocations"
      :key="location.id"
      class="saved-item"
    >
      <button
        type="button"
        class="location-button"
        @click="selectLocation(location)"
      >
        <span class="saved-city">
          {{ location.name }}
        </span>
        <span class="saved-region">
          {{ [location.region, location.country]
            .filter(Boolean).join(', ') }}
        </span>
      </button>

      <button
        type="button"
        class="remove-button"
        :aria-label="'Remove ' + location.name"
        @click="removeLocation(location.id)"
      >
        Remove
      </button>
    </li>
  </ul>
</section>

      <footer>
        Weather data provided by
        <a href="https://www.weatherapi.com/" target="_blank" rel="noopener noreferrer">
          WeatherAPI.com
        </a>
      </footer>
    </main>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #edf4f8;
  color: #243b53;
}

.app {
  min-height: 100vh;
  padding: 30px 20px;
}

header {
  text-align: center;
  margin-bottom: 35px;
}

header h1 {
  font-size: 44px;
  color: #28658c;
  margin-bottom: 5px;
}

header p {
  color: #688397;
}

.container {
  max-width: 850px;
  margin: auto;
}

.search-box {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

.search-box input {
  flex: 1;
  min-width: 0;
  padding: 14px;
  border: 1px solid #b7cfdd;
  border-radius: 10px;
  font-size: 16px;
}

button {
  padding: 12px 18px;
  border: none;
  border-radius: 10px;
  background: #dceaf3;
  color: #24577a;
  cursor: pointer;
}

button:hover {
  background: #c7e0ef;
}

button:focus-visible,
input:focus-visible {
  outline: 3px solid #24577a;
  outline-offset: 2px;
}

.search-box button,
button.active {
  background: #28658c;
  color: white;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 25px;
}

.weather-card {
  background: white;
  padding: 35px;
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(25, 65, 95, 0.08);
}

.weather-card h2 {
  margin-bottom: 5px;
}

.location {
  color: #688397;
  margin-top: 0;
}

.weather-icon {
  width: 90px;
  height: 90px;
  margin-top: 15px;
}

.temperature {
  font-size: 60px;
  margin: 5px 0;
  color: #24577a;
}

.condition {
  font-size: 20px;
  margin-bottom: 22px;
}

.temperature-range {
  display: flex;
  justify-content: center;
  gap: 30px;
  font-weight: bold;
}

.message {
  text-align: center;
  color: #688397;
}

.error {
  text-align: center;
  color: #b42318;
  background: #fff1f0;
  padding: 12px;
  border-radius: 10px;
}

footer {
  text-align: center;
  margin-top: 30px;
  color: #688397;
  font-size: 13px;
}

footer a {
  color: #24577a;
}

@media (max-width: 600px) {
  .search-box {
    flex-direction: column;
  }

  nav button {
    flex: 1;
  }

  .weather-card {
    padding: 25px 15px;
  }

  .temperature {
    font-size: 48px;
  }
}

.forecast-table-wrapper {
  width: 100%;
  overflow-x: auto;
  margin-top: 25px;
}

.forecast-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

.forecast-table th,
.forecast-table td {
  padding: 15px 12px;
  border-bottom: 1px solid #e0eaf0;
}

.forecast-table th {
  background: #edf4f8;
  color: #24577a;
  font-weight: 600;
}

.forecast-table tr:hover {
  background: #f5f9fc;
}

.forecast-condition {
  display: flex;
  align-items: center;
  gap: 8px;
}

.forecast-condition img {
  width: 40px;
  height: 40px;
}

@media (max-width: 600px) {
  .forecast-table th,
  .forecast-table td {
    padding: 10px 6px;
    font-size: 13px;
  }

  .forecast-condition {
    flex-direction: column;
    align-items: flex-start;
    gap: 2px;
  }
}

.save-button {
  margin-top: 25px;
  background: #dceaf3;
  color: #24577a;
  font-weight: 600;
}

.saved-locations {
  background: white;
  margin-top: 25px;
  padding: 25px;
  border-radius: 18px;
  box-shadow: 0 8px 25px rgba(25, 65, 95, 0.08);
}

.saved-locations h3 {
  color: #24577a;
  margin-top: 0;
}

.saved-locations p {
  color: #688397;
}

.saved-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.saved-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 15px;
  padding: 12px 0;
  border-bottom: 1px solid #e0eaf0;
}

.location-button {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  background: transparent;
  text-align: left;
}

.saved-city {
  font-weight: bold;
}

.saved-region {
  font-size: 13px;
  color: #688397;
}

.remove-button {
  color: #a43b3b;
  background: #fff1f0;
}

@media (max-width: 600px) {
  .saved-locations {
    padding: 18px;
  }

  .saved-item {
    gap: 8px;
  }
}

.app {
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

</style>
