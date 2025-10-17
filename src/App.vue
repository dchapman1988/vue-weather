<!-- src/App.vue -->
<!-- This is your existing code, just reorganized into Vue single-file component format -->
<template>
  <div id="app">
    <h1>🌤️ Weather Dashboard</h1>
    
    <div class="add-city">
      <form @submit.prevent="addCity">
        <input 
          v-model="newCity" 
          placeholder="Enter city name..."
          required
        >
        <button type="submit">Add City</button>
      </form>
      <div v-if="error" class="error">{{ error }}</div>
    </div>
    
    <div class="cities-grid">
      <div v-for="city in cities" :key="city.id" class="weather-card">
        <button @click="removeCity(city.id)" class="remove">×</button>
        
        <div v-if="city.loading" class="loading">
          Loading weather data...
        </div>
        
        <div v-else-if="city.weather">
          <h2>{{ city.name }}</h2>
          <div class="temp">{{ Math.round(city.weather.temp) }}°</div>
          <div class="description">{{ city.weather.description }}</div>
          <div class="details">
            <div class="detail">Feels like: <span>{{ Math.round(city.weather.feels_like) }}°</span></div>
            <div class="detail">Humidity: <span>{{ city.weather.humidity }}%</span></div>
            <div class="detail">Wind: <span>{{ city.weather.wind_speed }} m/s</span></div>
            <div class="detail">Pressure: <span>{{ city.weather.pressure }} hPa</span></div>
          </div>
        </div>
        
        <div v-else class="error">
          Failed to load weather data
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive, onMounted } from 'vue'

// Move to .env.local: VITE_API_KEY=your_key_here
const API_KEY = import.meta.env.VITE_OPENWEATHER_API_KEY || 'YOUR_API_KEY_HERE'
const API_URL = 'https://api.openweathermap.org/data/2.5/weather'

export default {
  name: 'App',
  
  setup() {
    const newCity = ref('')
    const cities = ref([])
    const error = ref('')
    
    const addCity = async () => {
      const cityName = newCity.value.trim()
      
      if (cities.value.some(c => c.name.toLowerCase() === cityName.toLowerCase())) {
        error.value = 'City already added!'
        setTimeout(() => error.value = '', 3000)
        return
      }
      
      const city = reactive({
        id: Date.now(),
        name: cityName,
        loading: true,
        weather: null
      })
      
      cities.value.push(city)
      newCity.value = ''
      error.value = ''
      
      await fetchWeather(city)
      saveCities()
    }
    
    const fetchWeather = async (city) => {
      try {
        const response = await fetch(
          `${API_URL}?q=${city.name}&appid=${API_KEY}&units=imperial`
        )
        
        if (!response.ok) throw new Error('City not found')
        
        const data = await response.json()
        
        city.weather = {
          temp: data.main.temp,
          feels_like: data.main.feels_like,
          description: data.weather[0].description,
          humidity: data.main.humidity,
          pressure: data.main.pressure,
          wind_speed: data.wind.speed
        }
      } catch (err) {
        console.error('Weather fetch failed:', err)
        city.weather = null
      } finally {
        city.loading = false
      }
    }
    
    const removeCity = (id) => {
      cities.value = cities.value.filter(city => city.id !== id)
      saveCities()
    }
    
    const saveCities = () => {
      const cityNames = cities.value.map(c => c.name)
      localStorage.setItem('weatherCities', JSON.stringify(cityNames))
    }
    
    const loadCities = () => {
      const saved = localStorage.getItem('weatherCities')
      if (saved) {
        const cityNames = JSON.parse(saved)
        cityNames.forEach(name => {
          const city = reactive({
            id: Date.now() + Math.random(),
            name: name,
            loading: true,
            weather: null
          })
          cities.value.push(city)
          fetchWeather(city)
        })
      }
    }
    
    onMounted(() => {
      loadCities()
      
      setInterval(() => {
        cities.value.forEach(city => {
          fetchWeather(city)
        })
      }, 10 * 60 * 1000)
    })
    
    return {
      newCity,
      cities,
      error,
      addCity,
      removeCity
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  color: white;
  text-align: center;
  margin-bottom: 30px;
  font-size: 2.5rem;
}

.add-city {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  margin-bottom: 30px;
}

.add-city form {
  display: flex;
  gap: 10px;
}

.add-city input {
  flex: 1;
  padding: 12px 20px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.add-city input:focus {
  outline: none;
  border-color: #667eea;
}

.add-city button {
  padding: 12px 30px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.add-city button:hover {
  background: #5a67d8;
}

.cities-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.weather-card {
  background: white;
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  position: relative;
  animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.weather-card .remove {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #ef4444;
  color: white;
  border: none;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  cursor: pointer;
  font-size: 18px;
  transition: background 0.3s;
}

.weather-card .remove:hover {
  background: #dc2626;
}

.weather-card h2 {
  color: #333;
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.weather-card .temp {
  font-size: 3rem;
  font-weight: bold;
  color: #667eea;
  margin-bottom: 10px;
}

.weather-card .description {
  color: #666;
  font-size: 1.1rem;
  text-transform: capitalize;
  margin-bottom: 15px;
}

.weather-card .details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  padding-top: 15px;
  border-top: 1px solid #e0e0e0;
}

.weather-card .detail {
  color: #666;
}

.weather-card .detail span {
  font-weight: bold;
  color: #333;
}

.loading {
  text-align: center;
  color: #999;
  padding: 20px;
}

.error {
  background: #fee;
  color: #c33;
  padding: 10px;
  border-radius: 5px;
  margin-top: 10px;
}
</style>
