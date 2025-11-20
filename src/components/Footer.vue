<template>
  <footer
    class="text-center py-8 text-sm text-gray-600"
    style="background-color: #f4f4f4"
  >
    <p class="font-medium">© {{ year }} Ernest Deo. All rights reserved.</p>
    <p class="mt-2 text-gray-500">Built with 💙 using Vue.js & Tailwind CSS</p>
  </footer>
</template>

<script setup>
import { computed } from "vue";
const year = new Date().getFullYear();
</script>
