<template>
  <section id="skills" class="skills">
    <div class="skills__bg">
      <div class="skills__bg-orb skills__bg-orb--1"></div>
      <div class="skills__bg-orb skills__bg-orb--2"></div>
    </div>

    <div class="skills__inner">
      <div class="skills__header">
        <span class="skills__eyebrow">What I Work With</span>
        <h2 class="skills__title">Skills & Technologies</h2>
        <p class="skills__subtitle">A toolkit built through real-world projects and continuous learning</p>
      </div>

      <div class="skills__grid">
        <div
          v-for="(skill, index) in skills"
          :key="skill.name"
          class="skill-card"
          :class="{ 'skill-card--visible': visibleCards[index] }"
          :style="{ transitionDelay: `${(index % 4) * 80}ms` }"
          @mouseenter="hoveredIndex = index"
          @mouseleave="hoveredIndex = null"
          ref="cardRefs"
        >
          <div class="skill-card__icon">{{ skill.icon }}</div>
          <div class="skill-card__body">
            <h4 class="skill-card__name">{{ skill.name }}</h4>
            <div class="skill-card__bar-wrap">
              <div
                class="skill-card__bar"
                :style="{ width: hoveredIndex === index ? skill.level + '%' : '0%' }"
              ></div>
            </div>
            <span class="skill-card__level">{{ skill.level }}%</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const cardRefs = ref([]);
const hoveredIndex = ref(null);
const visibleCards = ref({});

const skills = [
  { name: "Vue.js", icon: "⚡", level: 90 },
  { name: "JavaScript ES6+", icon: "💛", level: 85 },
  { name: "HTML5 & CSS3", icon: "🎨", level: 95 },
  { name: "Tailwind CSS", icon: "🌊", level: 90 },
  { name: "Bootstrap", icon: "🟣", level: 85 },
  { name: "Laravel (PHP)", icon: "🧱", level: 80 },
  { name: "Node.js", icon: "🟢", level: 75 },
  { name: "Python", icon: "🐍", level: 70 },
  { name: "SQL / Database", icon: "🗄️", level: 80 },
  { name: "Git & GitHub", icon: "📚", level: 85 },
  { name: "Docker", icon: "🐳", level: 70 },
  { name: "REST API", icon: "🔗", level: 85 },
];

let observer;

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        const idx = cardRefs.value.indexOf(entry.target);
        if (entry.isIntersecting && idx !== -1) {
          visibleCards.value[idx] = true;
        }
      });
    },
    { threshold: 0.1, rootMargin: "0px 0px -60px 0px" }
  );

  cardRefs.value.forEach((el) => {
    if (el) observer.observe(el);
  });
});

onUnmounted(() => observer?.disconnect());
</script>

<style scoped>
.skills {
  position: relative;
  padding: 8rem 2rem;
  background: #060f1e;
  overflow: hidden;
}

.skills__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.skills__bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
}

.skills__bg-orb--1 {
  width: 500px;
  height: 500px;
  background: rgba(29, 84, 108, 0.15);
  top: -100px;
  left: -100px;
}

.skills__bg-orb--2 {
  width: 400px;
  height: 400px;
  background: rgba(12, 43, 78, 0.2);
  bottom: -50px;
  right: -50px;
}

.skills__inner {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.skills__header {
  text-align: center;
  margin-bottom: 5rem;
}

.skills__eyebrow {
  display: inline-block;
  color: #64b8dc;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.skills__title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2rem, 4vw, 3rem);
  color: #fff;
  margin: 0 0 1rem;
  font-weight: 700;
}

.skills__subtitle {
  color: rgba(255,255,255,0.45);
  font-size: 1rem;
  max-width: 450px;
  margin: 0 auto;
  line-height: 1.7;
}

.skills__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.2rem;
}

.skill-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 16px;
  padding: 1.6rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  cursor: default;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease, background 0.3s, border-color 0.3s;
}

.skill-card--visible {
  opacity: 1;
  transform: translateY(0);
}

.skill-card:hover {
  background: rgba(100, 184, 220, 0.06);
  border-color: rgba(100, 184, 220, 0.25);
}

.skill-card__icon {
  font-size: 1.8rem;
  flex-shrink: 0;
  filter: drop-shadow(0 0 8px rgba(100, 184, 220, 0.3));
}

.skill-card__body {
  flex: 1;
  min-width: 0;
}

.skill-card__name {
  color: rgba(255,255,255,0.85);
  font-size: 0.88rem;
  font-weight: 600;
  margin: 0 0 0.5rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.skill-card__bar-wrap {
  width: 100%;
  height: 3px;
  background: rgba(255,255,255,0.08);
  border-radius: 100px;
  overflow: hidden;
  margin-bottom: 0.3rem;
}

.skill-card__bar {
  height: 100%;
  background: linear-gradient(90deg, #1d546c, #64b8dc);
  border-radius: 100px;
  transition: width 0.9s cubic-bezier(0.22, 1, 0.36, 1);
}

.skill-card__level {
  color: rgba(100, 184, 220, 0.7);
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.05em;
}

@media (max-width: 1024px) {
  .skills__grid { grid-template-columns: repeat(3, 1fr); }
}

@media (max-width: 768px) {
  .skills__grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 480px) {
  .skills__grid { grid-template-columns: 1fr; }
}
</style>