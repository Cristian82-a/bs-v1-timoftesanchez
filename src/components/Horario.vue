<script setup>
const horario = [
  { dia: 'Lunes a viernes', horas: '7:30 – 20:00' },
  { dia: 'Sábado', horas: '8:30 – 21:00' },
  { dia: 'Domingo', horas: '9:00 – 14:00' },
  { dia: 'Festivos', horas: 'Cerrado' },
]
</script>

<template>
  <section id="horario" class="bg-light py-5">
    <div class="container">
      <h2 class="text-center mb-4">Horario y ubicación</h2>
      <div class="row g-4 align-items-stretch">
        <div class="col-12 col-lg-6">
          <div class="card h-100 border-0 shadow-sm">
            <div class="card-body">
              <h3 class="h5 card-title mb-3">Horario de apertura</h3>
              <table class="table table-striped mb-3">
                <caption class="visually-hidden">Horario de apertura de la cafetería</caption>
                <thead>
                  <tr>
                    <th scope="col">Día</th>
                    <th scope="col">Horario</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="fila in horario" :key="fila.dia">
                    <th scope="row" class="fw-normal">{{ fila.dia }}</th>
                    <td :class="{ 'text-danger fw-semibold': fila.horas === 'Cerrado' }">{{ fila.horas }}</td>
                  </tr>
                </tbody>
              </table>
              <p class="mb-1"><strong>Dirección:</strong> Plaza Mayor, 1 · Ontinyent (Valencia)</p>
              <p class="mb-0"><strong>Teléfono:</strong> 960 000 000</p>
            </div>
          </div>
        </div>
        <div class="col-12 col-lg-6">
          <div class="ratio ratio-4x3 rounded-3 overflow-hidden shadow-sm">
            <iframe
              src="https://www.google.com/maps?q=Ontinyent&output=embed"
              title="Mapa con la ubicación de la cafetería El Rincón"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>