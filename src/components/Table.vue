<script setup lang="ts">
import type { default as Funcionario } from "../models/Funcionario";

const props = defineProps<{
  lista: Funcionario[];
}>();

const emit = defineEmits<{
  (e: "editar", fun: Funcionario): void;
  (e: "excluir", fun: Funcionario): void;
}>();
</script>

<template>
  <table class="table table-striped mt-4">
    <thead>
      <tr>
        <th>Nome</th>
        <th>Email</th>
        <th>Cargo</th>
        <th>Salário</th>
        <th>Ações</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="fun in lista" :key="fun.email">
        <td>{{ fun.nome }}</td>
        <td>{{ fun.email }}</td>
        <td>{{ fun.cargo }}</td>
        <td>{{ fun.salario }}</td>

        <td>
          <button class="btn btn-danger me-2" @click="emit('excluir', fun)">
            Excluir
          </button>

          <button class="btn btn-warning" @click="emit('editar', fun)">
            Editar
          </button>
        </td>
      </tr>
    </tbody>
  </table>
</template>
