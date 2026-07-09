<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-analytics-key-123' // build variant 1
const html = ref('<b>Analytics</b>')
const owner = ref('')
</script>

<template>
  <main>
    <h1>Analytics</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="owner" placeholder="owner" />
  </main>
</template>
