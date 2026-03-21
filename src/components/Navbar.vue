<template>
  <nav
    class="navbar"
    :class="{ 'navbar--scrolled': isScrolled, 'navbar--open': isOpen }"
  >
    <div class="navbar__inner">
      <!-- Logo -->
      <a href="javascript:void(0)" class="navbar__logo" @click="scrollTo('about')">
        <span class="navbar__logo-text">ED</span>
        <span class="navbar__logo-divider"></span>
        <span class="navbar__logo-name">Ernest Deo</span>
      </a>

      <!-- Desktop Menu -->
      <ul class="navbar__links">
        <li v-for="item in navItems" :key="item">
          <a
            href="javascript:void(0)"
            class="navbar__link"
            :class="{ 'navbar__link--active': activeSection === item.toLowerCase() }"
            @click="scrollTo(item.toLowerCase())"
          >
            {{ item }}
            <span class="navbar__link-dot"></span>
          </a>
        </li>
        <li>
          <a href="javascript:void(0)" class="navbar__cta" @click="scrollTo('services')">
            Hire Me
          </a>
        </li>
      </ul>

      <!-- Mobile Toggle -->
      <button class="navbar__toggle" @click="isOpen = !isOpen" aria-label="menu">
        <span class="navbar__toggle-bar" :class="{ 'bar--1-open': isOpen }"></span>
        <span class="navbar__toggle-bar" :class="{ 'bar--2-open': isOpen }"></span>
        <span class="navbar__toggle-bar" :class="{ 'bar--3-open': isOpen }"></span>
      </button>
    </div>

    <!-- Mobile Menu -->
    <transition name="mobile-menu">
      <div v-if="isOpen" class="navbar__mobile">
        <a
          v-for="item in [...navItems, 'Services']"
          :key="item"
          href="javascript:void(0)"
          class="navbar__mobile-link"
          @click="scrollTo(item.toLowerCase()); isOpen = false"
        >
          {{ item }}
        </a>
        <a href="javascript:void(0)" class="navbar__mobile-cta" @click="scrollTo('services'); isOpen = false">
          Hire Me →
        </a>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const isScrolled = ref(false);
const isOpen = ref(false);
const activeSection = ref("about");
const navItems = ["About", "Skills", "Projects", "Contact"];

function scrollTo(id) {
  const el = document.getElementById(id);
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
}

function handleScroll() {
  isScrolled.value = window.scrollY > 40;

  const sections = ["about", "skills", "projects", "services", "contact"];
  for (const id of sections) {
    const el = document.getElementById(id);
    if (el) {
      const rect = el.getBoundingClientRect();
      if (rect.top <= 120 && rect.bottom >= 120) {
        activeSection.value = id;
        break;
      }
    }
  }
}

onMounted(() => window.addEventListener("scroll", handleScroll));
onUnmounted(() => window.removeEventListener("scroll", handleScroll));
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
  padding: 1.4rem 0;
  transition: all 0.4s ease;
}

.navbar--scrolled {
  background: rgba(8, 18, 32, 0.92);
  backdrop-filter: blur(20px);
  padding: 0.9rem 0;
  border-bottom: 1px solid rgba(100, 180, 220, 0.12);
}

.navbar__inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  text-decoration: none;
}

.navbar__logo-text {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.3rem;
  font-weight: 700;
  color: #64b8dc;
  letter-spacing: 0.05em;
}

.navbar__logo-divider {
  width: 1px;
  height: 1.2rem;
  background: rgba(100, 184, 220, 0.4);
}

.navbar__logo-name {
  font-size: 0.9rem;
  font-weight: 500;
  color: rgba(255,255,255,0.7);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.navbar__links {
  display: flex;
  align-items: center;
  gap: 2.5rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.navbar__link {
  position: relative;
  color: rgba(255, 255, 255, 0.65);
  text-decoration: none;
  font-size: 0.88rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  transition: color 0.3s;
  padding-bottom: 4px;
}

.navbar__link:hover,
.navbar__link--active {
  color: #fff;
}

.navbar__link-dot {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%) scale(0);
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #64b8dc;
  transition: transform 0.3s ease;
}

.navbar__link:hover .navbar__link-dot,
.navbar__link--active .navbar__link-dot {
  transform: translateX(-50%) scale(1);
}

.navbar__cta {
  display: inline-block;
  padding: 0.55rem 1.4rem;
  border: 1px solid rgba(100, 184, 220, 0.5);
  border-radius: 100px;
  color: #64b8dc;
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  transition: all 0.3s ease;
}

.navbar__cta:hover {
  background: #64b8dc;
  color: #081220;
  border-color: #64b8dc;
}

.navbar__toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.navbar__toggle-bar {
  display: block;
  width: 24px;
  height: 2px;
  background: #fff;
  border-radius: 2px;
  transition: all 0.3s ease;
}

.bar--1-open { transform: rotate(45deg) translate(5px, 5px); }
.bar--2-open { opacity: 0; }
.bar--3-open { transform: rotate(-45deg) translate(5px, -5px); }

.navbar__mobile {
  display: flex;
  flex-direction: column;
  padding: 1.5rem 2rem 2rem;
  gap: 0;
  border-top: 1px solid rgba(100, 184, 220, 0.1);
  background: rgba(8, 18, 32, 0.97);
}

.navbar__mobile-link {
  padding: 0.9rem 0;
  color: rgba(255,255,255,0.7);
  text-decoration: none;
  font-size: 1rem;
  font-weight: 500;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  transition: color 0.2s;
}

.navbar__mobile-link:hover { color: #fff; }

.navbar__mobile-cta {
  margin-top: 1.5rem;
  display: inline-block;
  padding: 0.85rem 2rem;
  background: linear-gradient(135deg, #1a3d64, #1d546c);
  color: #fff;
  text-decoration: none;
  border-radius: 8px;
  font-weight: 600;
  text-align: center;
}

.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}
.mobile-menu-enter-from,
.mobile-menu-leave-to {
  opacity: 0;
  max-height: 0;
}
.mobile-menu-enter-to,
.mobile-menu-leave-from {
  opacity: 1;
  max-height: 500px;
}

@media (max-width: 768px) {
  .navbar__links { display: none; }
  .navbar__toggle { display: flex; }
  .navbar { background: rgba(8, 18, 32, 0.95); backdrop-filter: blur(20px); }
}
</style>