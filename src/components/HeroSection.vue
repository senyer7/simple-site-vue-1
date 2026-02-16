<template>
  <section class="hero">
    <div class="container">
      <p class="hero-label">Ступников Арсений (@senyer7)</p>
      <h1 class="hero-title">Самый простой<br />сайт для<br />портфолио</h1>
      <p class="hero-desc">
        Минимализм. Чистота. Ничего лишнего. Просто работает.
      </p>
      <div class="hero-actions">
        <a href="#projects" class="btn btn-primary">Смотреть работы</a>
        <a href="#contact" class="btn btn-outline">Связаться</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: 80px;
}

.hero-label {
  font-size: 0.85rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: var(--gray);
  margin-bottom: 24px;
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin-bottom: 24px;
}

.hero-desc {
  font-size: 1.1rem;
  color: var(--gray);
  max-width: 420px;
  margin-bottom: 48px;
}

.hero-actions {
  display: flex;
  gap: 16px;
}

.btn {
  display: inline-flex;
  align-items: center;
  padding: 14px 32px;
  border-radius: var(--radius);
  font-family: var(--font-body);
  font-size: 0.9rem;
  font-weight: 500;
  transition: opacity 0.3s;
  cursor: pointer;
}

.btn:hover {
  opacity: 0.8;
}

.btn-primary {
  background: var(--white);
  color: var(--black);
}

.btn-outline {
  border: 1px solid var(--white);
  color: var(--white);
}
</style>
