<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="contact-card">
        <h2>Свяжитесь со мной</h2>
        <p>Ступников Арсений — веб-разработчик. Открыт для новых проектов и интересных идей.</p>
        <a href="https://t.me/senyer7" class="btn btn-white">@senyer7</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: 120px 0;
}

.contact-card {
  background: var(--white);
  color: var(--black);
  border-radius: var(--radius);
  padding: 80px 48px;
  text-align: center;
}

.contact-card h2 {
  font-size: clamp(1.8rem, 4vw, 2.5rem);
  letter-spacing: -0.02em;
  margin-bottom: 16px;
}

.contact-card p {
  font-size: 1rem;
  color: #555;
  max-width: 440px;
  margin: 0 auto 40px;
  line-height: 1.6;
}

.btn-white {
  display: inline-flex;
  align-items: center;
  padding: 14px 32px;
  border-radius: var(--radius);
  font-family: var(--font-body);
  font-size: 0.9rem;
  font-weight: 500;
  background: var(--black);
  color: var(--white);
  transition: opacity 0.3s;
}

.btn-white:hover {
  opacity: 0.8;
}
</style>
