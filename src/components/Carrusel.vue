<script setup>
const diapositivas = [
  {
    imagen: 'https://placehold.co/1400x500/3e2723/ffecb3?text=Cafe+de+especialidad',
    alt: 'Taza de café de especialidad sobre la barra',
    titulo: 'Café de especialidad',
    texto: 'Granos tostados cada semana por tostadores locales.',
  },
  {
    imagen: 'https://placehold.co/1400x500/6d4c41/fff8e1?text=Reposteria+casera',
    alt: 'Bandeja de bollería y tartas caseras',
    titulo: 'Repostería casera',
    texto: 'Tartas y bollería hechas cada mañana en nuestro obrador.',
  },
  {
    imagen: 'https://placehold.co/1400x500/a1887f/3e2723?text=Nuestro+local',
    alt: 'Interior acogedor de la cafetería con mesas de madera',
    titulo: 'Un rincón para quedarse',
    texto: 'Wifi gratis, enchufes y el mejor ambiente del barrio.',
  },
]
</script>

<template>
  <section id="inicio">
    <div id="carruselCafeteria" class="carousel slide" data-bs-ride="carousel">
      <div class="carousel-indicators">
        <button
          v-for="(diapositiva, indice) in diapositivas"
          :key="'indicador-' + indice"
          type="button"
          data-bs-target="#carruselCafeteria"
          :data-bs-slide-to="indice"
          :class="{ active: indice === 0 }"
          :aria-current="indice === 0 ? 'true' : undefined"
          :aria-label="'Ir a la diapositiva ' + (indice + 1)"
        ></button>
      </div>

      <div class="carousel-inner">
        <div
          v-for="(diapositiva, indice) in diapositivas"
          :key="diapositiva.titulo"
          class="carousel-item"
          :class="{ active: indice === 0 }"
        >
          <img :src="diapositiva.imagen" class="d-block w-100" :alt="diapositiva.alt" />
          <div class="carousel-caption d-none d-md-block bg-dark bg-opacity-50 rounded-3 p-3">
            <h2 class="h4">{{ diapositiva.titulo }}</h2>
            <p class="mb-0">{{ diapositiva.texto }}</p>
          </div>
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#carruselCafeteria" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Anterior</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#carruselCafeteria" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Siguiente</span>
      </button>
    </div>
  </section>
</template>