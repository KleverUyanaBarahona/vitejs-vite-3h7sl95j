<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const menuOpen = ref(false)
const activeImage = ref(null)
const swanRipples = ref([])
let swanRippleId = 0
let revealObserver

function openGalleryImage(photo) {
  activeImage.value = photo
  document.body.style.overflow = 'hidden'
}

function closeGalleryImage() {
  activeImage.value = null
  document.body.style.overflow = ''
}

function createSwanRipple(event) {
  const bounds = event.currentTarget.getBoundingClientRect()
  const ripple = {
    id: ++swanRippleId,
    x: event.clientX - bounds.left,
    y: event.clientY - bounds.top,
  }
  swanRipples.value.push(ripple)
}

function removeSwanRipple(id) {
  swanRipples.value = swanRipples.value.filter((ripple) => ripple.id !== id)
}

function handleGalleryKeydown(event) {
  if (event.key === 'Escape' && activeImage.value) closeGalleryImage()
}


const galleryImages = [
  { src: '/images/Gemini_Generated_Image_l536awl536awl536.jpeg', number: '01' },
  { src: '/images/Gemini_Generated_Image_l536awl536awl536%20(1).jpeg', number: '02' },
  { src: '/images/Gemini_Generated_Image_l536awl536awl536%20(2).jpeg', number: '03' },
  { src: '/images/Gemini_Generated_Image_l536awl536awl536%20(3).jpeg', number: '04' },
  { src: '/images/Gemini_Generated_Image_l536awl536awl536%20(4).jpeg', number: '05' },
  { src: '/images/Gemini_Generated_Image_l536awl536awl536%20(5).jpeg', number: '06' },
]

const categories = [
  { number: '01', name: 'Material escolar', detail: 'Cuadernos, mochilas, lápices y material para el colegio', symbol: '✎' },
  { number: '02', name: 'Oficina y escritura', detail: 'Bolígrafos, papel y artículos para el trabajo diario', symbol: '▤' },
  { number: '03', name: 'Libros, regalos y juguetes', detail: 'Detalles para regalar y disfrutar', symbol: '✳' },
  { number: '04', name: 'Impresión y copistería', detail: 'Fotocopias, escaneado e impresión de documentos', symbol: '▧' },
]

const faqs = [
  { question: '¿Dónde está Papelería El Cisne?', answer: 'Estamos en Plaza del Ferrocarril, 2, en Las Matas, Las Rozas de Madrid.' },
  { question: '¿Hacéis fotocopias e impresión de documentos?', answer: 'Sí, ofrecemos fotocopias, escaneado e impresión. Para confirmar formatos, disponibilidad o detalles de un encargo, contacta con la tienda.' },
  { question: '¿Podéis encuadernar o plastificar documentos?', answer: 'Sí, disponemos de servicios de encuadernación y plastificación. Consulta en tienda las opciones y precios.' },
  { question: '¿Tenéis material escolar y artículos de oficina?', answer: 'En la papelería encontrarás material escolar y de oficina, escritura, libros, regalos y otros artículos. La disponibilidad puede variar.' },
  { question: '¿Cómo puedo consultar un precio o un encargo?', answer: 'Puedes llamarnos por teléfono o escribirnos por correo electrónico y te informaremos.' },
]

const services = [
  { name: 'Fotocopias e impresión de documentos', detail: 'Copias, escaneado e impresión para documentos, trabajos y proyectos.' },
  { name: 'Encuadernación y plastificación', detail: 'Prepara, protege y presenta tus documentos y trabajos.' },
  { name: 'Impresión de fotos y personalización', detail: 'Impresión de fotografías, vinilo textil, DTF y recargas.' },
]

onMounted(() => {
  window.addEventListener('keydown', handleGalleryKeydown)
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

onBeforeUnmount(() => {
  revealObserver?.disconnect()
  window.removeEventListener('keydown', handleGalleryKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <div class="site-shell motion-ready">
    <header class="site-header">
      <a class="brand" href="#inicio" aria-label="El Cisne, inicio" @click="menuOpen = false">
        <img class="brand-logo" src="/images/logo-cisne.svg" alt="Logotipo de Papelería El Cisne" />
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
          <p class="eyebrow"><span></span> PAPELERÍA Y COPISTERÍA EN LAS MATAS</p>
          <h1>Todo para el cole,<br /><em>casa y mucho más.</em></h1>
          <p class="hero-description">Material escolar y de oficina, libros, regalos, fotocopias e impresión de documentos. Tu papelería de confianza en Las Matas, Las Rozas de Madrid.</p>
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


      <section class="photo-gallery-section" aria-labelledby="gallery-title">
        <div class="photo-gallery-heading" data-reveal>
          <div>
            <p class="eyebrow">UN VISTAZO A EL CISNE</p>
            <h2 id="gallery-title">Un lugar para tus <em>ideas.</em></h2>
          </div>
          <p>Pequeños detalles, inspiración y todo un mundo de posibilidades para el día a día.</p>
        </div>
        <div class="photo-gallery-grid">
          <figure
            v-for="(photo, index) in galleryImages"
            :key="photo.number"
            class="photo-gallery-card"
            role="button"
            tabindex="0"
            :aria-label="`Ampliar imagen ${photo.number}`"
            @click="openGalleryImage(photo)"
            @keydown.enter.prevent="openGalleryImage(photo)"
            @keydown.space.prevent="openGalleryImage(photo)"
            :class="{ 'photo-gallery-card-featured': index === 0 }"
            data-reveal
            :style="{ '--reveal-delay': index * 75 + 'ms' }"
          >
            <img :src="photo.src" :alt="`Imagen de inspiración de Papelería El Cisne, ${photo.number}`" loading="lazy" decoding="async" />
            <figcaption><span>EL CISNE</span><span>{{ photo.number }}</span></figcaption>
          </figure>
        </div>
      </section>

      <Transition name="lightbox">
        <div
          v-if="activeImage"
          class="gallery-lightbox"
          role="dialog"
          aria-modal="true"
          aria-label="Imagen ampliada"
          @click.self="closeGalleryImage"
        >
          <button class="lightbox-close" type="button" aria-label="Cerrar imagen ampliada" @click="closeGalleryImage">
            <span aria-hidden="true">×</span>
            <span class="lightbox-close-label">VOLVER</span>
          </button>
          <figure class="lightbox-figure">
            <img :src="activeImage.src" :alt="`Imagen ampliada de Papelería El Cisne, ${activeImage.number}`" />
            <figcaption><span>PAPELERÍA EL CISNE</span><span>{{ activeImage.number }} / 06</span></figcaption>
          </figure>
          <p class="lightbox-hint">Pulsa fuera de la imagen o ESC para volver a la página</p>
        </div>
      </Transition>

      <section id="productos" class="section products-section">
        <div class="section-heading" data-reveal>
          <div><p class="eyebrow">01 / QUÉ PUEDES ENCONTRAR</p><h2>¡Seguro que tenemos<br /><em>lo que buscas!</em></h2></div>
          <p>Encuentra material escolar y de oficina, artículos de escritura, libros, regalos y soluciones de copistería en Las Matas.</p>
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
          <p>¿Necesitas copias para clase, imprimir un documento, encuadernar un trabajo o plastificar un papel importante? En El Cisne te ayudamos con tus gestiones de copistería en Las Matas. Consulta en tienda las opciones y disponibilidad.</p>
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

      <section id="preguntas" class="faq-section">
        <div class="faq-heading" data-reveal>
          <p class="eyebrow">03 / TE LO PONEMOS FÁCIL</p>
          <h2>Preguntas <em>frecuentes.</em></h2>
          <p>Algunas respuestas útiles antes de venir a la tienda.</p>
        </div>
        <div class="faq-list" data-reveal>
          <details v-for="(faq, index) in faqs" :key="faq.question" class="faq-item">
            <summary><span class="faq-number">0{{ index + 1 }}</span>{{ faq.question }}<span class="faq-plus" aria-hidden="true">+</span></summary>
            <p>{{ faq.answer }}</p>
          </details>
        </div>
      </section>

      <section id="nosotros" class="about-section">
        <div class="about-mark" data-reveal @pointerdown="createSwanRipple" aria-label="Cisne de Papelería El Cisne"><img src="/images/logo-cisne.svg" alt="Cisne sobre ondas azules" /><span v-for="ripple in swanRipples" :key="ripple.id" class="swan-click-ripple" :style="{ left: `${ripple.x}px`, top: `${ripple.y}px` }" @animationend="removeSwanRipple(ripple.id)" aria-hidden="true"></span></div>
        <div class="about-copy" data-reveal>
          <p class="eyebrow">04 / DETRÁS DEL MOSTRADOR</p>
          <h2>Tu papelería<br /><em>en Las Matas.</em></h2>
          <p>Papelería El Cisne es un comercio local de Las Matas, en Las Rozas de Madrid. Aquí encontrarás material escolar y de oficina, artículos de escritura, libros, juguetes, regalos y servicios de copistería para tus documentos y proyectos.</p>
          <p class="about-small">Ven a visitarnos. ¡Estaremos encantados de atenderte!</p>
        </div>
      </section>

      <section id="contacto" class="contact-section">
        <div class="contact-heading" data-reveal>
          <p class="eyebrow">05 / NOS VEMOS EN LA TIENDA</p>
          <h2>Tu próxima idea<br />empieza <em>aquí.</em></h2>
        </div>
        <div class="contact-details" data-reveal>
          <div><span class="detail-label">DÓNDE ESTAMOS</span><p>Papelería en Las Matas</p><small>Plaza del Ferrocarril, 2 · Las Matas, Las Rozas de Madrid · 28290</small></div>
          <div><span class="detail-label">LLÁMANOS O ESCRÍBENOS</span><p class="phone-links"><a href="tel:+34914508765">914 508 765</a><a href="tel:+34695582464">695 582 464</a></p><small><a href="mailto:elcisne.lasmatas@gmail.com">elcisne.lasmatas@gmail.com</a></small></div>
          <div class="contact-actions">
            <a class="button button-dark contact-button" href="tel:+34914508765">Llamar a la tienda <span>↗</span></a>
            <a class="button button-outline" href="https://www.google.com/maps/dir/?api=1&origin=Estacion+de+Las+Matas%2C+Madrid&destination=Plaza+del+Ferrocarril+2%2C+Las+Matas%2C+Las+Rozas+de+Madrid%2C+Spain" target="_blank" rel="noopener noreferrer">Cómo llegar desde Renfe <span>↗</span></a>
          </div>
        </div>

        <div class="map-panel" data-reveal>
          <div class="map-copy">
            <span class="detail-label">VEN A VERNOS</span>
            <h3>Estamos muy cerca de ti.</h3>
            <p>Plaza del Ferrocarril, 2 · Las Matas</p>
            <a href="https://www.google.com/maps/dir/?api=1&origin=Estacion+de+Las+Matas%2C+Madrid&destination=Plaza+del+Ferrocarril+2%2C+Las+Matas%2C+Las+Rozas+de+Madrid%2C+Spain" target="_blank" rel="noopener noreferrer">Ver ruta desde la estación de Las Matas ↗</a>
          </div>
          <iframe title="Mapa de ubicación de Papelería El Cisne en Las Matas" src="https://www.google.com/maps?q=Plaza%20del%20Ferrocarril%2C%202%2C%20Las%20Matas%2C%20Las%20Rozas%20de%20Madrid&output=embed" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <a class="brand brand-footer" href="#inicio"><img class="brand-logo" src="/images/logo-cisne.svg" alt="Logotipo de Papelería El Cisne" /></a>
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
