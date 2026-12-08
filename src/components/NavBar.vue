<script setup>
const enlaces = [
  { texto: 'Inicio', href: '#inicio' },
  { texto: 'Carta', href: '#carta' },
  { texto: 'Horario', href: '#horario' },
  { texto: 'Contacto', href: '#contacto' },
]
</script>

<template>
  <nav class="navbar navbar-expand-lg bg-dark sticky-top shadow" data-bs-theme="dark">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#inicio">☕ El Rincón</a>
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#menuCafeteria"
        aria-controls="menuCafeteria"
        aria-expanded="false"
        aria-label="Abrir menú de navegación"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="menuCafeteria">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item" v-for="enlace in enlaces" :key="enlace.href">
            <a class="nav-link" :href="enlace.href">{{ enlace.texto }}</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>