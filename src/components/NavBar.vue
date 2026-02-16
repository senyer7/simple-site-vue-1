<template>
  <nav class="navbar">
    <div class="container navbar-inner">
      <a href="#" class="logo">Арсений</a>
      <div class="nav-links">
        <a href="#skills">Навыки</a>
        <a href="#projects">Проекты</a>
        <a href="#contact">Контакт</a>
      </div>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 20px 0;
  background: var(--black);
  border-bottom: 1px solid rgba(245, 245, 245, 0.1);
}

.navbar-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: var(--font-heading);
  font-size: 1.2rem;
  font-weight: 600;
  letter-spacing: -0.02em;
}

.nav-links {
  display: flex;
  gap: 32px;
}

.nav-links a {
  font-size: 0.9rem;
  font-weight: 500;
  opacity: 0.7;
  transition: opacity 0.3s;
}

.nav-links a:hover {
  opacity: 1;
}
</style>
