<script setup>
import Producto from './Producto.vue'

const productos = [
  { id: 1, nombre: 'Café con leche', descripcion: 'Espresso de tueste natural con leche cremosa.', precio: 1.8, imagen: 'https://placehold.co/600x400/6d4c41/fff8e1?text=Cafe+con+leche', nuevo: false, vegano: false },
  { id: 2, nombre: 'Flat white de avena', descripcion: 'Doble espresso con bebida de avena texturizada.', precio: 2.6, imagen: 'https://placehold.co/600x400/8d6e63/fff8e1?text=Flat+white', nuevo: true, vegano: true },
  { id: 3, nombre: 'Croissant de mantequilla', descripcion: 'Hojaldrado y recién horneado cada mañana.', precio: 1.5, imagen: 'https://placehold.co/600x400/ffcc80/3e2723?text=Croissant', nuevo: false, vegano: false },
  { id: 4, nombre: 'Tarta de zanahoria', descripcion: 'Bizcocho especiado con nueces y crema suave.', precio: 3.2, imagen: 'https://placehold.co/600x400/ffab40/3e2723?text=Tarta+de+zanahoria', nuevo: true, vegano: false },
  { id: 5, nombre: 'Tostada de aguacate', descripcion: 'Pan de masa madre, aguacate, tomate y semillas.', precio: 4.5, imagen: 'https://placehold.co/600x400/aed581/33691e?text=Tostada+de+aguacate', nuevo: false, vegano: true },
  { id: 6, nombre: 'Chocolate a la taza', descripcion: 'Chocolate espeso al estilo tradicional.', precio: 2.4, imagen: 'https://placehold.co/600x400/4e342e/ffecb3?text=Chocolate', nuevo: false, vegano: false },
]
</script>

<template>
  <section id="carta" class="container py-5">
    <h2 class="text-center mb-2">Nuestra carta</h2>
    <p class="text-center text-secondary mb-4">Productos frescos y de temporada</p>
    <div class="row g-4">
      <div v-for="producto in productos" :key="producto.id" class="col-12 col-sm-6 col-lg-4">
        <Producto :producto="producto" />
      </div>
    </div>
  </section>
</template>