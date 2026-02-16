<template>
  <section id="skills" class="skills">
    <div class="container">
      <h2 class="section-title">Навыки</h2>
      <div class="skills-grid">
        <div class="skill-card" v-for="skill in skills" :key="skill.title">
          <span class="skill-icon">{{ skill.icon }}</span>
          <h3>{{ skill.title }}</h3>
          <p>{{ skill.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skills = [
  { icon: '01', title: 'Frontend', desc: 'Vue, React, TypeScript, адаптивная вёрстка и анимации' },
  { icon: '02', title: 'Backend', desc: 'Node.js, Express, REST API, базы данных' },
  { icon: '03', title: 'Дизайн', desc: 'Figma, UI/UX, типографика, сетки и композиция' },
  { icon: '04', title: 'DevOps', desc: 'Git, Docker, CI/CD, деплой и мониторинг' },
]
</script>

<style scoped>
.skills {
  padding: 120px 0;
}

.section-title {
  font-size: clamp(1.8rem, 4vw, 2.5rem);
  letter-spacing: -0.02em;
  margin-bottom: 64px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.skill-card {
  border: 1px solid var(--white);
  border-radius: var(--radius);
  padding: 32px;
  transition: background 0.3s;
}

.skill-card:hover {
  background: rgba(245, 245, 245, 0.05);
}

.skill-icon {
  font-family: var(--font-heading);
  font-size: 0.85rem;
  color: var(--gray);
  display: block;
  margin-bottom: 20px;
}

.skill-card h3 {
  font-size: 1.15rem;
  margin-bottom: 12px;
}

.skill-card p {
  font-size: 0.9rem;
  color: var(--gray);
  line-height: 1.5;
}
</style>
