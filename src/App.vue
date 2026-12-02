<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const menuOpen = ref(false)
let revealObserver

const categories = [
  { number: '01', name: 'Material escolar', detail: 'Todo para aprender y descubrir', symbol: '✳' },
  { number: '02', name: 'Papelería y oficina', detail: 'Ideas y básicos para cada día', symbol: '▤' },
  { number: '03', name: 'Escritura y dibujo', detail: 'Herramientas para dar forma a tus ideas', symbol: '✎' },
  { number: '04', name: 'Libros y lectura', detail: 'Historias, inspiración y conocimiento', symbol: '▧' },
]

const services = [
  { name: 'Impresión y copistería', detail: 'Un espacio para resolver tus necesidades de impresión.' },
  { name: 'Material para tus proyectos', detail: 'Encuentra los básicos para estudiar, crear y organizarte.' },
  { name: 'Atención cercana', detail: 'Te ayudamos a encontrar lo que necesitas.' },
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
        <span class="brand-mark" aria-hidden="true">E</span>
        <span class="brand-copy"><strong>EL CISNE</strong><small>PAPELERÍA · LIBRERÍA</small></span>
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
          <h1>Pequeñas ideas.<br /><em>Grandes historias.</em></h1>
          <p class="hero-description">Un lugar para encontrar inspiración, preparar nuevos proyectos y acompañarte en el día a día.</p>
          <div class="hero-actions">
            <a class="button button-dark" href="#productos">Explorar la papelería <span>↗</span></a>
            <a class="text-link" href="#contacto">Ven a conocernos <span>→</span></a>
          </div>
          <div class="hero-note"><span class="note-star">✳</span><span>Ideas que empiezan<br />sobre el papel.</span></div>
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
          <div><p class="eyebrow">01 / QUÉ PUEDES ENCONTRAR</p><h2>Un mundo de <em>posibilidades.</em></h2></div>
          <p>Desde lo imprescindible para clase o trabajo hasta ese detalle que despierta una nueva idea.</p>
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
        <p class="section-footnote" data-reveal>Estas categorías son una primera propuesta y se ajustarán al catálogo real de la tienda.</p>
      </section>

      <section id="servicios" class="services-section">
        <div class="services-intro" data-reveal>
          <p class="eyebrow eyebrow-light">02 / UN POCO MÁS QUE PAPEL</p>
          <h2>Estamos aquí<br />para <em>ayudarte.</em></h2>
          <p>Queremos ponértelo fácil. Estos son algunos de los servicios que podemos destacar en la web cuando confirmemos los que ofrece la tienda.</p>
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
          <h2>El valor de lo<br /><em>cercano.</em></h2>
          <p>Una papelería de barrio es mucho más que un lugar donde comprar. Es ese sitio al que acudir cuando empieza el curso, cuando surge un proyecto o cuando necesitas una buena recomendación.</p>
          <p class="about-small">Esta sección contará la historia de Papelería El Cisne con las palabras de sus propietarios.</p>
        </div>
      </section>

      <section id="contacto" class="contact-section">
        <div class="contact-heading" data-reveal>
          <p class="eyebrow">04 / NOS VEMOS EN LA TIENDA</p>
          <h2>Tu próxima idea<br />empieza <em>aquí.</em></h2>
        </div>
        <div class="contact-details" data-reveal>
          <div><span class="detail-label">DÓNDE ESTAMOS</span><p>Las Matas, Las Rozas de Madrid</p><small>La dirección exacta se añadirá tras confirmarla.</small></div>
          <div><span class="detail-label">HORARIO Y CONTACTO</span><p>Próximamente</p><small>Teléfono, horario y correo pendientes de confirmar.</small></div>
          <a class="button button-dark contact-button" href="mailto:">Escríbenos <span>↗</span></a>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <a class="brand brand-footer" href="#inicio"><span class="brand-mark">E</span><span class="brand-copy"><strong>EL CISNE</strong><small>PAPELERÍA · LIBRERÍA</small></span></a>
      <span>LAS MATAS · MADRID</span>
      <a href="#inicio">VOLVER ARRIBA ↑</a>
      <small>© {{ new Date().getFullYear() }} PAPELERÍA EL CISNE</small>
    </footer>
  </div>
</template>
