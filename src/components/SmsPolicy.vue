<template>
  <section class="policy wrap" aria-labelledby="policy-title">
    <h1 id="policy-title">SMS terms &amp; privacy policy</h1>
    <p class="updated">Last updated: December 4, 2026</p>

    <h3>Who we are</h3>
    <p>
      Text messages are sent by <strong>Antoine Calmettes</strong>, a sole proprietor and Full Stack
      Developer (SIRET 340 414 101 00030), from the business phone number
      <a href="tel:+13268679310">+1 (326) 867-9310</a>.
    </p>

    <h3>What messages you will receive</h3>
    <ul>
      <li>Appointment scheduling, confirmations and reminders</li>
      <li>Notifications about your project or request (status updates, delivery notices)</li>
      <li>Customer support replies to questions you send</li>
    </ul>
    <p>We do not send marketing or promotional messages.</p>

    <h3>How you opt in</h3>
    <p>
      You receive text messages only after you give your mobile number and agree to be contacted by SMS,
      for example when you text this number first, book a call, or ask to be contacted by text message.
      Consent to receive messages is not a condition of any purchase.
    </p>

    <h3>Message frequency and cost</h3>
    <p>
      Message frequency varies with your requests and appointments. Message and data rates may apply,
      depending on your mobile plan.
    </p>

    <h3>How to opt out or get help</h3>
    <p>
      Reply <strong>STOP</strong> at any time to stop receiving messages. You will get one confirmation
      message, then no more messages. Reply <strong>HELP</strong> for help, or email
      <a href="mailto:antoine.calmettes.pro@gmail.com">antoine.calmettes.pro@gmail.com</a>.
    </p>

    <h3>Privacy</h3>
    <p>
      Your phone number and messages are used only to communicate with you about your appointments,
      requests and support. <strong>No mobile information will be shared with third parties or affiliates
      for marketing or promotional purposes.</strong> Text messaging originator opt-in data and consent
      are not shared with any third parties. Information may be shared only with service providers
      that deliver the messages (such as the telephony provider), or when required by law.
    </p>
    <p>
      You can ask to access or delete your data at any time by emailing
      <a href="mailto:antoine.calmettes.pro@gmail.com">antoine.calmettes.pro@gmail.com</a>.
    </p>
  </section>
</template>

<style scoped>
.policy {
  padding-top: clamp(2.5rem, 7vw, 5rem);
}
.policy > * { max-width: 68ch; }
h1 {
  font-size: clamp(2rem, 5vw, 3.2rem);
  font-weight: 800;
  letter-spacing: -0.03em;
}
.updated { color: var(--muted); margin-top: 0.75rem; }
h3 {
  font-size: 1.2rem;
  font-weight: 700;
  margin: 2.25rem 0 0.6rem;
}
ul { padding-left: 1.2rem; margin: 0 0 1em; }
li { margin: 0.2rem 0; }
</style>
