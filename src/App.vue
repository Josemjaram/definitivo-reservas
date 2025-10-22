<template>
  <div class="min-h-screen text-gray-100 p-6">
    <!-- Título principal en rojo -->
    <h1 class="text-3xl font-bold mb-6 text-center text-red-600">
      RESERVA DE ESPACIOS UNIVERSITARIOS
    </h1>

    <div class="grid lg:grid-cols-3 gap-6">
      <!-- Columna izquierda: espacios + filtro -->
      <section class="lg:col-span-2">
        <div class="flex items-center justify-between gap-3 mb-3">
          <!-- Título dentro de recuadro con borde gris claro -->
          <div class="border border-gray-700 p-3 rounded-md flex-1">
            <h2 class="text-lg font-semibold">
              <span class="text-teal-400"> 1. </span>
              <span class="text-red-500">Seleccione un espacio para continuar</span>
            </h2>
          </div>

          <!-- Filtro a la derecha -->
          <div class="border border-gray-300  p-3 rounded-md flex items-center gap-2">
            <label class="text-sm text-gray-300">Filtrar por tipo:</label>
            <select v-model="filtroTipo" class="bg-black border rounded-lg p-1 text-sm">
              <option value="">Todos</option>
              <option v-for="t in tipos" :key="t" :value="t">{{ t }}</option>
            </select>
          </div>
        </div>

        <div class="flex flex-col gap-3">
          <SpaceCard
            v-for="s in filteredSpaces"
            :key="s.id"
            :space="s"
            @select="(sp) => (selectedId = sp.id)"
          />
        </div>
      </section>

      <!-- Columna derecha: formulario -->
      <aside class="lg:col-span-1">
        <div class="rounded-2xl border border-purple-700 p-4 sticky top-6">
        <!--puede que haga falta mb-3 al final-->
          <h2 class="text-lg font-semibold">
            <span class="text-teal-400"> 2. </span>
            <span class="text-red-500">Crear Reserva</span> 
          </h2> 

          <!-- ReservationForm tendrá sus propias clases internas -->
          <ReservationForm :preselected-id="selectedId" />

          <p class="mt-3 text-sm text-orange-600"><strong>**Las reservas son en bloques de 1h</strong></p>
        </div>
      </aside>

      <!-- Abajo: reservas -->
      <section class="lg:col-span-3 mt-6">
        <ReservationsList />
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { SPACES as spaces } from './data/spaces'
import SpaceCard from './components/SpaceCard.vue'
import ReservationForm from './components/ReservationForm.vue'
import ReservationsList from './components/ReservationsList.vue'

const selectedId = ref(spaces[0]?.id ?? null)

// Filtro por tipo
const filtroTipo = ref('')
const tipos = [...new Set(spaces.map(s => s.tipo))]

const filteredSpaces = computed(() =>
  filtroTipo.value ? spaces.filter(s => s.tipo === filtroTipo.value) : spaces
)
</script>















