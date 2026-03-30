<script setup lang="ts">
import { computed, inject, type Ref } from 'vue'
import { Bar, Line } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  PointElement,
  LineElement,
  Filler,
  Title,
  Tooltip,
  Legend,
} from 'chart.js'
import metrics from '@/data/metrics.json'

ChartJS.register(CategoryScale, LinearScale, BarElement, PointElement, LineElement, Filler, Title, Tooltip, Legend)

const selectedMonth = inject<Ref<string>>('selectedMonth')!

interface MonthData {
  month: string
  year: number
  revenue: number
  visitors: number
  conversions: number
  orders: number
}

const data = metrics as MonthData[]

const selectedIndex = computed(() => {
  if (selectedMonth.value === 'All') return -1
  return data.findIndex((d) => d.month === selectedMonth.value)
})

const filteredData = computed(() => {
  if (selectedIndex.value === -1) return data
  return [data[selectedIndex.value]!]
})

const totalRevenue = computed(() => filteredData.value.reduce((sum, d) => sum + d.revenue, 0))
const totalVisitors = computed(() => filteredData.value.reduce((sum, d) => sum + d.visitors, 0))
const avgConversions = computed(() => {
  const avg = filteredData.value.reduce((sum, d) => sum + d.conversions, 0) / filteredData.value.length
  return Math.round(avg * 10) / 10
})
const totalOrders = computed(() => filteredData.value.reduce((sum, d) => sum + d.orders, 0))

function getChange(key: keyof MonthData): number | null {
  const idx = selectedIndex.value
  if (idx <= 0) return null
  const current = data[idx]![key] as number
  const previous = data[idx - 1]![key] as number
  if (previous === 0) return null
  return Math.round(((current - previous) / previous) * 1000) / 10
}

const revenueChange = computed(() => getChange('revenue'))
const visitorsChange = computed(() => getChange('visitors'))
const conversionsChange = computed(() => getChange('conversions'))
const ordersChange = computed(() => getChange('orders'))

const palette = {
  primary: '#5C6BC0',
  secondary: '#26A69A',
  accent: '#7E57C2',
  primaryAlpha: 'rgba(92, 107, 192, 0.15)',
  secondaryAlpha: 'rgba(38, 166, 154, 0.15)',
  accentAlpha: 'rgba(126, 87, 194, 0.25)',
  grid: 'rgba(255, 255, 255, 0.06)',
  text: 'rgba(255, 255, 255, 0.7)',
}

const chartLabels = computed(() => data.map((d) => d.month))

const revenueChartData = computed(() => ({
  labels: chartLabels.value,
  datasets: [
    {
      label: 'Revenue ($)',
      data: data.map((d) => d.revenue),
      backgroundColor: data.map((_, i) =>
        selectedIndex.value === -1 || selectedIndex.value === i
          ? palette.primary
          : 'rgba(92, 107, 192, 0.2)'
      ),
      borderRadius: 4,
    },
  ],
}))

const visitorsChartData = computed(() => ({
  labels: chartLabels.value,
  datasets: [
    {
      label: 'Visitors',
      data: data.map((d) => d.visitors),
      borderColor: palette.secondary,
      backgroundColor: palette.secondaryAlpha,
      pointBackgroundColor: data.map((_, i) =>
        selectedIndex.value === -1 || selectedIndex.value === i
          ? palette.secondary
          : 'transparent'
      ),
      pointRadius: data.map((_, i) =>
        selectedIndex.value === -1 ? 4 : selectedIndex.value === i ? 6 : 2
      ),
      tension: 0.3,
      fill: false,
    },
  ],
}))

const conversionsChartData = computed(() => ({
  labels: chartLabels.value,
  datasets: [
    {
      label: 'Conversion Rate (%)',
      data: data.map((d) => d.conversions),
      borderColor: palette.accent,
      backgroundColor: palette.accentAlpha,
      pointBackgroundColor: data.map((_, i) =>
        selectedIndex.value === -1 || selectedIndex.value === i
          ? palette.accent
          : 'transparent'
      ),
      pointRadius: data.map((_, i) =>
        selectedIndex.value === -1 ? 4 : selectedIndex.value === i ? 6 : 2
      ),
      tension: 0.3,
      fill: true,
    },
  ],
}))

const sharedScaleOptions = {
  x: {
    grid: { color: palette.grid },
    ticks: { color: palette.text },
  },
  y: {
    grid: { color: palette.grid },
    ticks: { color: palette.text },
  },
}

const barOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    title: { display: true, text: 'Monthly Revenue', color: palette.text, font: { size: 14 } },
  },
  scales: sharedScaleOptions,
}

const lineOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    title: { display: true, text: 'Visitors Over Time', color: palette.text, font: { size: 14 } },
  },
  scales: sharedScaleOptions,
}

const areaOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    title: { display: true, text: 'Conversion Rate Trend', color: palette.text, font: { size: 14 } },
  },
  scales: {
    x: { grid: { color: palette.grid }, ticks: { color: palette.text } },
    y: {
      grid: { color: palette.grid },
      ticks: { color: palette.text, callback: (v: string | number) => v + '%' },
      min: 0,
      max: 6,
    },
  },
}

function formatCurrency(n: number): string {
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 }).format(n)
}

function formatNumber(n: number): string {
  return new Intl.NumberFormat('en-US').format(n)
}

interface SummaryCard {
  title: string
  value: string
  icon: string
  change: number | null
  color: string
}

const summaryCards = computed<SummaryCard[]>(() => [
  {
    title: 'Revenue',
    value: formatCurrency(totalRevenue.value),
    icon: 'mdi-currency-usd',
    change: revenueChange.value,
    color: palette.primary,
  },
  {
    title: 'Visitors',
    value: formatNumber(totalVisitors.value),
    icon: 'mdi-account-group',
    change: visitorsChange.value,
    color: palette.secondary,
  },
  {
    title: 'Conversions',
    value: avgConversions.value + '%',
    icon: 'mdi-percent',
    change: conversionsChange.value,
    color: palette.accent,
  },
  {
    title: 'Orders',
    value: formatNumber(totalOrders.value),
    icon: 'mdi-cart',
    change: ordersChange.value,
    color: '#FF7043',
  },
])
</script>

<template>
  <v-container fluid class="pa-4 pa-md-8">
    <!-- Summary Cards -->
    <v-row class="mb-2">
      <v-col v-for="card in summaryCards" :key="card.title" cols="12" sm="6" lg="3" class="py-3">
        <v-card variant="tonal" class="pa-5 fill-height" rounded="lg">
          <div class="d-flex align-center justify-space-between mb-3">
            <span class="text-body-2 text-medium-emphasis text-uppercase tracking-wide">{{ card.title }}</span>
            <v-avatar :color="card.color" size="36" variant="tonal">
              <v-icon size="20">{{ card.icon }}</v-icon>
            </v-avatar>
          </div>
          <div class="text-h4 font-weight-bold mb-1">{{ card.value }}</div>
          <div v-if="card.change !== null" class="d-flex align-center mt-2">
            <v-icon
              :color="card.change >= 0 ? 'success' : 'error'"
              size="16"
              class="mr-1"
            >
              {{ card.change >= 0 ? 'mdi-arrow-up' : 'mdi-arrow-down' }}
            </v-icon>
            <span
              class="text-caption"
              :class="card.change >= 0 ? 'text-success' : 'text-error'"
            >
              {{ Math.abs(card.change) }}% vs prev month
            </span>
          </div>
          <div v-else class="text-caption text-medium-emphasis mt-2">
            {{ selectedMonth === 'All' ? 'Full year' : 'No prior data' }}
          </div>
        </v-card>
      </v-col>
    </v-row>

    <!-- Revenue Bar + Visitors Line -->
    <v-row class="mb-2">
      <v-col cols="12" md="6" class="py-3">
        <v-card variant="tonal" rounded="lg" class="pa-5">
          <div class="chart-container">
            <Bar :data="revenueChartData" :options="barOptions" />
          </div>
        </v-card>
      </v-col>
      <v-col cols="12" md="6" class="py-3">
        <v-card variant="tonal" rounded="lg" class="pa-5">
          <div class="chart-container">
            <Line :data="visitorsChartData" :options="lineOptions" />
          </div>
        </v-card>
      </v-col>
    </v-row>

    <!-- Conversions Area Chart -->
    <v-row>
      <v-col cols="12" class="py-3">
        <v-card variant="tonal" rounded="lg" class="pa-5">
          <div class="chart-container">
            <Line :data="conversionsChartData" :options="areaOptions" />
          </div>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped>
.chart-container {
  position: relative;
  height: 300px;
}
.tracking-wide {
  letter-spacing: 0.05em;
}
</style>
