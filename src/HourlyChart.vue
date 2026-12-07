
<script setup>
import { computed } from 'vue'
import { Bar } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  BarController,
  LineElement,
  LineController,
  PointElement,
  Title,
  Tooltip,
  Legend
} from 'chart.js'

ChartJS.register(
  CategoryScale,
  LinearScale,
  BarElement,
  BarController,
  LineElement,
  LineController,
  PointElement,
  Title,
  Tooltip,
  Legend
)

const props = defineProps({
  hourlyData: {
    type: Array,
    required: true
  }
})

const chartData = computed(() => ({
  labels: props.hourlyData.map(hour => {
    return hour.time.split(' ')[1]
  }),
  datasets: [
    {
      type: 'line',
      label: 'Temperature (°F)',
      data: props.hourlyData.map(hour => hour.temp_f),
      borderColor: '#28658c',
      backgroundColor: '#28658c',
      yAxisID: 'temperature',
      tension: 0.3
    },
    {
      type: 'bar',
      label: 'Rainfall (in)',
      data: props.hourlyData.map(hour => hour.precip_in),
      backgroundColor: '#9ac9e2',
      yAxisID: 'rainfall'
    }
  ]
}))

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  interaction: {
    mode: 'index',
    intersect: false
  },
  plugins: {
    legend: {
      position: 'bottom'
    },
    tooltip: {
      enabled: true
    }
  },
  scales: {
    temperature: {
      type: 'linear',
      position: 'left',
      title: {
        display: true,
        text: 'Temperature (°F)'
      }
    },
    rainfall: {
      type: 'linear',
      position: 'right',
      beginAtZero: true,
      title: {
        display: true,
        text: 'Rainfall (in)'
      },
      grid: {
        drawOnChartArea: false
      }
    }
  }
}
</script>

<template>
  <div class="hourly-chart">
    <h3>Hourly Forecast</h3>
    <p>Temperature and rainfall throughout the day</p>

    <div class="chart-container" role="img"
      aria-label="Hourly temperature and rainfall chart">
      <Bar :data="chartData" :options="chartOptions" />
    </div>
  </div>
</template>

<style scoped>
.hourly-chart {
  width: 100%;
  text-align: center;
}

.hourly-chart h3 {
  color: #24577a;
  margin-bottom: 8px;
}

.hourly-chart p {
  color: #688397;
  margin-bottom: 25px;
}

.chart-container {
  position: relative;
  width: 100%;
  height: 350px;
}

@media (max-width: 600px) {
  .chart-container {
    height: 300px;
  }
}
</style>
