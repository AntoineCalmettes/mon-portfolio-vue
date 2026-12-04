<template>
  <a class="skip-link" href="#main">Skip to content</a>
  <SiteHeader :page="page" />
  <main id="main" tabindex="-1">
    <SmsPolicy v-if="page === 'sms-policy'" />
    <Home v-else />
  </main>
  <SiteFooter />
</template>

<script setup>
import { ref, nextTick } from 'vue'
import SiteHeader from './components/SiteHeader.vue'
import SiteFooter from './components/SiteFooter.vue'
import Home from './components/Home.vue'
import SmsPolicy from './components/SmsPolicy.vue'

const pageFromHash = () => (window.location.hash === '#sms-policy' ? 'sms-policy' : 'home')
const page = ref(pageFromHash())

window.addEventListener('hashchange', async () => {
  const next = pageFromHash()
  const changed = next !== page.value
  page.value = next
  if (!changed) return
  await nextTick()
  const hash = window.location.hash
  const target = next === 'home' && hash.length > 1 && document.querySelector(hash)
  if (target) target.scrollIntoView()
  else window.scrollTo(0, 0)
})
</script>
