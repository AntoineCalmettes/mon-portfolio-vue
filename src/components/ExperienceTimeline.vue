<template>
  <div ref="root" class="tl" :style="{ '--fill': fill }">
    <div class="rail" aria-hidden="true"><div class="rail-fill"></div></div>
    <ol>
      <li
        v-for="(job, i) in jobs"
        :key="job.start"
        :ref="(el) => (items[i] = el)"
        class="job"
        :class="{ seen: seen[i], now: job.current }"
      >
        <span class="dot" aria-hidden="true"></span>
        <article class="card" @pointermove="glowAt" @pointerleave="glowOff">
          <header>
            <p class="when">
              <time>{{ job.start }}</time> to <time>{{ job.end }}</time>
              <span class="len">{{ job.length }}</span>
            </p>
            <h3>{{ job.title }}</h3>
            <p class="ctx">{{ job.context }}</p>
          </header>
          <p class="summary">{{ job.summary }}</p>
          <ul class="wins">
            <li v-for="win in job.wins" :key="win">{{ win }}</li>
          </ul>
          <ul class="stack" aria-label="Stack">
            <li v-for="tech in job.stack" :key="tech">{{ tech }}</li>
          </ul>
        </article>
      </li>
    </ol>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const jobs = [
  {
    start: '2026',
    end: 'now',
    length: 'Current',
    current: true,
    title: 'Full Stack Developer, remote',
    context: 'Production TypeScript platforms, AI-assisted delivery',
    summary:
      'I own features from the database schema to the interface on several production platforms at once, and I built the AI agents that run my daily workflow.',
    wins: [
      'Node.js and Bun APIs with typed contracts, React and Next.js interfaces, PostgreSQL with transactions and locking where money is involved',
      'Payments, browser extensions and third-party API integrations shipped to production',
      'Claude Code agents wired to Linear, Slack and GitHub through MCP, with every irreversible step kept human',
    ],
    stack: ['TypeScript', 'Node.js', 'React', 'Next.js', 'PostgreSQL', 'Prisma', 'Playwright', 'Claude Code', 'MCP'],
  },
  {
    start: 'Apr 2025',
    end: '2026',
    length: 'Permanent, on site',
    title: 'Full Stack Developer',
    context: 'Logistics, Marseille',
    summary:
      'Business applications that run day-to-day logistics operations, where a slow screen or a wrong figure stops real work.',
    wins: [
      'Symfony back end and Vue.js interfaces for operational tools used every day',
      'Data models and APIs designed for reliability under daily operational load',
      'AI tooling brought into the development workflow to ship faster without lowering the review bar',
    ],
    stack: ['Symfony', 'PHP 8', 'Vue.js', 'Doctrine', 'MySQL', 'REST APIs'],
  },
  {
    start: 'Dec 2023',
    end: 'Sep 2025',
    length: '1 yr 10 mos',
    title: 'Full Stack Developer',
    context: 'Laboratory, Aix-en-Provence',
    summary:
      'Designed, built and maintained the laboratory’s web applications, from feature definition with the product team to production.',
    wins: [
      'Symfony back end with React.js and Twig interfaces',
      'External API integrations and performance work for a fast, smooth experience',
      'Unit and functional test suites that made every release safe to ship',
    ],
    stack: ['Symfony', 'React.js', 'Twig', 'PHPUnit', 'REST APIs'],
  },
  {
    start: 'Oct 2021',
    end: 'Jan 2022',
    length: '4 mos',
    title: 'Full Stack Developer',
    context: 'IT services, Marseille',
    summary:
      'Custom web applications for client companies: needs analysis, technical proposal, then delivery.',
    wins: [
      'Lumen and Laravel back ends with React.js front ends',
      'Code optimized for performance, security and long-term maintainability',
    ],
    stack: ['Laravel', 'Lumen', 'PHP', 'React.js', 'jQuery'],
  },
  {
    start: 'Jul 2019',
    end: 'Sep 2023',
    length: '4 yrs 3 mos',
    title: 'Full Stack Developer',
    context: 'Web platforms',
    summary:
      'Four years building and growing several full stack applications, with a strong focus on RESTful APIs and PHP.',
    wins: [
      'Technical design, software architecture and project documentation',
      'Third-party integrations, performance tuning and the hard bugs nobody else could close',
      'Version control and deployment practices set up for the team',
    ],
    stack: ['PHP', 'Symfony', 'REST APIs', 'MySQL', 'Git', 'CI/CD'],
  },
]

const root = ref(null)
const items = []
const seen = ref(jobs.map(() => false))
const fill = ref(0)
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
let observer
let frame = 0

// The rail fills as the reader scrolls through the timeline
function measure() {
  frame = 0
  const r = root.value.getBoundingClientRect()
  const mid = window.innerHeight * 0.6
  fill.value = Math.min(1, Math.max(0, (mid - r.top) / r.height))
}
function onScroll() {
  if (!frame) frame = requestAnimationFrame(measure)
}

function glowAt(e) {
  const el = e.currentTarget
  const r = el.getBoundingClientRect()
  el.style.setProperty('--gx', `${e.clientX - r.left}px`)
  el.style.setProperty('--gy', `${e.clientY - r.top}px`)
  el.classList.add('lit')
}
function glowOff(e) {
  e.currentTarget.classList.remove('lit')
}

onMounted(() => {
  if (reduceMotion || !('IntersectionObserver' in window)) {
    seen.value = jobs.map(() => true)
    fill.value = 1
    return
  }
  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue
        seen.value[items.indexOf(entry.target)] = true
        observer.unobserve(entry.target)
      }
    },
    { rootMargin: '0px 0px -12% 0px' },
  )
  items.forEach((el) => observer.observe(el))
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll)
  measure()
})
onBeforeUnmount(() => {
  observer?.disconnect()
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
  cancelAnimationFrame(frame)
})
</script>

<style scoped>
.tl { --fill: 0; position: relative; max-width: 70ch; }
.tl ol { list-style: none; margin: 0; padding: 0; display: grid; gap: 1.5rem; }

/* Rail behind the dots, filled in amber with scroll progress */
.rail {
  position: absolute;
  left: 7px;
  top: 0.6rem;
  bottom: 0.6rem;
  width: 2px;
  background: var(--line);
  border-radius: 2px;
  overflow: hidden;
}
.rail-fill {
  height: 100%;
  background: linear-gradient(var(--amber), var(--pine));
  transform-origin: top;
  transform: scaleY(var(--fill));
}

.job { position: relative; padding-left: 2.5rem; }
.dot {
  position: absolute;
  left: 0;
  top: 1.6rem;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--paper);
  border: 3px solid var(--pine);
  transition: transform 0.4s cubic-bezier(0.3, 1.6, 0.5, 1), background 0.4s;
  transform: scale(0.4);
}
.job.seen .dot { transform: scale(1); background: var(--pine); }
.job.now .dot { background: var(--amber); border-color: var(--amber); }
.job.now.seen .dot::after {
  content: '';
  position: absolute;
  inset: -3px;
  border-radius: 50%;
  border: 2px solid var(--amber);
  animation: ping 2s ease-out infinite;
}
@keyframes ping { from { transform: scale(1); opacity: 0.9; } to { transform: scale(2.6); opacity: 0; } }

/* Cards slide in from the rail and light up under the pointer */
.card {
  --gx: 50%;
  --gy: 0px;
  position: relative;
  overflow: hidden;
  isolation: isolate;
  padding: 1.4rem 1.6rem 1.5rem;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 20px;
  opacity: 0;
  transform: translateX(-18px);
  transition: opacity 0.6s ease, transform 0.6s cubic-bezier(0.2, 0.7, 0.2, 1), border-color 0.3s, box-shadow 0.3s;
}
.job.seen .card { opacity: 1; transform: none; }
.card::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background: radial-gradient(360px circle at var(--gx) var(--gy), color-mix(in srgb, var(--amber) 16%, transparent), transparent 70%);
  opacity: 0;
  transition: opacity 0.3s;
}
.card.lit::before { opacity: 1; }
.card:hover { border-color: color-mix(in srgb, var(--pine) 45%, var(--line)); box-shadow: 0 24px 50px -30px rgba(13, 23, 20, 0.45); }
.job.now .card { border-color: color-mix(in srgb, var(--amber) 55%, var(--line)); }

.when { margin: 0; display: flex; flex-wrap: wrap; align-items: center; gap: 0.3rem 0.6rem; color: var(--pine); font-weight: 600; font-size: 0.92rem; }
.len {
  font-weight: 500;
  font-size: 0.8rem;
  color: var(--muted);
  padding: 0.1rem 0.55rem;
  border: 1px solid var(--line);
  border-radius: 999px;
}
.job.now .len { color: #1A1206; background: var(--amber); border-color: var(--amber); }
h3 { font-size: 1.3rem; margin: 0.35rem 0 0.1rem; letter-spacing: -0.01em; }
.ctx { margin: 0; color: var(--muted); font-size: 0.95rem; }
.summary { margin: 1rem 0 0.7rem; font-weight: 500; }
.wins { margin: 0; padding: 0; list-style: none; display: grid; gap: 0.45rem; color: var(--muted); font-size: 0.96rem; }
.wins li { position: relative; padding-left: 1.2rem; }
.wins li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.62em;
  width: 0.5rem;
  height: 2px;
  background: var(--amber);
}
.stack { list-style: none; margin: 1.1rem 0 0; padding: 0; display: flex; flex-wrap: wrap; gap: 0.35rem; }
.stack li {
  font-family: var(--font-code);
  font-size: 0.78rem;
  padding: 0.2rem 0.55rem;
  border-radius: 6px;
  background: color-mix(in srgb, var(--pine) 10%, transparent);
  color: var(--pine);
}

@media (prefers-reduced-motion: reduce) {
  .card, .dot { transition: none; opacity: 1; transform: none; }
  .job.now.seen .dot::after { animation: none; }
  .card::before { display: none; }
}
@media (max-width: 600px) {
  .job { padding-left: 1.9rem; }
  .card { padding: 1.2rem 1.1rem 1.3rem; }
}
</style>
