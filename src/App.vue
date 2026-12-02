<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const menuOpen = ref(false)
let revealObserver

const categories = [
  { number: '01', name: 'Material escolar', detail: 'Mochilas, cuadernos y todo para la vuelta al cole', symbol: '✎' },
  { number: '02', name: 'Oficina y escritura', detail: 'Lo que necesitas para trabajar y organizarte', symbol: '▤' },
  { number: '03', name: 'Libros, regalos y juguetes', detail: 'Detalles para regalar y disfrutar', symbol: '✳' },
  { number: '04', name: 'Impresión y copistería', detail: 'Fotocopias, escaneado y mucho más', symbol: '▧' },
]

const services = [
  { name: 'Fotocopias, escáner y encuadernación', detail: 'Para tus documentos, trabajos y proyectos.' },
  { name: 'Plastificación e impresión de fotos', detail: 'Dale un acabado especial a tus recuerdos y documentos.' },
  { name: 'Vinilo textil, DTF y recargas', detail: 'Servicios de personalización y recargas telefónicas.' },
]

onMounted(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  if (!('IntersectionObserver' in window)) return

  revealObserver = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.14, rootMargin: '0px 0px -35px 0px' })

  document.querySelectorAll('[data-reveal]').forEach((element) => revealObserver.observe(element))
})

onBeforeUnmount(() => revealObserver?.disconnect())
</script>

<template>
  <div class="site-shell motion-ready">
    <header class="site-header">
      <a class="brand" href="#inicio" aria-label="El Cisne, inicio" @click="menuOpen = false">
        <img class="brand-logo" src="https://www.masvive.com/fotos/111/24256_elcisne-244.jpg" alt="Logotipo de Papelería El Cisne" />
      </a>

      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Abrir menú" @click="menuOpen = !menuOpen">
        <span></span><span></span>
      </button>

      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Navegación principal">
        <a href="#productos" @click="menuOpen = false">Productos</a>
        <a href="#servicios" @click="menuOpen = false">Servicios</a>
        <a href="#nosotros" @click="menuOpen = false">Nosotros</a>
        <a class="nav-contact" href="#contacto" @click="menuOpen = false">Cómo llegar <span>↗</span></a>
      </nav>
    </header>

    <main>
      <section id="inicio" class="hero">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> TU PAPELERÍA DE CONFIANZA EN LAS MATAS</p>
          <h1>Todo para el cole,<br /><em>casa y mucho más.</em></h1>
          <p class="hero-description">Material escolar, regalos, fotocopias y esas pequeñas cosas que siempre vienen bien. ¡Estamos en Las Matas!</p>
          <div class="hero-actions">
            <a class="button button-dark" href="#productos">Ver lo que tenemos <span>↗</span></a>
            <a class="text-link" href="#contacto">Ven a conocernos <span>→</span></a>
          </div>
          <div class="hero-note"><span class="note-star">✳</span><span>Cerca de ti,<br />para tu día a día.</span></div>
        </div>

        <div class="hero-art" aria-label="Composición ilustrada de material de papelería">
          <div class="art-orbit orbit-one"></div>
          <div class="art-orbit orbit-two"></div>
          <div class="paper-sheet sheet-back"></div>
          <div class="paper-sheet sheet-front">
            <div class="sheet-top"><span>NOTAS &amp; IDEAS</span><span>01 — 26</span></div>
            <div class="sheet-lines"><i></i><i></i><i></i><i></i></div>
            <div class="sheet-flower">✳</div>
            <div class="sheet-caption">Hazlo<br /><em>real.</em></div>
          </div>
          <div class="pencil"><span></span></div>
          <div class="art-stamp">CREATIVIDAD<br />SIN LÍMITES</div>
          <span class="floating-star star-a">✳</span><span class="floating-star star-b">✧</span>
        </div>
        <div class="hero-bottom"><span>LAS MATAS · MADRID</span><span>UN UNIVERSO DE PAPEL <b>↓</b></span></div>
      </section>

      <section id="productos" class="section products-section">
        <div class="section-heading" data-reveal>
          <div><p class="eyebrow">01 / QUÉ PUEDES ENCONTRAR</p><h2>¡Seguro que tenemos<br /><em>lo que buscas!</em></h2></div>
          <p>Material para estudiar, trabajar, regalar o dar forma a tus ideas.</p>
        </div>
        <div class="category-grid">
          <article v-for="(category, index) in categories" :key="category.number" class="category-card" data-reveal :style="{ '--reveal-delay': index * 90 + 'ms' }">
            <div class="category-symbol">{{ category.symbol }}</div>
            <div class="category-meta"><span>{{ category.number }}</span><span>EL CISNE</span></div>
            <h3>{{ category.name }}</h3>
            <p>{{ category.detail }}</p>
            <span class="card-arrow">↗</span>
          </article>
        </div>
        <p class="section-footnote" data-reveal>Una selección de lo que puedes encontrar en El Cisne.</p>
      </section>

      <section id="servicios" class="services-section">
        <div class="services-intro" data-reveal>
          <p class="eyebrow eyebrow-light">02 / UN POCO MÁS QUE PAPEL</p>
          <h2>¿Necesitas algo?<br /><em>Te ayudamos.</em></h2>
          <p>Además de material escolar y de oficina, en El Cisne encontrarás servicios de impresión, personalización y mucho más.</p>
          <a class="button button-light" href="#contacto">Ponte en contacto <span>↗</span></a>
        </div>
        <div class="service-list">
          <article v-for="(service, index) in services" :key="service.name" class="service-item" data-reveal :style="{ '--reveal-delay': index * 100 + 'ms' }">
            <span class="service-number">0{{ index + 1 }}</span>
            <div><h3>{{ service.name }}</h3><p>{{ service.detail }}</p></div>
            <span class="service-arrow">↗</span>
          </article>
        </div>
      </section>

      <section id="nosotros" class="about-section">
        <div class="about-mark" data-reveal>E<span>✳</span></div>
        <div class="about-copy" data-reveal>
          <p class="eyebrow">03 / DETRÁS DEL MOSTRADOR</p>
          <h2>Una papelería<br /><em>de confianza.</em></h2>
          <p>En El Cisne encontrarás material escolar y de oficina, libros, juguetes, regalos y servicios para tus documentos y proyectos. Un comercio cercano en el corazón de Las Matas.</p>
          <p class="about-small">Ven a visitarnos. ¡Estaremos encantados de atenderte!</p>
        </div>
      </section>

      <section id="contacto" class="contact-section">
        <div class="contact-heading" data-reveal>
          <p class="eyebrow">04 / NOS VEMOS EN LA TIENDA</p>
          <h2>Tu próxima idea<br />empieza <em>aquí.</em></h2>
        </div>
        <div class="contact-details" data-reveal>
          <div><span class="detail-label">DÓNDE ESTAMOS</span><p>Plaza del Ferrocarril, 2 · Las Matas</p><small>Las Rozas de Madrid · 28290</small></div>
          <div><span class="detail-label">HORARIO Y CONTACTO</span><p>914 508 765 · 695 582 464</p><small>elcisne.lasmatas@gmail.com</small></div>
          <a class="button button-dark contact-button" href="mailto:elcisne.lasmatas@gmail.com">Escríbenos <span>↗</span></a>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <a class="brand brand-footer" href="#inicio"><img class="brand-logo" src="https://www.masvive.com/fotos/111/24256_elcisne-244.jpg" alt="Logotipo de Papelería El Cisne" /></a>
      <span>LAS MATAS · MADRID</span>
      <div class="social-preview" aria-label="Redes sociales">
        <span class="social-chip"><b class="social-instagram">◎</b> Instagram</span>
        <span class="social-separator" aria-hidden="true">/</span>
        <span class="social-chip"><b class="social-facebook">f</b> Facebook</span>
        <span class="social-separator" aria-hidden="true">/</span>
        <span class="social-chip"><b class="social-tiktok">♪</b> TikTok</span>
      </div>
      <a href="#inicio">VOLVER ARRIBA ↑</a>
      <small>© {{ new Date().getFullYear() }} PAPELERÍA EL CISNE</small>
    </footer>
  </div>
</template>
