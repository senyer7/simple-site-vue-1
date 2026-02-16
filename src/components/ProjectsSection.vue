<template>
  <section id="projects" class="projects">
    <div class="container">
      <h2 class="section-title">Проекты</h2>
      <div class="projects-grid">
        <div
          class="project-card"
          v-for="project in projects"
          :key="project.title"
        >
          <div class="project-header">
            <span class="project-tag">{{ project.tag }}</span>
            <span class="project-year">{{ project.year }}</span>
          </div>
          <h3>{{ project.title }}</h3>
          <p>{{ project.desc }}</p>
          <div class="project-stack">
            <span v-for="tech in project.stack" :key="tech">{{ tech }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    tag: "Веб-приложение",
    year: "2026",
    title: "Task Flow",
    desc: "Минималистичный таск-менеджер с drag & drop, фильтрацией и тёмной темой.",
    stack: ["Vue", "Pinia", "Firebase"],
  },
  {
    tag: "Лендинг",
    year: "2026",
    title: "Archviz Studio",
    desc: "Сайт-портфолио для студии архитектурной визуализации.",
    stack: ["Nuxt", "GSAP", "Prismic"],
  },
  {
    tag: "E-commerce",
    year: "2025",
    title: "Mono Store",
    desc: "Интернет-магазин одежды с корзиной, избранным и интеграцией оплаты.",
    stack: ["React", "Node.js", "Stripe"],
  },
];
</script>

<style scoped>
.projects {
  padding: 120px 0;
}

.section-title {
  font-size: clamp(1.8rem, 4vw, 2.5rem);
  letter-spacing: -0.02em;
  margin-bottom: 64px;
}

.projects-grid {
  display: grid;
  gap: 20px;
}

.project-card {
  border: 1px solid var(--white);
  border-radius: var(--radius);
  padding: 40px;
  transition: background 0.3s;
}

.project-card:hover {
  background: rgba(245, 245, 245, 0.05);
}

.project-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.project-tag {
  font-size: 0.8rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--gray);
}

.project-year {
  font-family: var(--font-heading);
  font-size: 0.8rem;
  color: var(--gray);
}

.project-card h3 {
  font-size: 1.5rem;
  margin-bottom: 12px;
  letter-spacing: -0.02em;
}

.project-card p {
  font-size: 0.95rem;
  color: var(--gray);
  max-width: 520px;
  margin-bottom: 24px;
  line-height: 1.5;
}

.project-stack {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.project-stack span {
  font-size: 0.8rem;
  padding: 6px 16px;
  border: 1px solid rgba(245, 245, 245, 0.3);
  border-radius: 100px;
  color: var(--gray);
}
</style>
