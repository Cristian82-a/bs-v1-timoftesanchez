<script setup>
defineProps({
  producto: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <div class="card h-100 shadow-sm border-0">
    <img :src="producto.imagen" class="card-img-top" :alt="producto.nombre" />
    <div class="card-body d-flex flex-column">
      <div class="mb-2">
        <span v-if="producto.nuevo" class="badge text-bg-warning me-1">Nuevo</span>
        <span v-if="producto.vegano" class="badge text-bg-success">Vegano</span>
      </div>
      <h3 class="card-title h5">{{ producto.nombre }}</h3>
      <p class="card-text text-secondary">{{ producto.descripcion }}</p>
      <p class="fs-5 fw-bold text-success mt-auto mb-0">{{ producto.precio.toFixed(2) }} €</p>
    </div>
  </div>
</template>