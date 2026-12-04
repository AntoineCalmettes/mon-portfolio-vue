<template>
  <div id="top">
    <!-- Hero: the one dark, loud moment of the page -->
    <section class="hero night" aria-labelledby="hero-title">
      <div class="wrap hero-grid">
        <div class="intro">
          <p class="where">
            <img class="avatar" src="/antoine.webp" alt="" width="64" height="64" />
            <span>Marseille, France<br /><span class="dim">Full Stack Developer since 2019</span></span>
          </p>
          <h1 id="hero-title" aria-label="Antoine Calmettes">
            <span v-for="(word, w) in ['Antoine', 'Calmettes']" :key="word" class="word" aria-hidden="true"><span
              v-for="(ch, i) in word"
              :key="i"
              class="ch"
              :style="{ animationDelay: `${(w * 7 + i) * 45}ms` }"
            >{{ ch }}</span></span>
          </h1>
          <p class="lead">
            I ship production TypeScript and PHP systems end to end, and I run my day with
            AI agents I built myself.
          </p>
          <div class="actions">
            <a class="btn primary" href="#contact">Work with me</a>
            <a class="btn ghost" href="https://github.com/AntoineCalmettes" target="_blank" rel="noopener">GitHub</a>
            <a class="btn ghost" href="https://www.linkedin.com/in/antoine-calmettes/" target="_blank" rel="noopener">LinkedIn</a>
          </div>
        </div>

        <div class="stage">
          <ApiConsole class="stage-console" />
        </div>
      </div>

      <div class="wrap">
        <ul class="facts" aria-label="Key facts">
          <li><strong>7 yrs</strong><span>building web applications, database to interface</span></li>
          <li><strong>4</strong><span>production codebases maintained in parallel</span></li>
          <li><strong>Daily</strong><span>AI agents in my workflow, built and tuned by me</span></li>
        </ul>
      </div>
    </section>

    <section id="about" class="section wrap" aria-labelledby="about-title">
      <div class="about-head">
        <h2 id="about-title">About</h2>
        <img class="portrait" src="/antoine.webp" alt="Portrait of Antoine Calmettes" width="640" height="640" loading="lazy" />
      </div>
      <div class="body">
        <p class="big">
          I have built web applications since 2019, first with Symfony and PHP, then across the whole
          JavaScript and TypeScript stack.
        </p>
        <p>
          Node.js APIs, React, Vue.js and Angular interfaces, PostgreSQL and the CI that keeps them
          honest. I work on production systems where a wrong number has a real cost, and that shaped
          how I build: guarantees in the database, tests against a real database, and code a reviewer
          can verify line by line.
        </p>
        <p class="edu">Trained at École Centrale de Marseille.</p>
      </div>
    </section>

    <section id="ai" class="night band" aria-labelledby="ai-title">
      <div class="wrap section flush">
        <h2 id="ai-title">AI engineering</h2>
        <div class="body wide">
          <p class="big">
            I use AI as an engineering tool, with the same rigor as the rest of the stack.
            The agent does the legwork; I keep the judgment, the review and the final say.
          </p>
          <div class="ai-grid">
            <article v-for="item in aiWork" :key="item.title" class="ai-item">
              <h3>{{ item.title }}</h3>
              <p>{{ item.text }}</p>
            </article>
          </div>
        </div>
      </div>
    </section>

    <section id="experience" class="section wrap" aria-labelledby="experience-title">
      <h2 id="experience-title">Experience</h2>
      <ol class="timeline">
        <li v-for="job in experience" :key="job.when">
          <p class="when">{{ job.when }}</p>
          <h3>{{ job.title }}</h3>
          <p class="what">{{ job.text }}</p>
        </li>
      </ol>
    </section>

    <section id="skills" class="section wrap" aria-labelledby="skills-title">
      <h2 id="skills-title">Skills</h2>
      <div class="skills">
        <div v-for="group in skills" :key="group.title" class="group">
          <h3>{{ group.title }}</h3>
          <ul class="chips">
            <li v-for="item in group.items" :key="item">{{ item }}</li>
          </ul>
        </div>
      </div>
    </section>

    <section id="contact" class="wrap" aria-labelledby="contact-title">
      <div class="cta night">
        <h2 id="contact-title">Have a product to build or an API to fix?</h2>
        <p class="cta-lead">Tell me about it. I reply within a day.</p>
        <div class="email-row">
          <a class="email" href="mailto:antoine.calmettes.pro@gmail.com">antoine.calmettes.pro@gmail.com</a>
          <button type="button" class="copy" @click="copyEmail">{{ copied ? 'Copied' : 'Copy email' }}</button>
          <span class="sr-only" aria-live="polite">{{ copied ? 'Email address copied' : '' }}</span>
        </div>
        <dl class="channels">
          <div><dt>Phone</dt><dd><a href="tel:+33617180998">+33 6 17 18 09 98</a></dd></div>
          <div><dt>LinkedIn</dt><dd><a href="https://www.linkedin.com/in/antoine-calmettes/" target="_blank" rel="noopener">antoine-calmettes</a></dd></div>
          <div><dt>GitHub</dt><dd><a href="https://github.com/AntoineCalmettes" target="_blank" rel="noopener">AntoineCalmettes</a></dd></div>
        </dl>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ApiConsole from './ApiConsole.vue'

const copied = ref(false)
async function copyEmail() {
  try {
    await navigator.clipboard.writeText('antoine.calmettes.pro@gmail.com')
    copied.value = true
    setTimeout(() => { copied.value = false }, 2000)
  } catch {
    window.location.href = 'mailto:antoine.calmettes.pro@gmail.com'
  }
}

const aiWork = [
  {
    title: 'Agents that run the routine',
    text: 'Custom Claude Code skills read Slack and Linear each morning, build the day plan, shepherd pull requests through CI and review, and write the end-of-day report.',
  },
  {
    title: 'Tools wired through MCP',
    text: 'Agents work directly in Linear, Slack, GitHub, Vercel and a shared team knowledge base, with explicit rules on what they may write and what stays human.',
  },
  {
    title: 'Human in the loop by design',
    text: 'Automation prepares, a governed rules engine checks, a person decides. I design workflows where the irreversible step always stays human.',
  },
  {
    title: 'Guardrails, not vibes',
    text: 'Secret scanning before every push, CI that labels each failing test as a known flake or a new failure, and review on every change an agent writes.',
  },
]

const experience = [
  {
    when: '2026 to now',
    title: 'Full Stack Developer, remote',
    text: 'Production TypeScript platforms: Node.js APIs, React and Next.js interfaces, PostgreSQL, browser extensions, payments, with AI agents built into the delivery.',
  },
  {
    when: '2019 to 2026',
    title: 'Full Stack Developer',
    text: 'REST APIs with Symfony and Laravel, Node.js microservices, Vue.js, React and Angular front ends for companies across many industries.',
  },
]

const skills = [
  { title: 'Languages', items: ['TypeScript', 'JavaScript', 'PHP 8', 'SQL'] },
  {
    title: 'Back end',
    items: ['Node.js', 'Express', 'Bun', 'Elysia', 'Symfony', 'Doctrine', 'Laravel', 'REST', 'OpenAPI', 'Zod', 'Stripe'],
  },
  { title: 'Data', items: ['PostgreSQL', 'MySQL', 'Oracle', 'MongoDB', 'Redis', 'Prisma', 'Transactions and locking'] },
  {
    title: 'Front end',
    items: ['React', 'Next.js', 'Vue.js', 'Angular', 'Tailwind CSS', 'Radix UI', 'Chrome extensions', 'Electron'],
  },
  {
    title: 'AI',
    items: ['Claude Code', 'Custom agent skills', 'Subagents', 'MCP', 'Anthropic API', 'OpenAI API', 'AWS Bedrock', 'Human in the loop'],
  },
  {
    title: 'Quality and delivery',
    items: ['Vitest', 'PHPUnit', 'Playwright', 'GitHub Actions', 'Docker', 'Vercel', 'Railway', 'AWS', 'gitleaks'],
  },
]
</script>

<style scoped>
/* Dark surfaces keep the same colors in light and dark mode */
.night {
  --n-bg: #0D1714;
  --n-ink: #EEF3F0;
  --n-muted: #A3B4AC;
  --n-line: rgba(238, 243, 240, 0.12);
  background: var(--n-bg);
  color: var(--n-ink);
}

/* Hero */
.hero {
  position: relative;
  overflow: hidden;
  padding-top: clamp(3rem, 7vw, 5.5rem);
  isolation: isolate;
}
/* Faint engineering grid with a warm light behind the portrait */
.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background:
    radial-gradient(50rem 32rem at 78% 30%, rgba(226, 163, 58, 0.16), transparent 60%),
    radial-gradient(40rem 30rem at 0% 100%, rgba(29, 88, 69, 0.45), transparent 60%),
    linear-gradient(var(--n-line) 1px, transparent 1px) 0 0 / 56px 56px,
    linear-gradient(90deg, var(--n-line) 1px, transparent 1px) 0 0 / 56px 56px;
  mask-image: linear-gradient(to bottom, #000 55%, transparent 100%);
}
.hero-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: clamp(2rem, 5vw, 4rem);
  align-items: center;
}
.where {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin: 0 0 1.75rem;
  font-size: 0.95rem;
  line-height: 1.35;
}
.dim { color: var(--n-muted); }
.avatar { width: 64px; height: 64px; border-radius: 50%; object-fit: cover; box-shadow: 0 0 0 2px var(--n-bg), 0 0 0 4px var(--amber); }
h1 {
  font-size: clamp(3rem, 8vw, 6.2rem);
  font-weight: 800;
  letter-spacing: -0.04em;
  line-height: 0.92;
  color: var(--n-ink);
}
.word { display: block; }
/* The name gains weight letter by letter, and each letter reacts to the pointer */
.ch {
  display: inline-block;
  font-variation-settings: 'wght' 800;
  animation: weigh 0.9s cubic-bezier(0.2, 0.7, 0.2, 1) both;
  transition: font-variation-settings 0.5s ease;
}
.ch:hover { font-variation-settings: 'wght' 250; transition-duration: 0.12s; }
@keyframes weigh {
  from { font-variation-settings: 'wght' 200; opacity: 0; transform: translateY(0.12em); }
  to { font-variation-settings: 'wght' 800; opacity: 1; transform: none; }
}
.lead {
  margin: 1.6rem 0 0;
  max-width: 32ch;
  font-size: clamp(1.1rem, 1.8vw, 1.32rem);
  color: var(--n-muted);
}
.actions { display: flex; flex-wrap: wrap; gap: 0.7rem; margin-top: 2.2rem; }
.btn {
  display: inline-flex;
  align-items: center;
  padding: 0.75rem 1.3rem;
  border-radius: 999px;
  font-weight: 600;
  text-decoration: none;
  transition: transform 0.2s ease, background 0.2s, border-color 0.2s, box-shadow 0.2s;
}
.btn:hover { transform: translateY(-2px); }
.btn.primary {
  background: var(--amber);
  color: #1A1206;
  box-shadow: 0 10px 30px -10px rgba(226, 163, 58, 0.7);
}
.btn.primary:hover { box-shadow: 0 14px 36px -10px rgba(226, 163, 58, 0.9); }
.btn.ghost { color: var(--n-ink); border: 1.5px solid rgba(238, 243, 240, 0.25); }
.btn.ghost:hover { border-color: var(--n-ink); }

/* Warm light behind the console */
.stage { position: relative; }
.stage::before {
  content: '';
  position: absolute;
  inset: 10% 5%;
  z-index: -1;
  background: radial-gradient(closest-side, rgba(226, 163, 58, 0.28), transparent);
  filter: blur(30px);
}
.stage-console { box-shadow: 0 40px 80px -24px rgba(0, 0, 0, 0.85); }

.facts {
  list-style: none;
  margin: clamp(3rem, 6vw, 4.5rem) 0 0;
  padding: 2rem 0 clamp(2.5rem, 5vw, 3.5rem);
  border-top: 1px solid var(--n-line);
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem 2.5rem;
}
.facts li { display: grid; gap: 0.25rem; color: var(--n-muted); font-size: 0.95rem; }
.facts strong {
  font-family: var(--font-display);
  font-size: clamp(2rem, 4vw, 2.8rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1;
  color: var(--n-ink);
}

/* Sections: heading in a narrow left column, content on the right */
.section {
  display: grid;
  grid-template-columns: 13rem minmax(0, 1fr);
  gap: 1rem 3rem;
  padding-top: clamp(3.5rem, 7vw, 5.5rem);
  padding-bottom: clamp(3.5rem, 7vw, 5.5rem);
}
.section + .section { border-top: 1px solid var(--line); }
.section h2 { font-size: 1.6rem; font-weight: 700; letter-spacing: -0.01em; }
.body { max-width: 62ch; }
.body.wide { max-width: 76ch; }
.big {
  font-family: var(--font-display);
  font-size: clamp(1.3rem, 2.4vw, 1.7rem);
  font-weight: 500;
  line-height: 1.3;
  letter-spacing: -0.015em;
  margin-top: 0;
}
.edu { color: var(--muted); }
.about-head { display: grid; gap: 1.5rem; align-content: start; }
.portrait {
  width: 100%;
  max-width: 13rem;
  height: auto;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  object-position: 50% 30%;
  border-radius: 22px;
  box-shadow: 0 30px 60px -30px rgba(13, 23, 20, 0.6);
}

/* AI band */
.band .section h2 { color: var(--n-ink); }
.band .big { color: var(--n-ink); }
.ai-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1px;
  margin-top: 2.5rem;
  background: var(--n-line);
  border: 1px solid var(--n-line);
  border-radius: 20px;
  overflow: hidden;
}
.ai-item {
  background: var(--n-bg);
  padding: 1.6rem 1.6rem 1.8rem;
  transition: background 0.3s;
}
.ai-item:hover { background: #12201B; }
.ai-item h3 { font-size: 1.1rem; margin-bottom: 0.5rem; color: var(--amber); }
.ai-item p { margin: 0; color: var(--n-muted); font-size: 0.97rem; }

/* Experience: a real sequence, so a timeline */
.timeline { list-style: none; margin: 0; padding: 0; max-width: 64ch; }
.timeline li {
  position: relative;
  padding: 0 0 2.5rem 2rem;
  border-left: 2px solid var(--line);
}
.timeline li:last-child { padding-bottom: 0; border-left-color: transparent; }
.timeline li::before {
  content: '';
  position: absolute;
  left: -7px;
  top: 0.35rem;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--paper);
  border: 2px solid var(--pine);
}
.timeline li:first-child::before { background: var(--amber); border-color: var(--amber); box-shadow: 0 0 0 5px color-mix(in srgb, var(--amber) 25%, transparent); }
.when { margin: 0 0 0.2rem; color: var(--pine); font-weight: 600; font-size: 0.92rem; }
.timeline h3 { font-size: 1.2rem; margin-bottom: 0.4rem; }
.what { margin: 0; color: var(--muted); }

/* Skills as chips */
.skills {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2rem 2.5rem;
}
.group h3 { font-size: 1rem; font-weight: 700; margin-bottom: 0.8rem; }
.chips { list-style: none; margin: 0; padding: 0; display: flex; flex-wrap: wrap; gap: 0.45rem; }
.chips li {
  padding: 0.35rem 0.8rem;
  border-radius: 999px;
  background: var(--surface);
  border: 1px solid var(--line);
  font-size: 0.9rem;
  transition: border-color 0.2s, color 0.2s, transform 0.2s;
}
.chips li:hover { border-color: var(--pine); color: var(--pine); transform: translateY(-1px); }

/* Contact call to action */
#contact { padding-top: 1rem; }
.cta {
  position: relative;
  overflow: hidden;
  border-radius: 28px;
  padding: clamp(2rem, 6vw, 4rem);
  isolation: isolate;
}
.cta::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background:
    radial-gradient(36rem 22rem at 100% 0%, rgba(226, 163, 58, 0.2), transparent 60%),
    radial-gradient(30rem 20rem at 0% 100%, rgba(29, 88, 69, 0.5), transparent 60%);
}
.cta h2 {
  font-size: clamp(1.8rem, 4.4vw, 3.1rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.05;
  max-width: 18ch;
  color: var(--n-ink);
}
.cta-lead { color: var(--n-muted); margin: 1rem 0 2rem; font-size: 1.1rem; }
.email {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(1.15rem, 3.2vw, 2rem);
  letter-spacing: -0.02em;
  color: var(--amber);
  overflow-wrap: anywhere;
}
.email:hover { color: #F2C477; }
.email-row { display: flex; flex-wrap: wrap; align-items: center; gap: 0.75rem 1.25rem; }
.copy {
  font: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  padding: 0.45rem 1rem;
  border-radius: 999px;
  border: 1.5px solid rgba(238, 243, 240, 0.25);
  background: transparent;
  color: var(--n-ink);
  cursor: pointer;
  min-width: 7.5rem;
}
.copy:hover { border-color: var(--n-ink); }
.sr-only {
  position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}
.channels { display: flex; flex-wrap: wrap; gap: 1rem 2.5rem; margin: 2rem 0 0; }
.channels dt { color: var(--n-muted); font-size: 0.85rem; }
.channels dd { margin: 0; font-weight: 500; }
.channels a { color: var(--n-ink); }

.night a:focus-visible, .night button:focus-visible { outline-color: var(--amber); }

@media (prefers-reduced-motion: reduce) {
  .ch { animation: none; transition: none; }
  .btn, .chips li { transition: none; }
  .btn:hover, .chips li:hover { transform: none; }
}
@media (max-width: 900px) {
  .hero-grid { grid-template-columns: 1fr; }
  .portrait { max-width: 10rem; }
  .section { grid-template-columns: 1fr; }
}
@media (max-width: 600px) {
  .facts { grid-template-columns: 1fr; gap: 1.25rem; }
  .facts li { grid-template-columns: 5.5rem 1fr; align-items: baseline; gap: 1rem; }
  .facts strong { font-size: 1.8rem; }
  .skills, .ai-grid { grid-template-columns: 1fr; }
  .cta { border-radius: 20px; }
}
</style>
