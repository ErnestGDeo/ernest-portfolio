<template>
  <nav
    class="flex justify-between items-center px-8 py-5 shadow-lg bg-white/90 backdrop-blur-sm sticky top-0 z-50 border-b-2"
    :style="{ borderColor: mainColor }"
  >
    <!-- Logo -->
    <h1
      class="text-2xl font-bold"
      :style="{
        background: 'linear-gradient(to right, #0C2B4E, #1D546C)',
        WebkitBackgroundClip: 'text',
        WebkitTextFillColor: 'transparent',
      }"
    >
      Ernest Glorius Deo
    </h1>

    <!-- Desktop Menu -->
    <ul class="hidden md:flex gap-8 font-semibold">
      <li v-for="item in navItems" :key="item">
        <a
          :href="'#' + item.toLowerCase()"
          class="hover:scale-110 inline-block transition-all duration-300"
          @mouseover="hoverColor = item"
          @mouseout="hoverColor = ''"
          :style="{ color: hoverColor === item ? mainColor : 'inherit' }"
        >
          {{ item }}
        </a>
      </li>
    </ul>

    <!-- Mobile Hamburger -->
    <div class="md:hidden cursor-pointer text-3xl" @click="isOpen = !isOpen">
      ☰
    </div>
  </nav>

  <!-- Mobile Menu -->
  <transition name="slide-fade">
    <div
      v-if="isOpen"
      class="md:hidden bg-white/95 backdrop-blur-md shadow-lg py-6 flex flex-col gap-6 text-center font-semibold border-b"
      :style="{ borderColor: mainColor }"
    >
      <a
        v-for="item in navItems"
        :key="item"
        :href="'#' + item.toLowerCase()"
        class="py-2 hover:text-[#1D546C] transition"
        @click="isOpen = false"
      >
        {{ item }}
      </a>
    </div>
  </transition>
</template>

<script setup>
import { ref } from "vue";

const mainColor = "#1D546C";
const hoverColor = ref("");
const navItems = ["About", "Skills", "Projects", "Contact"];
const isOpen = ref(false);
</script>
<style>
.slide-fade-enter-active {
  transition: all 0.3s ease;
}
.slide-fade-leave-active {
  transition: all 0.3s ease;
}
.slide-fade-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.slide-fade-enter-to {
  opacity: 1;
  transform: translateY(0);
}
.slide-fade-leave-from {
  opacity: 1;
  transform: translateY(0);
}
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
