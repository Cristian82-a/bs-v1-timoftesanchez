<script setup>
const anioActual = new Date().getFullYear()

const redes = [
  { nombre: 'Instagram', url: 'https://www.instagram.com' },
  { nombre: 'Facebook', url: 'https://www.facebook.com' },
  { nombre: 'TikTok', url: 'https://www.tiktok.com' },
]
</script>

<template>
  <footer id="contacto" class="bg-dark text-white pt-5 pb-4">
    <div class="container">
      <div class="row g-4">
        <div class="col-12 col-md-4">
          <h2 class="h5 fw-bold">☕ El Rincón</h2>
          <p class="text-white-50 mb-0">La cafetería de tu barrio: buen café, repostería casera y un sitio donde quedarse.</p>
        </div>
        <div class="col-12 col-md-4">
          <h2 class="h5 fw-bold">Contacto</h2>
          <ul class="list-unstyled text-white-50 mb-0">
            <li>Plaza Mayor, 1 · Ontinyent (Valencia)</li>
            <li>Tel.: <a href="tel:+34960000000" class="link-light">960 000 000</a></li>
            <li>Correo: <a href="mailto:hola@elrincon.example" class="link-light">hola@elrincon.example</a></li>
          </ul>
        </div>
        <div class="col-12 col-md-4">
          <h2 class="h5 fw-bold">Síguenos</h2>
          <a
            v-for="red in redes"
            :key="red.nombre"
            :href="red.url"
            class="btn btn-outline-light btn-sm me-2 mb-2"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ red.nombre }}
          </a>
        </div>
      </div>
      <hr class="border-secondary my-4" />
      <p class="text-center small text-white-50 mb-0">© {{ anioActual }} Cafetería El Rincón · Hecho con Vue y Bootstrap</p>
    </div>
  </footer>
</template>