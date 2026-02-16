<template>
  <footer class="footer">
    <div class="container footer-inner">
      <span class="footer-copy">&copy; 2026 Ступников Арсений</span>
      <div class="footer-links">
        <a href="https://t.me/senyer7">@senyer7</a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 40px 0;
  border-top: 1px solid rgba(245, 245, 245, 0.1);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-copy {
  font-size: 0.85rem;
  color: var(--gray);
}

.footer-links {
  display: flex;
  gap: 24px;
}

.footer-links a {
  font-size: 0.85rem;
  color: var(--gray);
  transition: color 0.3s;
}

.footer-links a:hover {
  color: var(--white);
}
</style>
