<template>
  <div id="top">
    <section class="hero wrap" aria-labelledby="hero-title">
      <div class="intro">
        <h1 id="hero-title">Antoine Calmettes</h1>
        <p class="lead">
          Full Stack Developer. I build REST APIs with Symfony and Node.js,
          and the Vue.js, React and Angular interfaces that use them.
        </p>
        <div class="actions">
          <a class="btn primary" href="mailto:antoine.calmettes.pro@gmail.com">Email me</a>
          <a class="btn" href="https://github.com/AntoineCalmettes" target="_blank" rel="noopener">See my GitHub</a>
        </div>
      </div>

      <figure class="response" aria-label="My profile, shown as an API response">
        <figcaption class="request">
          <span class="verb">GET</span> /api/developers/antoine-calmettes
        </figcaption>
        <div class="status">200 OK</div>
        <pre><code><span
          v-for="(line, i) in jsonLines"
          :key="i"
          class="line"
          :style="{ animationDelay: `${120 + i * 70}ms` }"
        ><span class="indent">{{ line.indent }}</span><span v-if="line.key" class="k">"{{ line.key }}"</span><span v-if="line.key">: </span><span :class="line.type">{{ line.value }}</span><span>{{ line.comma ? ',' : '' }}</span>
</span></code></pre>
      </figure>
    </section>

    <section id="about" class="section wrap" aria-labelledby="about-title">
      <h2 id="about-title">About</h2>
      <div class="body">
        <p>
          Since 2019, I have worked as a Full Stack Developer for companies across a range of industries.
          I specialize in the Symfony framework and in JavaScript, with React.js, Angular and Vue.js.
        </p>
        <p>
          I work on the whole project: the database, the API, the interface and the deployment, plus the
          conversations with clients that decide what gets built.
        </p>
      </div>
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

    <section id="work" class="section wrap" aria-labelledby="work-title">
      <h2 id="work-title">Work</h2>
      <div class="body">
        <article class="project">
          <h3><a href="https://github.com/AntoineCalmettes/mon-portfolio-vue" target="_blank" rel="noopener">This portfolio</a></h3>
          <p>A single-page site built with Vue 3 and Vite, deployed on Vercel. The source is on GitHub.</p>
          <p class="stack">Vue.js, Vite, CSS</p>
        </article>
        <p class="note">
          Most of my professional work lives in private company codebases. Ask me about it and I will
          walk you through the projects I can talk about.
        </p>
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

const jsonLines = [
  { indent: '', value: '{', type: 'p' },
  { indent: '  ', key: 'name', value: '"Antoine Calmettes"', type: 's', comma: true },
  { indent: '  ', key: 'role', value: '"Full Stack Developer"', type: 's', comma: true },
  { indent: '  ', key: 'since', value: '2019', type: 'n', comma: true },
  { indent: '  ', key: 'backend', value: '["Symfony", "PHP", "Node.js"]', type: 's', comma: true },
  { indent: '  ', key: 'frontend', value: '["Vue.js", "React", "Angular"]', type: 's', comma: true },
  { indent: '  ', key: 'location', value: '"France"', type: 's' },
  { indent: '', value: '}', type: 'p' },
]

const skills = [
  {
    title: 'Back end',
    items: [
      'REST APIs with Symfony 4+, Doctrine and PHP 7+',
      'Laravel',
      'Microservices with Node.js and MongoDB',
      'MySQL and Oracle database design and administration',
    ],
  },
  {
    title: 'Front end',
    items: [
      'Vue.js, React.js and Angular',
      'TypeScript and JavaScript',
      'Web service and third-party API integration',
    ],
  },
  {
    title: 'Quality and delivery',
    items: ['Unit and functional testing', 'CI/CD pipelines with Docker'],
  },
  {
    title: 'Ways of working',
    items: ['Object-oriented programming and UML modeling', 'Client relations and feedback management'],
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

/* API response panel: the one loud element */
.response {
  margin: 0;
  background: var(--panel);
  border: 1px solid color-mix(in srgb, var(--panel) 70%, var(--line));
  color: #DCE8E2;
  border-radius: 18px;
  padding: 1.4rem 1.5rem 1.6rem;
  font-family: var(--font-code);
  font-size: clamp(0.78rem, 1.25vw, 0.92rem);
  box-shadow: 0 30px 60px -30px rgba(18, 58, 46, 0.55);
  min-width: 0;
}
.request { color: #fff; }
.verb { color: var(--amber); font-weight: 500; margin-right: 0.4rem; }
.status {
  display: inline-block;
  margin: 0.8rem 0 1rem;
  padding: 0.1rem 0.55rem;
  border-radius: 6px;
  background: rgba(226, 163, 58, 0.16);
  color: var(--amber);
}
pre { margin: 0; white-space: pre-wrap; line-height: 1.7; }
/* Wrapped JSON lines hang under their key instead of the left edge */
.indent { display: none; }
.line:not(:first-child):not(:last-child) { padding-left: 4ch; text-indent: -2ch; }
.line {
  display: block;
  opacity: 0;
  animation: reveal 0.35s ease-out forwards;
}
.k { color: #9FD3BC; }
.s { color: #F1E3C2; }
.n { color: var(--amber); }
.p { color: #DCE8E2; }
@keyframes reveal {
  from { opacity: 0; transform: translateX(-6px); }
  to { opacity: 1; transform: none; }
}
@media (prefers-reduced-motion: reduce) {
  .line { opacity: 1; }
}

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
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2.25rem 3rem;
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

/* Work */
.project h3 { font-size: 1.3rem; margin-bottom: 0.5rem; }
.project h3 a { color: var(--ink); }
.project h3 a:hover { color: var(--pine); }
.stack { color: var(--muted); font-size: 0.92rem; }
.note { margin-top: 1.75rem; color: var(--muted); }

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
  .skills { grid-template-columns: 1fr; gap: 1.75rem; }
  .response { padding: 1.1rem 1rem 1.2rem; }
}
</style>
