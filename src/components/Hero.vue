<template>
  <section id="about" class="hero">
    <!-- Animated background -->
    <div class="hero__bg">
      <div class="hero__bg-orb hero__bg-orb--1"></div>
      <div class="hero__bg-orb hero__bg-orb--2"></div>
      <div class="hero__bg-orb hero__bg-orb--3"></div>
      <div class="hero__bg-grid"></div>
    </div>

    <div class="hero__inner">
      <!-- Left Content -->
      <div class="hero__content" :class="{ 'hero__content--visible': mounted }">
        <div class="hero__badge">
          <span class="hero__badge-dot"></span>
          Available for freelance work
        </div>

        <h1 class="hero__title">
          <span class="hero__title-hi">Hello, I'm</span>
          <span class="hero__title-name">Ernest<br/>Glorius Deo</span>
        </h1>

        <div class="hero__role">
          <span class="hero__role-label">Web Developer</span>
          <span class="hero__role-sep">·</span>
          <span class="hero__role-label">UI Enthusiast</span>
          <span class="hero__role-sep">·</span>
          <span class="hero__role-label">Freelancer</span>
        </div>

        <p class="hero__desc">
          I craft beautiful, high-performance web applications with a strong focus on clean code and seamless user experience. 
          Specializing in <strong>Vue.js, Laravel</strong>, and <strong>Node.js</strong> — from idea to deployment.
        </p>

        <div class="hero__actions">
          <a href="javascript:void(0)" class="hero__btn hero__btn--primary" @click="scrollTo('projects')">
            View My Work
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
          </a>
          <a href="javascript:void(0)" class="hero__btn hero__btn--secondary" @click="scrollTo('services')">
            Hire Me
          </a>
        </div>

        <!-- Stats -->
        <div class="hero__stats">
          <div class="hero__stat">
            <span class="hero__stat-num">10+</span>
            <span class="hero__stat-label">Projects</span>
          </div>
          <div class="hero__stat-divider"></div>
          <div class="hero__stat">
            <span class="hero__stat-num">3+</span>
            <span class="hero__stat-label">Years Exp.</span>
          </div>
          <div class="hero__stat-divider"></div>
          <div class="hero__stat">
            <span class="hero__stat-num">100%</span>
            <span class="hero__stat-label">Satisfaction</span>
          </div>
        </div>
      </div>

      <!-- Right: Profile Image -->
      <div class="hero__visual" :class="{ 'hero__visual--visible': mounted }">
        <div class="hero__img-wrap"
          @mousemove="handleMouseMove"
          @mouseleave="resetPos"
          :style="{ transform: `perspective(800px) rotateY(${tilt.x}deg) rotateX(${tilt.y}deg)` }"
        >
          <div class="hero__img-ring hero__img-ring--outer"></div>
          <div class="hero__img-ring hero__img-ring--inner"></div>
          <img :src="profile" alt="Ernest Glorius Deo" class="hero__img" />
          <div class="hero__img-glow"></div>

          <!-- Floating badges -->
          <div class="hero__float hero__float--vue">
            <span>⚡</span> Vue.js
          </div>
          <div class="hero__float hero__float--laravel">
            <span>🧱</span> Laravel
          </div>
          <div class="hero__float hero__float--node">
            <span>🟢</span> Node.js
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll">
      <div class="hero__scroll-line"></div>
      <span>Scroll</span>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";
import profile from "../assets/prof.jpg";

const mounted = ref(false);
const tilt = ref({ x: 0, y: 0 });

onMounted(() => {
  setTimeout(() => mounted.value = true, 100);
});

function scrollTo(id) {
  const el = document.getElementById(id);
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function handleMouseMove(e) {
  const rect = e.currentTarget.getBoundingClientRect();
  const x = ((e.clientX - rect.left) / rect.width - 0.5) * 14;
  const y = -((e.clientY - rect.top) / rect.height - 0.5) * 14;
  tilt.value = { x, y };
}

function resetPos() {
  tilt.value = { x: 0, y: 0 };
}
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: #060f1e;
  overflow: hidden;
  padding-top: 80px;
}

.hero__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.hero__bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.18;
}

.hero__bg-orb--1 {
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, #1d546c, transparent);
  top: -100px;
  right: -100px;
  animation: drift 12s ease-in-out infinite alternate;
}

.hero__bg-orb--2 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, #0c2b4e, transparent);
  bottom: -50px;
  left: -50px;
  animation: drift 16s ease-in-out infinite alternate-reverse;
}

.hero__bg-orb--3 {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, #64b8dc, transparent);
  top: 50%;
  left: 40%;
  opacity: 0.06;
  animation: drift 20s ease-in-out infinite alternate;
}

.hero__bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(100, 184, 220, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(100, 184, 220, 0.04) 1px, transparent 1px);
  background-size: 60px 60px;
}

@keyframes drift {
  from { transform: translate(0, 0) scale(1); }
  to { transform: translate(30px, 20px) scale(1.08); }
}

.hero__inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 4rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4rem;
  width: 100%;
}

.hero__content {
  flex: 1;
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.9s cubic-bezier(0.22, 1, 0.36, 1);
}

.hero__content--visible {
  opacity: 1;
  transform: translateY(0);
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.45rem 1rem;
  border: 1px solid rgba(100, 184, 220, 0.25);
  border-radius: 100px;
  color: #64b8dc;
  font-size: 0.82rem;
  font-weight: 500;
  margin-bottom: 2rem;
  background: rgba(100, 184, 220, 0.05);
  letter-spacing: 0.04em;
}

.hero__badge-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px #4ade80;
  animation: pulse-dot 2s ease-in-out infinite;
}

@keyframes pulse-dot {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(0.8); }
}

.hero__title {
  margin: 0 0 1.2rem;
}

.hero__title-hi {
  display: block;
  color: rgba(255,255,255,0.45);
  font-size: 1.1rem;
  font-weight: 400;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 0.5rem;
  font-family: 'Playfair Display', Georgia, serif;
}

.hero__title-name {
  display: block;
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2.8rem, 6vw, 4.5rem);
  font-weight: 700;
  line-height: 1.08;
  background: linear-gradient(135deg, #ffffff 30%, #64b8dc 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero__role {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.8rem;
  flex-wrap: wrap;
}

.hero__role-label {
  color: rgba(255,255,255,0.55);
  font-size: 0.9rem;
  font-weight: 400;
  letter-spacing: 0.05em;
}

.hero__role-sep {
  color: rgba(100, 184, 220, 0.5);
  font-size: 1.2rem;
}

.hero__desc {
  color: rgba(255,255,255,0.6);
  font-size: 1.05rem;
  line-height: 1.8;
  margin-bottom: 2.5rem;
  max-width: 500px;
}

.hero__desc strong {
  color: rgba(255,255,255,0.9);
  font-weight: 600;
}

.hero__actions {
  display: flex;
  gap: 1rem;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.hero__btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.85rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
  transition: all 0.3s ease;
}

.hero__btn svg {
  width: 18px;
  height: 18px;
  transition: transform 0.3s;
}

.hero__btn--primary {
  background: linear-gradient(135deg, #1a3d64, #1d546c);
  color: #fff;
  border: 1px solid transparent;
}

.hero__btn--primary:hover {
  background: linear-gradient(135deg, #1d546c, #2a6e8a);
  transform: translateY(-2px);
  box-shadow: 0 12px 35px rgba(29, 84, 108, 0.4);
}

.hero__btn--primary:hover svg {
  transform: translateX(3px);
}

.hero__btn--secondary {
  background: transparent;
  color: rgba(255,255,255,0.8);
  border: 1px solid rgba(255,255,255,0.2);
}

.hero__btn--secondary:hover {
  border-color: rgba(100, 184, 220, 0.5);
  color: #64b8dc;
  transform: translateY(-2px);
}

.hero__stats {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.hero__stat {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.hero__stat-num {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.8rem;
  font-weight: 700;
  color: #fff;
  line-height: 1;
}

.hero__stat-label {
  font-size: 0.78rem;
  color: rgba(255,255,255,0.4);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.hero__stat-divider {
  width: 1px;
  height: 2.5rem;
  background: rgba(255,255,255,0.1);
}

/* Right visual */
.hero__visual {
  flex-shrink: 0;
  opacity: 0;
  transform: translateX(30px);
  transition: all 1s cubic-bezier(0.22, 1, 0.36, 1) 0.2s;
}

.hero__visual--visible {
  opacity: 1;
  transform: translateX(0);
}

.hero__img-wrap {
  position: relative;
  width: 340px;
  height: 340px;
  transition: transform 0.2s ease;
  cursor: default;
}

.hero__img-ring {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(100, 184, 220, 0.2);
  animation: spin-ring 20s linear infinite;
}

.hero__img-ring--outer {
  inset: -24px;
  border-top-color: rgba(100, 184, 220, 0.6);
  border-right-color: transparent;
  border-bottom-color: transparent;
  border-left-color: transparent;
}

.hero__img-ring--inner {
  inset: -12px;
  border-bottom-color: rgba(100, 184, 220, 0.4);
  border-top-color: transparent;
  border-right-color: transparent;
  border-left-color: transparent;
  animation-direction: reverse;
  animation-duration: 14s;
}

@keyframes spin-ring {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.hero__img {
  width: 340px;
  height: 340px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid rgba(100, 184, 220, 0.2);
  display: block;
}

.hero__img-glow {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: radial-gradient(circle at 50% 50%, rgba(29, 84, 108, 0.3), transparent 70%);
  pointer-events: none;
}

/* Floating tech badges */
.hero__float {
  position: absolute;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.5rem 1rem;
  background: rgba(8, 18, 32, 0.85);
  border: 1px solid rgba(100, 184, 220, 0.2);
  border-radius: 100px;
  color: rgba(255,255,255,0.85);
  font-size: 0.78rem;
  font-weight: 600;
  backdrop-filter: blur(12px);
  animation: float-badge 4s ease-in-out infinite;
}

.hero__float--vue {
  top: 20px;
  right: -20px;
  animation-delay: 0s;
}

.hero__float--laravel {
  bottom: 60px;
  right: -30px;
  animation-delay: 1.3s;
}

.hero__float--node {
  bottom: 10px;
  left: -20px;
  animation-delay: 2.6s;
}

@keyframes float-badge {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

/* Scroll indicator */
.hero__scroll {
  position: absolute;
  bottom: 2.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: rgba(255,255,255,0.3);
  font-size: 0.7rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.hero__scroll-line {
  width: 1px;
  height: 40px;
  background: linear-gradient(to bottom, rgba(100, 184, 220, 0.6), transparent);
  animation: scroll-pulse 2s ease-in-out infinite;
}

@keyframes scroll-pulse {
  0%, 100% { opacity: 0.3; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(1.2); }
}

@media (max-width: 900px) {
  .hero__inner {
    flex-direction: column-reverse;
    text-align: center;
    padding: 2rem 1.5rem;
    gap: 2.5rem;
  }

  .hero__content { align-items: center; }
  .hero__role { justify-content: center; }
  .hero__desc { margin: 0 auto 2rem; }
  .hero__actions { justify-content: center; }
  .hero__stats { justify-content: center; }

  .hero__img-wrap { width: 240px; height: 240px; }
  .hero__img { width: 240px; height: 240px; }
  .hero__float { display: none; }
  .hero__scroll { display: none; }
}
</style>