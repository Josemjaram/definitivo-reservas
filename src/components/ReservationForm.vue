<template>
  <form @submit.prevent="reservar" class="space-y-3">
    <div>
      <label class="block text-sm font-medium text-left text-sky-300">
        Ingresa tu nombre
      </label>
      <input
        v-model="nombre"
        type="text"
        class="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2 text-black-500"
        placeholder="Tu Nombre..."
        required
      />
    </div>

    <div>
      <label class="block text-sm font-medium text-left text-sky-300">
        Selecciona el Espacio
      </label>
      <select
        v-model="espacioId"
        class="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2 text-gray-500"
      >
        <option value="">-- selecciona --</option>
        <option v-for="s in SPACES" :key="s.id" :value="s.id">
          {{ s.nombre }} ({{ s.capacidad }} personas)
        </option>
      </select>
    </div>

    <div>
      <label class="block text-sm font-medium text-left text-sky-300">
        Selecciona la Fecha
      </label>
      <input
        v-model="fecha"
        type="date"
        class="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2 text-gray-500"
      />
    </div>

    <div>
      <label class="block text-sm font-medium text-left text-sky-300">
        Selecciona la hora**
      </label>
      <input
        v-model="hora"
        type="time"
        class="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2 text-gray-500"
      />
    </div>

    <div>
      <button
        class="w-full py-2 rounded-lg bg-green-600! hover:bg-green-700! flex justify-center items-center gap-1"
      >
        <span class="text-teal-300 font-semibold">3.</span>
        <span class="text-white">Reservar</span>
      </button>
    </div>
  </form>
</template>

<script setup>
import { ref, watch } from 'vue'
import { SPACES } from '../data/spaces'
import { useReservations } from '../composables/useReservations'
import { toast } from 'vue3-toastify' // opcional si lo usas

const props = defineProps({
  preselectedId: [String, Number, null]
})

// campos
const nombre = ref('')
const espacioId = ref(props.preselectedId ?? '')
const fecha = ref('')
const hora = ref('')

watch(() => props.preselectedId, (v) => {
  if (v) espacioId.value = v
})

const { add, isConflict } = useReservations()

function reservar() {
  if (!nombre.value || !espacioId.value || !fecha.value || !hora.value) {
    alert('Por favor completa todos los campos')
    return
  }

  const nueva = {
    id: Date.now(),
    nombre: nombre.value.trim(),
    espacioId: espacioId.value,
    fecha: fecha.value,
    hora: hora.value
  }

  // Validación rápida local antes de llamar a add (UX)
  if (isConflict(nueva)) {
    if (typeof toast === 'function') {
      toast.error('Ya existe una reserva para ese espacio en la misma fecha y hora')
    } else {
      alert('Ya existe una reserva para ese espacio en la misma fecha y hora')
    }
    return
  }

  // Llamada al composable (ya hace la comprobación otra vez por seguridad)
  const ok = add(nueva)
  if (!ok) {
    if (typeof toast === 'function') {
      toast.error('No se pudo crear la reserva — conflicto detectado')
    } else {
      alert('No se pudo crear la reserva — conflicto detectado')
    }
    return
  }

  // éxito
  if (typeof toast === 'function') {
    toast.success('Reserva creada correctamente')
  } else {
    alert('Reserva creada correctamente')
  }

  // limpiar campos 
  nombre.value = ''
  fecha.value = ''
  hora.value = ''
}
</script>

<style scoped>
</style>
