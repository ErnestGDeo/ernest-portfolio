<template>
  <section
    id="contact"
    class="px-8 py-20 text-white text-center relative overflow-hidden"
    style="
      background: linear-gradient(to bottom right, #0c2b4e, #1a3d64, #1d546c);
    "
  >
    <div
      class="absolute top-0 left-0 w-full h-full opacity-10"
      style="
        background-image: radial-gradient(circle, white 1px, transparent 1px);
        background-size: 50px 50px;
      "
    ></div>

    <div class="relative z-10 max-w-4xl mx-auto">
      <h3 class="text-4xl md:text-5xl font-bold mb-6">Get In Touch</h3>
      <p class="text-xl mb-12 opacity-90">
        Feel free to reach out if you want to collaborate, or just say hi 👋
      </p>

      <div class="flex flex-wrap justify-center gap-6 text-lg">
        <a
          v-for="link in contacts"
          :key="link.label"
          :href="link.url"
          target="_blank"
          class="flex items-center gap-3 px-8 py-4 rounded-full backdrop-blur-sm hover:scale-105 transition-all duration-300"
          style="background-color: rgba(255, 255, 255, 0.1)"
          @mouseover="hoveredLink = link.label"
          @mouseout="hoveredLink = ''"
          :style="{
            backgroundColor:
              hoveredLink === link.label
                ? 'rgba(255, 255, 255, 0.2)'
                : 'rgba(255, 255, 255, 0.1)',
          }"
        >
          {{ link.icon }} {{ link.label }}
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

const hoveredLink = ref("");
const contacts = [
  {
    label: "Email",
    url: "https://mail.google.com/mail/?view=cm&fs=1&to=ernestgloriusdeo@gmail.com",
    icon: "📧",
  },

  { label: "GitHub", url: "https://github.com/ErnestGDeo", icon: "💻" },
  {
    label: "LinkedIn",
    url: "https://www.linkedin.com/in/ernest-glorius-deo-8917b3286/",
    icon: "🔗",
  },
];
</script>
