<template>
  <section id="projects" class="px-8 py-20 bg-white relative overflow-hidden">
    <div class="max-w-6xl mx-auto">
      <!-- Header -->
      <div class="text-center mb-16">
        <h3
          class="text-4xl md:text-5xl font-bold mb-4"
          :style="{
            background: 'linear-gradient(to right, #0C2B4E, #1D546C)',
            WebkitBackgroundClip: 'text',
            WebkitTextFillColor: 'transparent',
          }"
        >
          My Projects
        </h3>
        <p class="text-gray-600 text-lg">
          Some of the real-world and academic projects I’ve built
        </p>
      </div>

      <!-- Projects Grid -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-10">
        <transition-group name="fade-up" tag="div" class="contents">
          <div
            v-for="(project, index) in projects"
            :key="index"
            class="group rounded-2xl overflow-hidden shadow-xl hover:shadow-2xl transition-all duration-500 border-2 border-transparent hover:-translate-y-3 hover:border-[#1D546C]/50 bg-white opacity-0 animate-fadeIn"
            :style="{ animationDelay: `${index * 0.15}s` }"
          >
            <!-- Gambar -->
            <div class="overflow-hidden h-48">
              <img
                :src="project.image"
                alt="project"
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
              />
            </div>
            <!-- Konten -->
            <div class="p-6">
              <h4 class="text-xl font-bold mb-3 text-[#0C2B4E]">
                {{ project.title }}
              </h4>
              <p class="text-gray-600 text-sm mb-6 leading-relaxed">
                {{ project.description }}
              </p>
              <a
                :href="project.link"
                target="_blank"
                class="inline-flex items-center gap-2 font-semibold transition-all duration-300 group px-4 py-2 rounded-full text-white"
                style="background: linear-gradient(to right, #0c2b4e, #1d546c)"
              >
                View Project
                <span
                  class="transform group-hover:translate-x-1 transition-transform"
                  >→</span
                >
              </a>
            </div>
          </div>
        </transition-group>
      </div>
    </div>

    <!-- Background Gradients -->
    <div
      class="absolute top-0 right-0 w-72 h-72 bg-[#1D546C] opacity-10 rounded-full blur-3xl"
    ></div>
    <div
      class="absolute bottom-0 left-0 w-96 h-96 bg-[#0C2B4E] opacity-10 rounded-full blur-3xl"
    ></div>
  </section>
</template>

<script setup>
import skyImage from "../assets/Sky.png";
import skecoImage from "../assets/skeco.png";
import mwpImage from "../assets/mwp.png";
import weddingImage from "../assets/wedding.png";
import mayawanaImage from "../assets/company.png";
import asetImage from "../assets/aset.png";

const projects = [
  {
    title: "Campus Asset System",
    description:
      "Frontend development using Vue.js + TailwindCSS for a campus asset management system, enabling efficient tracking and reporting.",
    image: asetImage,
    link: "https://github.com/ErnestGDeo/Aset-uksw-fe",
  },
  {
    title: "Asset Monitoring System",
    description:
      "Built a monitoring web app for Non-Capital Equipment with real-time asset tracking and visual dashboard using Python",
    image: mwpImage,
    link: "https://github.com/ErnestGDeo/Asset-Monitoring-System",
  },
  {
    title: "Company Profile Website",
    description:
      "Developed a responsive fullstack company profile website using PHP Native, MySQL, and Bootstrap for business partners.",
    image: mayawanaImage,
    link: "https://github.com/ErnestGDeo/Website-Company-Profile",
  },
  {
    title: "Sekecho Restaurant POS",
    description:
      "Desktop Point of Sale (POS) application for restaurant management using HTML, CSS, Bootstrap, and JavaScript.",
    image: skecoImage,
    link: "https://github.com/ErnestGDeo/skecho-fe",
  },
  {
    title: "Wedding Invitation Website",
    description:
      "A personal project — elegant and responsive wedding invitation built with pure HTML, CSS, and JavaScript.",
    image: weddingImage,
    link: "https://github.com/ErnestGDeo/wedding-invitationv",
  },
  {
    title: "Admin Application",
    description:
      "Web-based admin management system built with Laravel and JavaScript to streamline administrative workflows.",
    image: skyImage,
    link: "https://github.com/ErnestGDeo/Sky-Towing-Admin",
  },
];
</script>

<style scoped>
/* ✨ Animasi Fade & Slide-Up */
@keyframes fadeInUp {
  0% {
    opacity: 0;
    transform: translateY(40px) scale(0.95);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.animate-fadeIn {
  animation: fadeInUp 0.8s ease forwards;
}

/* Transition group smooth */
.fade-up-enter-active,
.fade-up-leave-active {
  transition: all 0.6s ease;
}
.fade-up-enter-from {
  opacity: 0;
  transform: translateY(40px);
}
.fade-up-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
</style>
