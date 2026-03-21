<template>
  <footer class="footer">
    <div class="footer__inner">
      <div class="footer__left">
        <span class="footer__logo">Ernest Deo</span>
        <p class="footer__tagline">Building digital experiences<br/>with purpose & precision.</p>
      </div>
      <div class="footer__links">
        <a v-for="item in navItems" :key="item" :href="'#' + item.toLowerCase()" class="footer__link">
          {{ item }}
        </a>
      </div>
    </div>
    <div class="footer__bottom">
      <p class="footer__copy">© {{ year }} Ernest Glorius Deo. All rights reserved.</p>
      <p class="footer__built">Built with 💙 using Vue.js & Tailwind CSS</p>
    </div>
  </footer>
</template>

<script setup>
import { computed } from "vue";
const year = new Date().getFullYear();
const navItems = ["About", "Skills", "Projects", "Services", "Contact"];
</script>

<style scoped>
.footer {
  background: #040b15;
  border-top: 1px solid rgba(255,255,255,0.06);
  padding: 3.5rem 2rem 2rem;
}

.footer__inner {
  max-width: 1200px;
  margin: 0 auto 2.5rem;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 2rem;
  flex-wrap: wrap;
}

.footer__logo {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.3rem;
  font-weight: 700;
  color: #fff;
  display: block;
  margin-bottom: 0.75rem;
}

.footer__tagline {
  color: rgba(255,255,255,0.35);
  font-size: 0.85rem;
  line-height: 1.7;
  margin: 0;
}

.footer__links {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
  align-items: center;
}

.footer__link {
  color: rgba(255,255,255,0.4);
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  transition: color 0.2s;
}

.footer__link:hover {
  color: rgba(255,255,255,0.8);
}

.footer__bottom {
  max-width: 1200px;
  margin: 0 auto;
  padding-top: 2rem;
  border-top: 1px solid rgba(255,255,255,0.05);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.footer__copy,
.footer__built {
  color: rgba(255,255,255,0.25);
  font-size: 0.8rem;
  margin: 0;
}
</style>