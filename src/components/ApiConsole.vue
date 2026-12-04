<template>
  <figure
    ref="panel"
    class="console"
    aria-label="My profile, shown as an API you can call"
    @pointermove="trackPointer"
    @pointerleave="glow = false"
    :class="{ glow }"
  >
    <div class="endpoints" role="group" aria-label="Choose an endpoint">
      <button
        v-for="(ep, name) in endpoints"
        :key="name"
        type="button"
        :aria-pressed="current === name"
        @click="call(name)"
      >/{{ name }}</button>
    </div>

    <figcaption class="request">
      <span class="verb">GET</span>
      <span>{{ typedPath.slice(0, -1) }}</span><span class="tail">{{ typedPath.slice(-1) }}<span class="caret" :class="{ idle: phase === 'done' }" aria-hidden="true"></span></span>
    </figcaption>

    <div class="status-row">
      <span v-if="phase === 'loading'" class="status pending">pending<span class="dots" aria-hidden="true"></span></span>
      <span v-else-if="phase === 'done'" class="status">200 OK</span>
      <span v-if="phase === 'done'" class="timing">{{ elapsed }} ms</span>
    </div>

    <pre><code><template v-if="phase === 'done'"><span
      v-for="(line, i) in lines"
      :key="current + i"
      class="line"
      :style="{ animationDelay: `${i * 60}ms` }"
    ><span v-if="line.key" class="k">"{{ line.key }}"</span><span v-if="line.key">: </span><span :class="line.type">{{ line.value }}</span><span>{{ line.comma ? ',' : '' }}</span>
</span></template></code></pre>
  </figure>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const BASE = '/api/developers/antoine-calmettes'

const endpoints = {
  profile: {
    name: 'Antoine Calmettes',
    role: 'Full Stack Developer',
    since: 2019,
    focus: ['TypeScript', 'APIs', 'AI agents'],
    backend: ['Symfony', 'PHP', 'Node.js'],
    frontend: ['Vue.js', 'React', 'Angular'],
    location: 'Marseille, France',
  },
  skills: {
    languages: ['TypeScript', 'PHP', 'SQL'],
    backend: ['Node.js', 'Symfony', 'Laravel', 'Elysia'],
    data: ['PostgreSQL', 'MySQL', 'MongoDB', 'Redis'],
    frontend: ['React', 'Next.js', 'Vue.js', 'Angular'],
  },
  ai: {
    agents: ['Claude Code', 'custom skills', 'subagents'],
    integrations: ['MCP', 'Linear', 'Slack', 'GitHub'],
    llm_apis: ['Anthropic', 'OpenAI', 'AWS Bedrock'],
    final_say: 'human',
  },
  contact: {
    email: 'antoine.calmettes.pro@gmail.com',
    phone: '+33 6 17 18 09 98',
    linkedin: 'in/antoine-calmettes',
    github: 'AntoineCalmettes',
  },
}

const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
const current = ref('profile')
const typedPath = ref('')
const phase = ref('typing')
const elapsed = ref(0)
const glow = ref(false)
const panel = ref(null)
let run = 0
let timers = []

const wait = (ms) => new Promise((resolve) => timers.push(setTimeout(resolve, ms)))

const lines = computed(() => {
  const entries = Object.entries(endpoints[current.value])
  return [
    { value: '{', type: 'p' },
    ...entries.map(([key, v], i) => ({
      key,
      value: Array.isArray(v) ? `[${v.map((x) => `"${x}"`).join(', ')}]` : typeof v === 'number' ? String(v) : `"${v}"`,
      type: typeof v === 'number' ? 'n' : 's',
      comma: i < entries.length - 1,
    })),
    { value: '}', type: 'p' },
  ]
})

async function call(name) {
  const id = ++run
  timers.forEach(clearTimeout)
  timers = []
  current.value = name
  const path = `${BASE}/${name}`

  if (reduceMotion) {
    typedPath.value = path
    elapsed.value = 38
    phase.value = 'done'
    return
  }

  phase.value = 'typing'
  // Keep the shared prefix, retype only the endpoint name
  const keep = typedPath.value.startsWith(BASE) ? BASE.length + 1 : 0
  typedPath.value = path.slice(0, keep)
  for (let i = keep; i < path.length; i++) {
    await wait(keep ? 45 : 22)
    if (id !== run) return
    typedPath.value = path.slice(0, i + 1)
  }
  phase.value = 'loading'
  const latency = 180 + Math.round(Math.random() * 220)
  await wait(latency)
  if (id !== run) return
  elapsed.value = latency
  phase.value = 'done'
}

function trackPointer(e) {
  const r = panel.value.getBoundingClientRect()
  panel.value.style.setProperty('--mx', `${e.clientX - r.left}px`)
  panel.value.style.setProperty('--my', `${e.clientY - r.top}px`)
  glow.value = true
}

onMounted(() => {
  timers.push(setTimeout(() => call('profile'), reduceMotion ? 0 : 900))
})
onBeforeUnmount(() => timers.forEach(clearTimeout))
</script>

<style scoped>
.console {
  --mx: 50%;
  --my: 0px;
  position: relative;
  margin: 0;
  min-width: 0;
  background: var(--panel);
  border: 1px solid color-mix(in srgb, var(--panel) 70%, var(--line));
  color: #DCE8E2;
  border-radius: 18px;
  padding: 1.1rem 1.5rem 1.6rem;
  font-family: var(--font-code);
  font-size: clamp(0.78rem, 1.25vw, 0.92rem);
  box-shadow: 0 30px 60px -30px rgba(18, 58, 46, 0.55);
  overflow: hidden;
  isolation: isolate;
}
/* Light that follows the pointer */
.console::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background: radial-gradient(420px circle at var(--mx) var(--my), rgba(226, 163, 58, 0.16), transparent 65%);
  opacity: 0;
  transition: opacity 0.3s;
}
.console.glow::before { opacity: 1; }

.endpoints {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  padding-bottom: 0.9rem;
  margin-bottom: 1rem;
  border-bottom: 1px solid rgba(220, 232, 226, 0.12);
}
.endpoints button {
  font: inherit;
  font-size: 0.85em;
  color: #9FB5AB;
  background: transparent;
  border: 1px solid rgba(220, 232, 226, 0.16);
  border-radius: 7px;
  padding: 0.3rem 0.65rem;
  cursor: pointer;
  transition: color 0.2s, border-color 0.2s, background 0.2s;
}
.endpoints button:hover { color: #fff; border-color: rgba(220, 232, 226, 0.4); }
.endpoints button[aria-pressed='true'] {
  color: var(--panel);
  background: var(--amber);
  border-color: var(--amber);
}

.request { color: #fff; overflow-wrap: anywhere; min-height: 1.7em; }
.verb { color: var(--amber); font-weight: 500; margin-right: 0.6rem; }
.tail { white-space: nowrap; }
.caret {
  display: inline-block;
  width: 0.55em;
  height: 1.1em;
  margin-left: 1px;
  vertical-align: -0.18em;
  background: var(--amber);
}
.caret.idle { animation: blink 1.1s steps(1) infinite; }
@keyframes blink { 50% { opacity: 0; } }

.status-row { display: flex; align-items: center; gap: 0.75rem; min-height: 2rem; margin: 0.7rem 0 0.8rem; }
.status {
  padding: 0.1rem 0.55rem;
  border-radius: 6px;
  background: rgba(159, 211, 188, 0.16);
  color: #9FD3BC;
  animation: pop 0.25s ease-out;
}
.status.pending { background: rgba(226, 163, 58, 0.14); color: var(--amber); }
.dots::after { content: ''; animation: dots 0.9s steps(4) infinite; }
@keyframes dots { 0% { content: ''; } 25% { content: '.'; } 50% { content: '..'; } 75% { content: '...'; } }
.timing { color: #7F968C; font-size: 0.9em; }
@keyframes pop { from { transform: scale(0.85); opacity: 0; } to { transform: none; opacity: 1; } }

/* Fixed height so the panel does not jump between endpoints */
pre { margin: 0; white-space: pre-wrap; line-height: 1.7; min-height: 13.6em; }
.line { display: block; opacity: 0; animation: reveal 0.3s ease-out forwards; }
/* Wrapped lines hang under their key instead of the left edge */
.line:not(:first-child):not(:last-child) { padding-left: 4ch; text-indent: -2ch; }
.k { color: #9FD3BC; }
.s { color: #F1E3C2; }
.n { color: var(--amber); }
@keyframes reveal { from { opacity: 0; transform: translateX(-6px); } to { opacity: 1; transform: none; } }

@media (prefers-reduced-motion: reduce) {
  .line, .status { animation: none; opacity: 1; }
  .caret.idle { animation: none; }
  .console::before { display: none; }
}
@media (max-width: 560px) {
  .console { padding: 1rem 1rem 1.2rem; }
}
</style>
