# BS-V1 · Web de una cafetería con Vue y Bootstrap

Página principal de la cafetería ficticia **El Rincón**, creada con **Vue 3** (Vite) y **Bootstrap 5.3.8**. Incluye navegación fija, carrusel de imágenes, carta de productos, horario con mapa de ubicación y pie de página con contacto y redes sociales, con diseño responsive.

Ejercicio BS-V1 de la Tarea 1 (Nivel fácil) del módulo Diseño de Interfaces Web · IES L'Estació.

## Tecnologías

- Vue 3 + Vite (componentes de un solo archivo con `<script setup>`)
- Bootstrap 5.3.8 (CSS y JavaScript bundle)
- Git y GitHub

## Instalación y ejecución

Necesitas tener instalado Node.js (versión LTS).

```bash
git clone https://github.com/Cristian82-a/bs-v1-timoftesanchez.git
cd bs-v1-timoftesanchez
npm install
npm run dev
```

Después abre en el navegador la dirección que aparece en la terminal (normalmente `http://localhost:5173`).

## Estructura de componentes

```
src/
├── components/
│   ├── NavBar.vue       → Barra de navegación fija; enlaces generados con v-for
│   ├── Carrusel.vue     → Carrusel de Bootstrap con 3 diapositivas
│   ├── Carta.vue        → Sección de la carta: array de productos y v-for
│   ├── Producto.vue     → Tarjeta de un producto (recibe los datos por props); etiquetas con v-if
│   ├── Horario.vue      → Tabla de horarios y mapa de ubicación
│   └── PieDePagina.vue  → Contacto, redes sociales y año actual
├── App.vue              → Componente principal que une todas las secciones
└── main.js              → Punto de entrada: importa Bootstrap y monta la app
```

**Directivas de Vue utilizadas:** `v-for` (enlaces, diapositivas, productos, horario y redes), `v-if` (etiquetas "Nuevo" y "Vegano"), `:key`, `:class`, `:src`, `:href` y paso de datos por props con `defineProps`.

**Responsive:** rejilla de Bootstrap (`container`, `row`, `col-12 col-sm-6 col-lg-4`…) y utilidades de espaciado y color. No hay CSS propio.

## Uso de inteligencia artificial y recursos externos

- El código se ha desarrollado con ayuda de un asistente de IA (Claude, de Anthropic), que ha guiado los pasos y propuesto la estructura y el código de los componentes. Lo he revisado, adaptado y comprendo su funcionamiento.
- La cafetería, los productos, la dirección y los datos de contacto son ficticios, creados para el ejercicio.
- Las imágenes son marcadores de posición de [placehold.co](https://placehold.co) y el mapa es un mapa incrustado de Google Maps.
- Documentación consultada: [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/) y [Vue.js](https://vuejs.org).

## Autor

Timofte Sánchez · [critimsan@alu.edu.gva.es](mailto:critimsan@alu.edu.gva.es)