<template>
  <section id="services" class="services">
    <div class="services__bg">
      <div class="services__bg-orb services__bg-orb--1"></div>
      <div class="services__bg-orb services__bg-orb--2"></div>
      <div class="services__bg-pattern"></div>
    </div>

    <div class="services__inner">
      <!-- Header -->
      <div class="services__header">
        <span class="services__eyebrow">Open for Work</span>
        <h2 class="services__title">I Build Websites<br/><em>That Work for You</em></h2>
        <p class="services__subtitle">
          Looking for a professional website for your business, startup, or personal brand?
          I offer end-to-end web development services — from design to deployment.
        </p>
      </div>

      <!-- Service Cards -->
      <div class="services__grid">
        <div
          v-for="(service, i) in services"
          :key="i"
          class="service-card"
          :class="{ 'service-card--featured': service.featured }"
        >
          <div class="service-card__icon">{{ service.icon }}</div>
          <h3 class="service-card__title">{{ service.title }}</h3>
          <p class="service-card__desc">{{ service.desc }}</p>
          <ul class="service-card__list">
            <li v-for="item in service.features" :key="item">
              <span class="service-card__check">✓</span>
              {{ item }}
            </li>
          </ul>
          <div v-if="service.featured" class="service-card__badge">Most Popular</div>
        </div>
      </div>

      <!-- Why Me -->
      <div class="services__why">
        <div class="services__why-header">
          <h3 class="services__why-title">Why Work With Me?</h3>
        </div>
        <div class="services__why-grid">
          <div v-for="reason in reasons" :key="reason.title" class="reason-item">
            <div class="reason-item__icon">{{ reason.icon }}</div>
            <div>
              <h4 class="reason-item__title">{{ reason.title }}</h4>
              <p class="reason-item__desc">{{ reason.desc }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- CTA Banner -->
      <div class="services__cta">
        <div class="services__cta-content">
          <h3 class="services__cta-title">Ready to Build Something Great?</h3>
          <p class="services__cta-desc">Let's discuss your project and bring your vision to life.</p>
        </div>
        <a
          href="https://mail.google.com/mail/?view=cm&fs=1&to=ernestgloriusdeo@gmail.com"
          target="_blank"
          class="services__cta-btn"
        >
          Start a Project →
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    icon: "🖥️",
    title: "Landing Page",
    desc: "A fast, beautiful, and conversion-optimized landing page for your product or business.",
    features: [
      "Responsive on all devices",
      "Modern UI/UX design",
      "Fast load performance",
      "SEO-friendly structure",
      "Up to 3 revisions",
    ],
    featured: false,
  },
  {
    icon: "🏢",
    title: "Company Profile Website",
    desc: "A professional multi-page website that presents your business, team, and services with impact.",
    features: [
      "Multi-page (5–8 pages)",
      "CMS / Admin panel",
      "Contact form & Google Maps",
      "Mobile-first responsive",
      "1 month post-launch support",
    ],
    featured: true,
  },
  {
    icon: "⚙️",
    title: "Web Application",
    desc: "Custom web applications with backend logic, database, and user authentication — built to scale.",
    features: [
      "Full-stack (Vue + Laravel / Node)",
      "Database design & API",
      "Authentication system",
      "Role-based access control",
      "3 months support",
    ],
    featured: false,
  },
];

const reasons = [
  {
    icon: "🎯",
    title: "Goal-Oriented",
    desc: "I focus on results — not just pretty designs, but websites that convert visitors into customers.",
  },
  {
    icon: "💬",
    title: "Clear Communication",
    desc: "You'll always know the project status. No ghosting, no surprises — just transparent collaboration.",
  },
  {
    icon: "⚡",
    title: "Fast Delivery",
    desc: "I respect deadlines. Projects are delivered on time without compromising on quality.",
  },
  {
    icon: "🔧",
    title: "Post-Launch Support",
    desc: "Launching is just the beginning. I provide after-launch support to keep your site running smoothly.",
  },
];
</script>

<style scoped>
.services {
  position: relative;
  padding: 8rem 2rem;
  background: #060f1e;
  overflow: hidden;
}

.services__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.services__bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
}

.services__bg-orb--1 {
  width: 600px;
  height: 600px;
  background: rgba(29, 84, 108, 0.12);
  top: -100px;
  right: -200px;
}

.services__bg-orb--2 {
  width: 400px;
  height: 400px;
  background: rgba(12, 43, 78, 0.15);
  bottom: 0;
  left: -100px;
}

.services__bg-pattern {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(100, 184, 220, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(100, 184, 220, 0.03) 1px, transparent 1px);
  background-size: 60px 60px;
}

.services__inner {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.services__header {
  text-align: center;
  margin-bottom: 5rem;
}

.services__eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: #4ade80;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 1.2rem;
}

.services__eyebrow::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px #4ade80;
  animation: pulse-green 2s infinite;
}

@keyframes pulse-green {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.services__title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2.2rem, 5vw, 3.5rem);
  color: #fff;
  margin: 0 0 1.2rem;
  font-weight: 700;
  line-height: 1.15;
}

.services__title em {
  font-style: italic;
  background: linear-gradient(135deg, #64b8dc, #1d546c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.services__subtitle {
  color: rgba(255,255,255,0.5);
  font-size: 1rem;
  max-width: 520px;
  margin: 0 auto;
  line-height: 1.8;
}

/* Service Cards */
.services__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 5rem;
  align-items: start;
}

.service-card {
  position: relative;
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 20px;
  padding: 2.2rem;
  transition: transform 0.3s ease, border-color 0.3s, box-shadow 0.3s;
}

.service-card:hover {
  transform: translateY(-4px);
}

.service-card--featured {
  background: linear-gradient(160deg, rgba(29, 84, 108, 0.2), rgba(12, 43, 78, 0.3));
  border-color: rgba(100, 184, 220, 0.3);
  box-shadow: 0 0 60px rgba(29, 84, 108, 0.2);
}

.service-card--featured:hover {
  box-shadow: 0 20px 80px rgba(29, 84, 108, 0.35);
}

.service-card__badge {
  position: absolute;
  top: -1px;
  right: 1.5rem;
  background: linear-gradient(135deg, #1a3d64, #1d546c);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 0.3rem 0.85rem;
  border-radius: 0 0 8px 8px;
}

.service-card__icon {
  font-size: 2.2rem;
  margin-bottom: 1.2rem;
  filter: drop-shadow(0 0 10px rgba(100, 184, 220, 0.2));
}

.service-card__title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.25rem;
  color: #fff;
  margin: 0 0 0.75rem;
  font-weight: 700;
}

.service-card__desc {
  color: rgba(255,255,255,0.5);
  font-size: 0.88rem;
  line-height: 1.7;
  margin: 0 0 1.5rem;
}

.service-card__list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.service-card__list li {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  color: rgba(255,255,255,0.65);
  font-size: 0.87rem;
}

.service-card__check {
  color: #64b8dc;
  font-weight: 700;
  flex-shrink: 0;
  margin-top: 1px;
}

/* Why Me */
.services__why {
  margin-bottom: 5rem;
}

.services__why-header {
  text-align: center;
  margin-bottom: 3rem;
}

.services__why-title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.8rem;
  color: #fff;
  font-weight: 700;
  margin: 0;
}

.services__why-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.2rem;
}

.reason-item {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1.8rem;
  background: rgba(255,255,255,0.02);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 16px;
  transition: border-color 0.3s, transform 0.3s;
}

.reason-item:hover {
  border-color: rgba(100, 184, 220, 0.2);
  transform: translateY(-3px);
}

.reason-item__icon {
  font-size: 1.8rem;
}

.reason-item__title {
  color: #fff;
  font-size: 0.95rem;
  font-weight: 700;
  margin: 0;
}

.reason-item__desc {
  color: rgba(255,255,255,0.45);
  font-size: 0.84rem;
  line-height: 1.7;
  margin: 0;
}

/* CTA Banner */
.services__cta {
  background: linear-gradient(135deg, rgba(26, 61, 100, 0.6), rgba(29, 84, 108, 0.5));
  border: 1px solid rgba(100, 184, 220, 0.2);
  border-radius: 24px;
  padding: 3.5rem 4rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  backdrop-filter: blur(10px);
}

.services__cta-title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(1.4rem, 3vw, 2rem);
  color: #fff;
  margin: 0 0 0.5rem;
  font-weight: 700;
}

.services__cta-desc {
  color: rgba(255,255,255,0.55);
  font-size: 0.95rem;
  margin: 0;
}

.services__cta-btn {
  display: inline-block;
  padding: 1rem 2.5rem;
  background: linear-gradient(135deg, #1a3d64, #1d546c);
  color: #fff;
  text-decoration: none;
  border-radius: 10px;
  font-weight: 700;
  font-size: 0.95rem;
  white-space: nowrap;
  transition: all 0.3s;
  border: 1px solid rgba(100, 184, 220, 0.3);
  flex-shrink: 0;
}

.services__cta-btn:hover {
  background: linear-gradient(135deg, #1d546c, #2a6e8a);
  transform: translateY(-2px);
  box-shadow: 0 15px 40px rgba(29, 84, 108, 0.4);
}

@media (max-width: 1024px) {
  .services__grid { grid-template-columns: 1fr; max-width: 480px; margin: 0 auto 5rem; }
  .services__why-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 768px) {
  .services__cta { flex-direction: column; text-align: center; padding: 2.5rem; }
  .services__why-grid { grid-template-columns: 1fr; }
}
</style>