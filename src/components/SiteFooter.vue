<template>
  <footer class="site-footer">
    <div class="wrap foot">
      <p>
        Antoine Calmettes, Full Stack Developer<br />
        Sole proprietor, SIRET 340 414 101 00030, France
      </p>
      <p class="links">
        <a href="#sms-policy">SMS terms &amp; privacy policy</a>
        <a href="https://github.com/AntoineCalmettes" target="_blank" rel="noopener">GitHub</a>
        <a href="https://www.linkedin.com/in/antoine-calmettes/" target="_blank" rel="noopener">LinkedIn</a>
      </p>
    </div>
  </footer>
</template>

<style scoped>
.site-footer {
  border-top: 1px solid var(--line);
  margin-top: 4rem;
  padding: 2rem 0 2.5rem;
  color: var(--muted);
  font-size: 0.9rem;
}
.foot {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 1rem 2rem;
}
.foot p { margin: 0; }
.links { display: flex; flex-wrap: wrap; gap: 0.5rem 1.5rem; }
.links a { color: var(--muted); }
.links a:hover { color: var(--ink); }
</style>
