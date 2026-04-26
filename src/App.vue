<script setup>
import { ref, computed } from 'vue'

const bloque1 = ref(0)
const bloque2 = ref(0)
const bloque3 = ref(0)
const proyecto = ref(0)

const promedio = computed(() => {
  return (
    (bloque1.value * 0.20) +
    (bloque2.value * 0.20) +
    (bloque3.value * 0.20) +
    (proyecto.value * 0.40)
  ).toFixed(2)
})

const mostrarResultado = ref(false)

function calcularPromedio() {
  mostrarResultado.value = true
}
</script>

<template>

<div class="container mt-5">

  <div class="card shadow-lg p-4 mx-auto" style="max-width: 500px;">

    <h1 class="text-center text-primary mb-4">
      Calculadora de Promedio
    </h1>

    <!-- Bloque 1 -->
    <div class="mb-3">
      <label class="form-label">
        Bloque 1 (20%)
      </label>

      <input
        type="number"
        class="form-control"
        v-model.number="bloque1"
        min="0"
        max="10"
        step="0.1"
      >
    </div>

    <!-- Bloque 2 -->
    <div class="mb-3">
      <label class="form-label">
        Bloque 2 (20%)
      </label>

      <input
        type="number"
        class="form-control"
        v-model.number="bloque2"
        min="0"
        max="10"
        step="0.1"
      >
    </div>

    <!-- Bloque 3 -->
    <div class="mb-3">
      <label class="form-label">
        Bloque 3 (20%)
      </label>

      <input
        type="number"
        class="form-control"
        v-model.number="bloque3"
        min="0"
        max="10"
        step="0.1"
      >
    </div>

    <!-- Proyecto -->
    <div class="mb-4">
      <label class="form-label">
        Proyecto Final (40%)
      </label>

      <input
        type="number"
        class="form-control"
        v-model.number="proyecto"
        min="0"
        max="10"
        step="0.1"
      >
    </div>

    <!-- Botón -->
    <button
      class="btn btn-primary w-100"
      @click="calcularPromedio">

      Calcular Promedio

    </button>

    <!-- Resultado -->
    <div
      v-if="mostrarResultado"
      class="alert alert-success text-center mt-4">

      <h4 class="mb-2">
        Promedio Final
      </h4>

      <h2>
        {{ promedio }}
      </h2>

    </div>

  </div>

</div>

</template>

<style>
@import url('https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css');

body{
  background-color: #f4f4f4;
}
</style>