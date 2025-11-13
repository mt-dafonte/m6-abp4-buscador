<script setup>
import { ref, computed } from 'vue'

// Datos pokemones
const data = {
  pokemones: [
    { id: '1', nombre: 'pikachu' },
    { id: '2', nombre: 'kakuna' },
    { id: '3', nombre: 'beedrill' },
    { id: '4', nombre: 'metapod' },
    { id: '5', nombre: 'rattata' }
  ]
}

const buscador = ref('')
const pokemones = ref(data.pokemones)
const error = ref(false)

// Computed para filtrar pokemones según búsqueda
const pokemonesFiltrados = computed(() => {
  if (!buscador.value) {
    error.value = false
    return pokemones.value
  }
  const resultado = pokemones.value.filter(p =>
    p.nombre.toLowerCase().includes(buscador.value.toLowerCase())
  )
  error.value = resultado.length === 0
  return resultado
})

// Método para limpiar el buscador
function limpiar() {
  buscador.value = ''
  error.value = false
}
</script>

<template>
  <div class="card p-4 shadow-sm">
    <div class="mb-3">
      <label for="buscador" class="form-label fw-semibold">Buscar Pokemon</label>
      <div class="input-group">
        <input
          id="buscador"
          type="text"
          class="form-control"
          v-model="buscador"
          placeholder="Escribe un nombre..."
        />
        <button class="btn btn-outline-secondary" @click="limpiar">
          Limpiar
        </button>
      </div>
    </div>

    <div v-if="error" class="alert alert-danger text-center">
      ❌ No se encontraron pokemones con ese nombre.
    </div>

    <ul class="list-group">
      <li
        v-for="pokemon in pokemonesFiltrados"
        :key="pokemon.id"
        class="list-group-item d-flex justify-content-between align-items-center"
      >
        {{ pokemon.nombre }}
        <span class="badge bg-primary rounded-pill">#{{ pokemon.id }}</span>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.card {
  max-width: 500px;
  margin: 0 auto;
}
</style>