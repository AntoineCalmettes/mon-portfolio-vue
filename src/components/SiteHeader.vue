<template>
  <header class="site-header">
    <div class="wrap bar">
      <a class="brand" href="#top">Antoine Calmettes</a>
      <nav aria-label="Main">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#work">Work</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>
</template>

<script setup>
defineProps({ page: String })
</script>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: color-mix(in srgb, var(--paper) 88%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--line);
}
.bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  min-height: 4rem;
}
.brand {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.1rem;
  color: var(--ink);
  text-decoration: none;
}
nav { display: flex; gap: clamp(0.9rem, 3vw, 2rem); }
nav a {
  color: var(--muted);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
}
nav a:hover { color: var(--ink); }

@media (max-width: 560px) {
  .brand { font-size: 1rem; }
  nav a:first-child { display: none; }
}
</style>
