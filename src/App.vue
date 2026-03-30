<script setup lang="ts">
import { ref, provide } from 'vue'
import { RouterView } from 'vue-router'

const months = ['All', 'Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
const selectedMonth = ref('All')

provide('selectedMonth', selectedMonth)
</script>

<template>
  <v-app>
    <v-app-bar flat color="surface" elevation="1" class="px-4 px-md-8">
      <v-app-bar-title>
        <v-icon class="mr-2">mdi-view-dashboard</v-icon>
        My Dashboard
      </v-app-bar-title>
      <template #append>
        <v-select
          v-model="selectedMonth"
          :items="months"
          density="compact"
          variant="outlined"
          hide-details
          style="max-width: 160px"
        />
      </template>
    </v-app-bar>

    <v-main>
      <RouterView />
    </v-main>
  </v-app>
</template>

<style>
html, body {
  overflow-y: auto;
}
</style>
