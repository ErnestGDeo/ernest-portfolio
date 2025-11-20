<template>
  <section
    id="about"
    class="flex flex-col md:flex-row justify-between items-center px-8 py-24 relative overflow-hidden"
    style="
      background: linear-gradient(to bottom right, #f4f4f4, white, #f4f4f4);
    "
  >
    <!-- Background gradient circles -->
    <div
      class="absolute top-20 right-20 w-72 h-72 rounded-full opacity-5 blur-3xl"
      :style="{ backgroundColor: mainColor }"
    ></div>
    <div
      class="absolute bottom-20 left-20 w-96 h-96 rounded-full opacity-5 blur-3xl"
      style="background-color: #0c2b4e"
    ></div>

    <!-- Text -->
    <div class="md:w-1/2 z-10">
      <div
        class="inline-block mb-4 px-4 py-2 rounded-full"
        style="background-color: rgba(29, 84, 108, 0.1)"
      >
        <span class="font-semibold" style="color: #0c2b4e"
          >👋 Hello there!</span
        >
      </div>

      <h2 class="text-5xl md:text-6xl font-extrabold mb-6 leading-tight">
        I'm
        <span
          :style="{
            background: 'linear-gradient(to right, #0C2B4E, #1A3D64, #1D546C)',
            WebkitBackgroundClip: 'text',
            WebkitTextFillColor: 'transparent',
            backgroundClip: 'text',
          }"
        >
          Ernest Glorius Deo
        </span>
      </h2>

      <p class="text-lg text-gray-700 mb-8 leading-relaxed">
        A <span class="font-semibold text-[#0C2B4E]">Web Developer</span> with a
        strong foundation in both frontend and backend development. I enjoy
        transforming ideas into interactive, scalable, and user-friendly web
        applications using technologies like
        <span class="font-semibold">Vue.js, Laravel, and Node.js</span>.
      </p>

      <p class="text-lg text-gray-700 mb-8 leading-relaxed">
        With hands-on experience in IT support and system development, I love
        crafting digital solutions that help organizations work smarter and more
        efficiently. Clean code, responsive design, and great user experience
        are what I strive for in every project.
      </p>

      <div class="flex gap-4">
        <a
          href="#projects"
          class="px-8 py-4 rounded-full font-semibold text-white hover:shadow-2xl hover:scale-105 transition-all duration-300"
          style="background: linear-gradient(to right, #0c2b4e, #1a3d64)"
        >
          View My Work
        </a>
        <a
          href="#contact"
          class="border-2 px-8 py-4 rounded-full font-semibold hover:text-white transition-all duration-300"
          :style="{ borderColor: mainColor, color: '#0C2B4E' }"
          @mouseover="hovered = true"
          @mouseout="hovered = false"
          :class="hovered ? 'bg-[#1D546C] text-white' : ''"
        >
          Get In Touch
        </a>
      </div>
    </div>

    <!-- Animated profile image -->
    <div class="md:w-1/4 mt-12 md:mt-0 z-10">
      <div
        class="relative"
        @mousemove="handleMouseMove"
        @mouseleave="resetImagePosition"
      >
        <div
          class="absolute inset-0 rounded-full animate-pulse opacity-20"
          style="background: linear-gradient(to right, #0c2b4e, #1d546c)"
        ></div>

        <img
          :src="profile"
          alt="profile"
          class="rounded-full w-72 h-72 mx-auto shadow-2xl object-cover border-8 border-white relative z-10 transition-transform duration-300 ease-out"
          :style="{
            transform: `translateX(${offsetX}px) rotateY(${offsetX / 10}deg)`,
          }"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";
import profile from "../assets/DSCF6017.jpg";

const mainColor = "#1D546C";
const hovered = ref(false);
const offsetX = ref(0);

function handleMouseMove(event) {
  const container = event.currentTarget.getBoundingClientRect();
  const x = event.clientX - container.left;
  const centerX = container.width / 2;
  const moveX = ((x - centerX) / centerX) * 100;
  offsetX.value = moveX;
}

function resetImagePosition() {
  offsetX.value = 0;
}
</script>
