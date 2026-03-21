<template>
  <section id="projects" class="projects">
    <div class="projects__inner">
      <div class="projects__header">
        <span class="projects__eyebrow">Portfolio</span>
        <h2 class="projects__title">Selected Work</h2>
        <p class="projects__subtitle">Real-world projects built with care and precision</p>
      </div>

      <div class="projects__grid">
        <div
          v-for="(project, index) in projects"
          :key="index"
          class="project-card"
          :class="{ 'project-card--visible': visibleCards[index] }"
          :style="{ transitionDelay: `${(index % 3) * 100}ms` }"
          ref="cardRefs"
          @mouseenter="hovered = index"
          @mouseleave="hovered = null"
        >
          <div class="project-card__img-wrap">
            <img :src="project.image" :alt="project.title" class="project-card__img" />
            <div class="project-card__img-overlay">
              <a :href="project.link" target="_blank" class="project-card__overlay-btn">
                View Project →
              </a>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__tags">
              <span v-for="tag in project.tags" :key="tag" class="project-card__tag">{{ tag }}</span>
            </div>
            <h4 class="project-card__title">{{ project.title }}</h4>
            <p class="project-card__desc">{{ project.description }}</p>
            <a :href="project.link" target="_blank" class="project-card__link">
              View Project
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import skyImage from "../assets/Sky.png";
import skecoImage from "../assets/skeco.png";
import mwpImage from "../assets/mwp.png";
import weddingImage from "../assets/wedding.png";
import mayawanaImage from "../assets/company.png";
import asetImage from "../assets/aset.png";

const cardRefs = ref([]);
const hovered = ref(null);
const visibleCards = ref({});

const projects = [
  {
    title: "Campus Asset System",
    description: "Frontend development using Vue.js + TailwindCSS for a campus asset management system, enabling efficient tracking and reporting.",
    image: asetImage,
    link: "https://github.com/ErnestGDeo/Aset-uksw-fe",
    tags: ["Vue.js", "Tailwind"],
  },
  {
    title: "Asset Monitoring System",
    description: "Built a monitoring web app for Non-Capital Equipment with real-time asset tracking and visual dashboard using Python.",
    image: mwpImage,
    link: "https://github.com/ErnestGDeo/Asset-Monitoring-System",
    tags: ["Python", "Dashboard"],
  },
  {
    title: "Company Profile Website",
    description: "Developed a responsive fullstack company profile website using PHP Native, MySQL, and Bootstrap for business partners.",
    image: mayawanaImage,
    link: "https://github.com/ErnestGDeo/Website-Company-Profile",
    tags: ["PHP", "MySQL", "Bootstrap"],
  },
  {
    title: "Sekecho Restaurant POS",
    description: "Desktop Point of Sale (POS) application for restaurant management using HTML, CSS, Bootstrap, and JavaScript.",
    image: skecoImage,
    link: "https://github.com/ErnestGDeo/skecho-fe",
    tags: ["JavaScript", "Bootstrap"],
  },
  {
    title: "Wedding Invitation",
    description: "An elegant and responsive wedding invitation built with pure HTML, CSS, and JavaScript with beautiful animations.",
    image: weddingImage,
    link: "https://github.com/ErnestGDeo/wedding-invitationv",
    tags: ["HTML", "CSS", "JS"],
  },
  {
    title: "Sky Towing Admin",
    description: "Web-based admin management system built with Laravel and JavaScript to streamline administrative workflows.",
    image: skyImage,
    link: "https://github.com/ErnestGDeo/Sky-Towing-Admin",
    tags: ["Laravel", "JavaScript"],
  },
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
    { threshold: 0.1, rootMargin: "0px 0px -40px 0px" }
  );
  cardRefs.value.forEach((el) => { if (el) observer.observe(el); });
});
onUnmounted(() => observer?.disconnect());
</script>

<style scoped>
.projects {
  padding: 8rem 2rem;
  background: #080f1c;
}

.projects__inner {
  max-width: 1200px;
  margin: 0 auto;
}

.projects__header {
  text-align: center;
  margin-bottom: 5rem;
}

.projects__eyebrow {
  display: inline-block;
  color: #64b8dc;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.projects__title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2rem, 4vw, 3rem);
  color: #fff;
  margin: 0 0 1rem;
  font-weight: 700;
}

.projects__subtitle {
  color: rgba(255,255,255,0.45);
  font-size: 1rem;
  max-width: 400px;
  margin: 0 auto;
}

.projects__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.8rem;
}

.project-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 20px;
  overflow: hidden;
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.7s ease, transform 0.7s ease, border-color 0.3s, box-shadow 0.3s;
}

.project-card--visible {
  opacity: 1;
  transform: translateY(0);
}

.project-card:hover {
  border-color: rgba(100, 184, 220, 0.25);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
  transform: translateY(-6px);
}

.project-card__img-wrap {
  position: relative;
  overflow: hidden;
  height: 200px;
}

.project-card__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.7s ease;
}

.project-card:hover .project-card__img {
  transform: scale(1.08);
}

.project-card__img-overlay {
  position: absolute;
  inset: 0;
  background: rgba(6, 15, 30, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
  backdrop-filter: blur(4px);
}

.project-card:hover .project-card__img-overlay {
  opacity: 1;
}

.project-card__overlay-btn {
  padding: 0.7rem 1.6rem;
  border: 1px solid rgba(255,255,255,0.5);
  border-radius: 100px;
  color: #fff;
  text-decoration: none;
  font-size: 0.88rem;
  font-weight: 600;
  transition: all 0.2s;
  transform: translateY(8px);
}

.project-card:hover .project-card__overlay-btn {
  transform: translateY(0);
}

.project-card__overlay-btn:hover {
  background: rgba(255,255,255,0.15);
}

.project-card__body {
  padding: 1.6rem;
}

.project-card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-bottom: 0.75rem;
}

.project-card__tag {
  padding: 0.25rem 0.7rem;
  background: rgba(100, 184, 220, 0.1);
  border: 1px solid rgba(100, 184, 220, 0.2);
  border-radius: 100px;
  color: #64b8dc;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.05em;
}

.project-card__title {
  color: #fff;
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0 0 0.6rem;
  font-family: 'Playfair Display', Georgia, serif;
}

.project-card__desc {
  color: rgba(255,255,255,0.5);
  font-size: 0.88rem;
  line-height: 1.7;
  margin: 0 0 1.2rem;
}

.project-card__link {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: #64b8dc;
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 600;
  transition: gap 0.2s;
}

.project-card__link svg {
  width: 15px;
  height: 15px;
  transition: transform 0.2s;
}

.project-card__link:hover svg {
  transform: translateX(3px);
}

@media (max-width: 1024px) {
  .projects__grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 600px) {
  .projects__grid { grid-template-columns: 1fr; }
}
</style>