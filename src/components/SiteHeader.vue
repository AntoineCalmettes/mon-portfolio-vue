<template>
  <header class="site-header">
    <div class="wrap bar">
      <a class="brand" href="#top">Antoine Calmettes</a>
      <nav aria-label="Main">
        <a href="#about">About</a>
        <a href="#ai">AI</a>
        <a href="#experience">Experience</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
    <div class="progress" :style="{ transform: `scaleX(${progress})` }" aria-hidden="true"></div>
  </header>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

defineProps({ page: String })

// Reading progress, drawn along the bottom edge of the header
const progress = ref(0)
let frame = 0
function measure() {
  frame = 0
  const max = document.documentElement.scrollHeight - window.innerHeight
  progress.value = max > 0 ? Math.min(1, window.scrollY / max) : 0
}
const onScroll = () => { if (!frame) frame = requestAnimationFrame(measure) }
onMounted(() => {
  measure()
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll)
})
onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})
</script>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(13, 23, 20, 0.94);
  backdrop-filter: blur(12px) saturate(1.4);
  border-bottom: 1px solid rgba(238, 243, 240, 0.1);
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
  color: #EEF3F0;
  text-decoration: none;
}
nav { display: flex; gap: clamp(0.9rem, 3vw, 2rem); }
nav a {
  color: #A3B4AC;
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
}
nav a:hover { color: #EEF3F0; }
nav a:focus-visible, .brand:focus-visible { outline-color: var(--amber); }
.progress {
  position: absolute;
  left: 0;
  right: 0;
  bottom: -1px;
  height: 2px;
  background: var(--amber);
  transform-origin: left;
}

@media (max-width: 560px) {
  .bar { flex-direction: column; align-items: flex-start; gap: 0.25rem; padding-top: 0.6rem; padding-bottom: 0.6rem; }
  nav { gap: 1.1rem; }
}
</style>
