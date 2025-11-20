<template>
  <section
    id="skills"
    class="px-8 py-20 relative overflow-hidden text-white"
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

    <div class="max-w-6xl mx-auto relative z-10">
      <div class="text-center mb-16">
        <h3 class="text-4xl md:text-5xl font-bold mb-4">
          Skills & Technologies
        </h3>
        <p class="text-lg opacity-90">Technologies and tools I work with</p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="(skill, index) in skills"
          :key="index"
          class="group relative bg-white/10 backdrop-blur-lg rounded-2xl p-6 shadow-xl hover:shadow-2xl border border-white/10 transition-all duration-500 hover:-translate-y-2"
          @mouseover="activeSkill = index"
          @mouseout="activeSkill = null"
        >
          <div class="text-center">
            <div
              class="text-5xl mb-4 transform group-hover:scale-110 transition-transform duration-300"
            >
              {{ skill.icon }}
            </div>
            <h4 class="text-xl font-bold mb-2">
              {{ skill.name }}
            </h4>

            <div
              class="w-full bg-white/20 rounded-full h-2 mb-2 overflow-hidden"
            >
              <div
                class="h-2 rounded-full transition-all duration-1000"
                :style="{
                  width: activeSkill === index ? skill.level + '%' : '0%',
                  background: 'linear-gradient(to right, #4cc9f0, #4895ef)',
                }"
              ></div>
            </div>

            <p class="text-sm opacity-80">{{ skill.level }}%</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

const mainColor = "#1D546C";
const activeSkill = ref(null);

const skills = [
  { name: "Vue.js", icon: "⚡", level: 90 },
  { name: "JavaScript (ES6+)", icon: "💛", level: 85 },
  { name: "HTML5 & CSS3", icon: "🎨", level: 95 },
  { name: "Tailwind CSS", icon: "🌊", level: 90 },
  { name: "Bootstrap", icon: "🟣", level: 85 },
  { name: "Laravel (PHP)", icon: "🧱", level: 80 },
  { name: "Node.js", icon: "🟢", level: 75 },
  { name: "Python", icon: "🐍", level: 70 },
  { name: "SQL / Database", icon: "🗄️", level: 80 },
  { name: "Git & GitHub", icon: "📚", level: 85 },
  { name: "Docker", icon: "🐳", level: 70 },
  { name: "REST API Integration", icon: "🔗", level: 85 },
];
</script>
