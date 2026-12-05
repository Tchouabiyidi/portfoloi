<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

const storedTheme = typeof window !== 'undefined' ? localStorage.getItem('tchoua-theme') : null
const prefersDark = typeof window !== 'undefined' && window.matchMedia('(prefers-color-scheme: dark)').matches
const theme = ref(storedTheme || (prefersDark ? 'dark' : 'light'))
const menuOpen = ref(false)
const glowActive = ref(false)
const year = new Date().getFullYear()
const themeLabel = computed(() => theme.value === 'light' ? 'Activer le thème sombre' : 'Activer le thème clair')
const portraitUrl = '/images/tchoua-biyidi.jpg'

let revealObserver
let glowFrame = 0
let pointerX = 0
let pointerY = 0
let glowX = 0
let glowY = 0
let pointerIsFine = false

function applyTheme() {
  document.documentElement.dataset.theme = theme.value
  document.querySelector('meta[name="theme-color"]')?.setAttribute('content', theme.value === 'dark' ? '#111111' : '#f7f7f5')
  localStorage.setItem('tchoua-theme', theme.value)
}

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  applyTheme()
}

function closeMenu() {
  menuOpen.value = false
}

function onPointerMove(event) {
  pointerX = event.clientX
  pointerY = event.clientY
  glowActive.value = true
  if (!glowFrame) glowFrame = requestAnimationFrame(animateGlow)
}

function onPointerLeave() {
  glowActive.value = false
}

function animateGlow() {
  glowX += (pointerX - glowX) * 0.14
  glowY += (pointerY - glowY) * 0.14
  document.documentElement.style.setProperty('--pointer-x', `${glowX}px`)
  document.documentElement.style.setProperty('--pointer-y', `${glowY}px`)
  if (Math.abs(pointerX - glowX) > 0.5 || Math.abs(pointerY - glowY) > 0.5) {
    glowFrame = requestAnimationFrame(animateGlow)
  } else {
    glowFrame = 0
  }
}

onMounted(() => {
  applyTheme()
  revealObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        revealObserver.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })
  document.querySelectorAll('.reveal').forEach((element) => revealObserver.observe(element))

  pointerIsFine = window.matchMedia('(pointer: fine)').matches && !window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (pointerIsFine) {
    glowX = pointerX = window.innerWidth / 2
    glowY = pointerY = window.innerHeight / 3
    document.documentElement.style.setProperty('--pointer-x', `${glowX}px`)
    document.documentElement.style.setProperty('--pointer-y', `${glowY}px`)
    window.addEventListener('pointermove', onPointerMove, { passive: true })
    document.documentElement.addEventListener('pointerleave', onPointerLeave)
  }
})

onUnmounted(() => {
  revealObserver?.disconnect()
  cancelAnimationFrame(glowFrame)
  window.removeEventListener('pointermove', onPointerMove)
  document.documentElement.removeEventListener('pointerleave', onPointerLeave)
})
</script>

<template>
  <div class="site-shell">
    <div class="scroll-meter" aria-hidden="true"><span></span></div>

    <header class="site-header">
      <a class="brand" href="#accueil" aria-label="Tchoua Biyidi, accueil" @click="closeMenu">
        <span class="brand-mark">TB<span>.</span></span>
        <span class="brand-name">TCHOUA<br />BIYIDI</span>
      </a>

      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" :aria-label="menuOpen ? 'Fermer le menu' : 'Ouvrir le menu'" @click="menuOpen = !menuOpen">
        <span></span><span></span>
      </button>

      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Navigation principale">
        <a href="#apropos" @click="closeMenu"><span>01</span> À propos</a>
        <a href="#parcours" @click="closeMenu"><span>02</span> Parcours</a>
        <a href="#approche" @click="closeMenu"><span>03</span> Approche</a>
        <a href="#contact" @click="closeMenu"><span>04</span> Contact</a>
      </nav>

      <div class="header-tools">
        <span class="header-location"><i></i> CAMEROUN</span>
        <button class="theme-toggle" type="button" :aria-label="themeLabel" :title="themeLabel" @click="toggleTheme">
          <svg v-if="theme === 'light'" viewBox="0 0 24 24" aria-hidden="true"><path d="M20.2 15.4A8.5 8.5 0 0 1 8.6 3.8 8.5 8.5 0 1 0 20.2 15.4Z" /></svg>
          <svg v-else viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4" /><path d="M12 2v2m0 16v2M4.93 4.93l1.42 1.42m11.3 11.3 1.42 1.42M2 12h2m16 0h2M4.93 19.07l1.42-1.42m11.3-11.3 1.42-1.42" /></svg>
        </button>
      </div>
    </header>

    <main>
      <section id="accueil" class="hero section-wrap">
        <div class="hero-copy">
          <p class="eyebrow hero-eyebrow"><span class="red-dot"></span> INGÉNIEUR LOGICIEL <span class="eyebrow-divider">/</span> CAMEROUN</p>
          <h1 class="hero-title"><span>TCHOUA</span><span class="title-last">MBEUNFEU</span><span class="title-outline">BIYIDI<span class="title-period">.</span></span></h1>
          <div class="hero-bottom">
            <p class="hero-intro">Je transforme les idées en expériences numériques <em>claires, utiles et vivantes.</em></p>
            <a class="round-link" href="#apropos" aria-label="Découvrir le portfolio"><span>↓</span></a>
          </div>
          <a class="text-link hero-contact" href="#contact">DÉCOUVRIR MON UNIVERS <span>↗</span></a>
        </div>

        <div class="hero-portrait" aria-label="Portrait de Tchoua Mbeunfeu Biyidi">
          <div class="portrait-grid" aria-hidden="true"></div>
          <div class="portrait-frame">
            <img :src="portraitUrl" alt="Tchoua Mbeunfeu Biyidi en costume" />
            <span class="portrait-index">PORTRAIT — 01</span>
          </div>
          <div class="portrait-stamp" aria-hidden="true"><span>TB</span><small>INGÉNIEUR<br />LOGICIEL</small></div>
          <span class="portrait-side-note">PENSER · CONSTRUIRE · AMÉLIORER</span>
          <span class="portrait-cross cross-one" aria-hidden="true">+</span>
          <span class="portrait-cross cross-two" aria-hidden="true">+</span>
        </div>

        <div class="hero-meta"><span>PORTFOLIO PERSONNEL</span><span>SCROLL POUR EXPLORER <b>↓</b></span><span>01 — 04</span></div>
      </section>

      <div class="marquee" aria-label="Ingénierie logicielle, idées en mouvement">
        <div class="marquee-track" aria-hidden="true">
          <span>INGÉNIERIE LOGICIELLE <b>✳</b> IDÉES EN MOUVEMENT <b>✳</b> CAMEROUN <b>✳</b> INGÉNIERIE LOGICIELLE <b>✳</b> IDÉES EN MOUVEMENT <b>✳</b> CAMEROUN <b>✳</b></span>
          <span>INGÉNIERIE LOGICIELLE <b>✳</b> IDÉES EN MOUVEMENT <b>✳</b> CAMEROUN <b>✳</b> INGÉNIERIE LOGICIELLE <b>✳</b> IDÉES EN MOUVEMENT <b>✳</b> CAMEROUN <b>✳</b></span>
        </div>
      </div>

      <section id="apropos" class="about-section section-wrap section-pad">
        <div class="section-kicker reveal"><span>01 / QUI JE SUIS</span><span>UNE RENCONTRE ENTRE LOGIQUE & CRÉATIVITÉ</span></div>
        <div class="about-grid">
          <div class="about-heading reveal">
            <p class="eyebrow">RAVI DE VOUS RENCONTRER</p>
            <h2>Le code<br />au service<br /><span>des idées.</span></h2>
            <span class="heading-asterisk" aria-hidden="true">✳</span>
          </div>
          <div class="about-copy reveal">
            <p class="about-lead">Je suis <strong>Tchoua Mbeunfeu Biyidi</strong>. Mon parcours en ingénierie logicielle s’est fait à l’Institut Africain d’Informatique (IAI), au Cameroun.</p>
            <p>J’aime donner une forme concrète aux idées : comprendre un besoin, imaginer une solution et la faire prendre vie à travers le logiciel.</p>
            <p>Mon profil est polyvalent et j’élargis actuellement mes compétences avec des cours en cybersécurité.</p>
            <a class="text-link" href="#parcours">MON PARCOURS <span>↘</span></a>
          </div>
        </div>
      </section>

      <section id="parcours" class="journey-section section-wrap section-pad">
        <div class="section-kicker reveal"><span>02 / FORMATION</span><span>APPRENDRE · PRATIQUER · ÉVOLUER</span></div>
        <div class="journey-heading reveal">
          <h2>Du logiciel<br /><span>à la cybersécurité.</span></h2>
          <p>Une formation en ingénierie logicielle, complétée aujourd’hui par un apprentissage en cybersécurité.</p>
        </div>
        <div class="timeline reveal">
          <div class="timeline-line"><span></span></div>
          <div class="timeline-item">
            <span class="timeline-number">01</span>
            <div class="timeline-main"><p class="eyebrow">FORMATION · SESSION ANGLOPHONE</p><h3>IAI</h3><p class="timeline-institution">Institut Africain d’Informatique · Cameroun</p><p>Option Software Engineering : un parcours polyvalent en ingénierie logicielle.</p></div>
            <span class="timeline-tag">SOFTWARE ENGINEERING</span>
          </div>
          <div class="timeline-item timeline-next">
            <span class="timeline-number">02</span>
            <div class="timeline-main"><p class="eyebrow">APPRENTISSAGE ACTUEL</p><h3>CYBERSÉCURITÉ</h3><p>Je suis actuellement des cours en cybersécurité pour élargir mon profil d’ingénieur logiciel.</p></div>
            <span class="timeline-tag">EN COURS <i></i></span>
          </div>
        </div>
      </section>

      <section id="approche" class="approach-section section-wrap section-pad">
        <div class="section-kicker reveal"><span>03 / MA FAÇON DE FAIRE</span><span>DE L’IDÉE AU PRODUIT</span></div>
        <div class="approach-intro reveal"><h2>Un bon logiciel<br />commence par<br /><span>une bonne question.</span></h2><p>Avant d’écrire une ligne de code, je cherche à comprendre le problème et les personnes qui le rencontrent.</p></div>
        <div class="approach-cards">
          <article class="approach-card reveal"><span class="card-number">01</span><div class="card-symbol symbol-target" aria-hidden="true"><span></span></div><h3>Comprendre</h3><p>Écouter le besoin, clarifier l’objectif et définir ce qui compte vraiment.</p><span class="card-foot">LE BON PROBLÈME</span></article>
          <article class="approach-card reveal"><span class="card-number">02</span><div class="card-symbol symbol-brackets" aria-hidden="true">{ }</div><h3>Concevoir</h3><p>Imaginer une solution simple, cohérente et adaptée à son usage.</p><span class="card-foot">LA BONNE SOLUTION</span></article>
          <article class="approach-card reveal"><span class="card-number">03</span><div class="card-symbol symbol-arrow" aria-hidden="true">↗</div><h3>Construire</h3><p>Développer avec soin, puis améliorer au fil des retours et de l’expérience.</p><span class="card-foot">LE BON RÉSULTAT</span></article>
        </div>
      </section>

      <section id="contact" class="contact-section">
        <div class="contact-inner section-wrap">
          <div class="section-kicker reveal"><span>04 / PRENONS CONTACT</span><span>UNE IDÉE À FAIRE GRANDIR ?</span></div>
          <div class="contact-main reveal">
            <p class="eyebrow"><span class="red-dot"></span> OUVERT À LA CONVERSATION</p>
            <h2>Et si on<br /><span>construisait</span><br />quelque chose&nbsp;?</h2>
            <div class="contact-action"><p>Un projet, une question ou simplement envie d’échanger autour du numérique ? Écrivez-moi.</p><a class="contact-arrow" href="mailto:biyiditchoua@gmail.com" aria-label="Envoyer un e-mail"><span>↗</span></a></div>
          </div>
          <div class="contact-links reveal">
            <a class="contact-link" href="mailto:biyiditchoua@gmail.com"><span class="link-label">E-MAIL</span><span class="link-value">biyiditchoua@gmail.com</span><span class="link-arrow">↗</span></a>
            <a class="contact-link" href="https://wa.me/2376788088831" target="_blank" rel="noopener noreferrer"><span class="link-label">WHATSAPP</span><span class="link-value">+237 678 808 8831</span><span class="link-arrow">↗</span></a>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer section-wrap"><a class="footer-mark" href="#accueil">TB<span>.</span></a><span>© {{ year }} TCHOUA MBEUNFEU BIYIDI</span><a href="#accueil">RETOUR EN HAUT <span>↑</span></a><span class="footer-built">FAIT AVEC SOIN · VUE.JS</span></footer>

    <div class="pointer-glow" :class="{ 'is-active': glowActive }" aria-hidden="true"></div>
  </div>
</template>
