<template>
  <div id="top">
    <section class="hero wrap" aria-labelledby="hero-title">
      <div class="intro">
        <h1 id="hero-title" aria-label="Antoine Calmettes">
          <span v-for="(word, w) in ['Antoine', 'Calmettes']" :key="word" class="word" aria-hidden="true"><span
            v-for="(ch, i) in word"
            :key="i"
            class="ch"
            :style="{ animationDelay: `${(w * 7 + i) * 45}ms` }"
          >{{ ch }}</span></span>
        </h1>
        <p class="lead">
          Full Stack Developer since 2019. I ship production TypeScript and PHP systems end to end,
          and I run my day with AI agents I built myself.
        </p>
        <div class="actions">
          <a class="btn primary" href="mailto:antoine.calmettes.pro@gmail.com">Email me</a>
          <a class="btn" href="https://github.com/AntoineCalmettes" target="_blank" rel="noopener">See my GitHub</a>
        </div>
      </div>

      <ApiConsole />
    </section>

    <section id="about" class="section wrap" aria-labelledby="about-title">
      <h2 id="about-title">About</h2>
      <div class="body">
        <p>
          I have built web applications since 2019, first with Symfony and PHP, then across the whole
          JavaScript and TypeScript stack: Node.js APIs, React, Vue.js and Angular interfaces, PostgreSQL
          and the CI that keeps them honest.
        </p>
        <p>
          I work on production systems where a wrong number has a real cost, and that shaped how I
          build: guarantees in the database, tests against a real database, and code a reviewer can
          verify line by line.
        </p>
        <ul class="facts">
          <li><strong>7 yrs</strong> building web applications, from database to interface</li>
          <li><strong>4</strong> production codebases maintained in parallel</li>
          <li><strong>Daily</strong> AI agents in my workflow, built and tuned by me</li>
        </ul>
      </div>
    </section>

    <section id="ai" class="section wrap" aria-labelledby="ai-title">
      <h2 id="ai-title">AI engineering</h2>
      <div class="body">
        <p>
          I use AI as an engineering tool, with the same rigor as the rest of the stack. The agent does
          the legwork; I keep the judgment, the review and the final say.
        </p>
        <div class="ai-grid">
          <article v-for="item in aiWork" :key="item.title" class="ai-item">
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
          </article>
        </div>
      </div>
    </section>

    <section id="experience" class="section wrap" aria-labelledby="experience-title">
      <h2 id="experience-title">Experience</h2>
      <ol class="timeline">
        <li v-for="job in experience" :key="job.when">
          <p class="when">{{ job.when }}</p>
          <div>
            <h3>{{ job.title }}</h3>
            <p>{{ job.text }}</p>
          </div>
        </li>
      </ol>
    </section>

    <section id="skills" class="section wrap" aria-labelledby="skills-title">
      <h2 id="skills-title">Skills</h2>
      <div class="skills">
        <div v-for="group in skills" :key="group.title" class="group">
          <h3>{{ group.title }}</h3>
          <ul>
            <li v-for="item in group.items" :key="item">{{ item }}</li>
          </ul>
        </div>
      </div>
    </section>


    <section id="contact" class="section wrap" aria-labelledby="contact-title">
      <h2 id="contact-title">Contact</h2>
      <div class="body">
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
  {
    title: 'Languages',
    items: ['TypeScript and JavaScript', 'PHP 7 and 8', 'SQL'],
  },
  {
    title: 'Back end',
    items: [
      'Node.js with Express, Bun with Elysia',
      'Symfony 4+ with Doctrine, Laravel',
      'REST API design, OpenAPI, Zod and TypeBox contracts',
      'Payments and third-party API integrations',
    ],
  },
  {
    title: 'Data',
    items: ['PostgreSQL, MySQL, Oracle, MongoDB', 'Prisma and Doctrine ORMs', 'Redis', 'Locking, transactions and query plans'],
  },
  {
    title: 'Front end',
    items: ['React, Next.js, Vue.js, Angular', 'Tailwind CSS and Radix UI', 'Chrome extensions (Manifest V3), Electron'],
  },
  {
    title: 'AI',
    items: [
      'Claude Code agents, custom skills and subagents',
      'MCP integrations',
      'LLM APIs: Anthropic, OpenAI, AWS Bedrock',
      'Human-in-the-loop workflow design',
    ],
  },
  {
    title: 'Quality and delivery',
    items: ['Vitest, PHPUnit, Playwright end-to-end', 'GitHub Actions CI, Docker', 'Vercel, Railway, AWS', 'Secret scanning with gitleaks'],
  },
]
</script>

<style scoped>
/* Hero */
.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(0, 1fr);
  gap: clamp(2rem, 5vw, 4.5rem);
  align-items: center;
  padding-top: clamp(3rem, 9vw, 7rem);
  padding-bottom: clamp(3rem, 8vw, 6rem);
}
h1 {
  font-size: clamp(2.75rem, 7.4vw, 5.6rem);
  font-weight: 800;
  letter-spacing: -0.035em;
  line-height: 0.95;
}
.word { display: block; }
/* The name gains weight letter by letter, and each letter reacts to the pointer */
.ch {
  display: inline-block;
  font-variation-settings: 'wght' 800;
  animation: weigh 0.9s cubic-bezier(0.2, 0.7, 0.2, 1) both;
  transition: font-variation-settings 0.5s ease, color 0.5s ease;
}
.ch:hover { font-variation-settings: 'wght' 250; color: var(--pine); transition-duration: 0.12s; }
@keyframes weigh {
  from { font-variation-settings: 'wght' 200; opacity: 0; transform: translateY(0.12em); }
  to { font-variation-settings: 'wght' 800; opacity: 1; transform: none; }
}
@media (prefers-reduced-motion: reduce) {
  .ch { animation: none; transition: none; }
}
.lead {
  margin-top: 1.5rem;
  max-width: 34ch;
  font-size: clamp(1.1rem, 1.8vw, 1.3rem);
  color: var(--muted);
}
.actions { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-top: 2rem; }
.btn {
  display: inline-block;
  padding: 0.7rem 1.25rem;
  border-radius: 999px;
  border: 1.5px solid var(--ink);
  color: var(--ink);
  font-weight: 600;
  text-decoration: none;
}
.btn:hover { background: var(--ink); color: var(--paper); }
.btn.primary { background: var(--pine); border-color: var(--pine); color: var(--on-pine); }
.btn.primary:hover { background: var(--pine-deep); border-color: var(--pine-deep); color: var(--on-pine); }


/* Sections: heading in a narrow left column, content on the right */
.section {
  display: grid;
  grid-template-columns: 13rem minmax(0, 1fr);
  gap: 1rem 3rem;
  padding-top: 3.5rem;
  padding-bottom: 3.5rem;
  border-top: 1px solid var(--line);
}
.section h2 {
  font-size: 1.6rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}
.body { max-width: 62ch; }
.body p:last-child { margin-bottom: 0; }

/* Skills */
.skills {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 2.25rem 2.5rem;
}
.group h3 {
  font-size: 1.1rem;
  font-weight: 700;
  padding-bottom: 0.6rem;
  margin-bottom: 0.75rem;
  border-bottom: 2px solid var(--pine);
  width: fit-content;
}
.group ul { list-style: none; margin: 0; padding: 0; }
.group li { padding: 0.25rem 0; color: var(--ink); }

/* About facts */
.facts { list-style: none; padding: 0; margin: 2rem 0 0; display: grid; gap: 0.9rem; }
.facts li { display: flex; align-items: baseline; gap: 1rem; color: var(--muted); }
.facts strong {
  font-family: var(--font-display);
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--pine);
  min-width: 5.5ch;
}

/* AI */
.ai-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.75rem 2.5rem; margin-top: 2rem; }
.ai-item { border-left: 2px solid var(--amber); padding-left: 1.1rem; }
.ai-item h3 { font-size: 1.1rem; margin-bottom: 0.4rem; }
.ai-item p { margin: 0; color: var(--muted); font-size: 0.97rem; }
#ai .body { max-width: 72ch; }

/* Experience: a real sequence, so a timeline */
.timeline { list-style: none; margin: 0; padding: 0; display: grid; gap: 2rem; max-width: 72ch; }
.timeline li { display: grid; grid-template-columns: 8.5rem minmax(0, 1fr); gap: 1.5rem; }
.when { margin: 0.2rem 0 0; color: var(--pine); font-weight: 600; font-size: 0.95rem; }
.timeline h3 { font-size: 1.15rem; margin-bottom: 0.35rem; }
.timeline p { margin: 0; }
.timeline li p:not(.when) { color: var(--muted); }


/* Contact */
.email {
  display: inline-block;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(1.25rem, 3.6vw, 2.2rem);
  letter-spacing: -0.02em;
  color: var(--ink);
  overflow-wrap: anywhere;
}
.email:hover { color: var(--pine); }
.email-row { display: flex; flex-wrap: wrap; align-items: center; gap: 0.75rem 1.25rem; }
.copy {
  font: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  padding: 0.4rem 0.9rem;
  border-radius: 999px;
  border: 1.5px solid var(--line);
  background: transparent;
  color: var(--ink);
  cursor: pointer;
  min-width: 7.5rem;
}
.copy:hover { border-color: var(--ink); }
.sr-only {
  position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0;
}
.channels {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem 2.5rem;
  margin: 1.75rem 0 0;
}
.channels dt { color: var(--muted); font-size: 0.88rem; }
.channels dd { margin: 0; font-weight: 500; }

@media (max-width: 860px) {
  .hero { grid-template-columns: 1fr; }
  .section { grid-template-columns: 1fr; }
}
@media (max-width: 560px) {
  .skills, .ai-grid { grid-template-columns: 1fr; gap: 1.75rem; }
  .timeline li { grid-template-columns: 1fr; gap: 0.3rem; }
}
</style>
