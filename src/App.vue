<script setup lang="ts">
import AppAlert from './components/AppAlert.vue'
import { ref } from 'vue'

const alerts = ref([
  { type: 'info', message: 'New software update available.' },
  { type: 'success', message: 'Your purchase has been confirmed!' },
  { type: 'warning', message: 'Warning: Invalid email address!' },
  { type: 'error', message: 'Error! Task failed successfully!' },
])
</script>

<template>
  <div class="p-5">
    <AppAlert
      v-for="alert in alerts"
      :key="alert.message"
      :type="alert.type"
      @schließen="($event) => (alerts = alerts.filter((a) => a.message !== alert.message))"
    >
      {{ alert.message }}
    </AppAlert>
  </div>
  <pre>{{ alerts }}</pre>
</template>

<style scoped></style>
