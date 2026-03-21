<template>
  <section id="contact" class="contact">
    <div class="contact__bg">
      <div class="contact__bg-orb contact__bg-orb--1"></div>
    </div>

    <div class="contact__inner">
      <div class="contact__header">
        <span class="contact__eyebrow">Contact</span>
        <h2 class="contact__title">Let's Connect</h2>
        <p class="contact__subtitle">
          Have a project in mind or just want to say hi? My inbox is always open.
        </p>
      </div>

      <div class="contact__links">
        <a
          v-for="link in contacts"
          :key="link.label"
          :href="link.url"
          target="_blank"
          class="contact-link"
        >
          <span class="contact-link__icon">{{ link.icon }}</span>
          <span class="contact-link__label">{{ link.label }}</span>
          <svg class="contact-link__arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M7 17L17 7M17 7H7M17 7v10"/>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const contacts = [
  {
    label: "Email",
    url: "https://mail.google.com/mail/?view=cm&fs=1&to=ernestgloriusdeo@gmail.com",
    icon: "📧",
  },
  {
    label: "GitHub",
    url: "https://github.com/ErnestGDeo",
    icon: "💻",
  },
  {
    label: "LinkedIn",
    url: "https://www.linkedin.com/in/ernest-glorius-deo-8917b3286/",
    icon: "🔗",
  },
];
</script>

<style scoped>
.contact {
  position: relative;
  padding: 8rem 2rem;
  background: #080f1c;
  overflow: hidden;
}

.contact__bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.contact__bg-orb--1 {
  position: absolute;
  width: 500px;
  height: 500px;
  border-radius: 50%;
  background: rgba(29, 84, 108, 0.1);
  filter: blur(100px);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.contact__inner {
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
  text-align: center;
}

.contact__header {
  margin-bottom: 4rem;
}

.contact__eyebrow {
  display: inline-block;
  color: #64b8dc;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.contact__title {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: clamp(2.5rem, 5vw, 3.5rem);
  color: #fff;
  margin: 0 0 1rem;
  font-weight: 700;
}

.contact__subtitle {
  color: rgba(255,255,255,0.5);
  font-size: 1.05rem;
  max-width: 420px;
  margin: 0 auto;
  line-height: 1.7;
}

.contact__links {
  display: flex;
  justify-content: center;
  gap: 1.2rem;
  flex-wrap: wrap;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1.1rem 2rem;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.09);
  border-radius: 14px;
  text-decoration: none;
  color: rgba(255,255,255,0.75);
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.contact-link::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(29, 84, 108, 0.3), rgba(100, 184, 220, 0.1));
  opacity: 0;
  transition: opacity 0.3s;
}

.contact-link:hover {
  border-color: rgba(100, 184, 220, 0.35);
  color: #fff;
  transform: translateY(-3px);
  box-shadow: 0 12px 35px rgba(0,0,0,0.3);
}

.contact-link:hover::before {
  opacity: 1;
}

.contact-link__icon {
  font-size: 1.2rem;
  position: relative;
  z-index: 1;
}

.contact-link__label {
  position: relative;
  z-index: 1;
}

.contact-link__arrow {
  width: 16px;
  height: 16px;
  opacity: 0;
  transform: translate(-4px, 4px);
  transition: all 0.3s;
  position: relative;
  z-index: 1;
}

.contact-link:hover .contact-link__arrow {
  opacity: 0.7;
  transform: translate(0, 0);
}

@media (max-width: 480px) {
  .contact__links { flex-direction: column; align-items: center; }
  .contact-link { width: 100%; max-width: 280px; justify-content: center; }
}
</style>