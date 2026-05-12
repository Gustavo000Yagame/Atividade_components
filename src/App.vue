<script setup lang="ts">
import { ref } from "vue";
import FormInput from "./components/FormInput.vue";
import Table from "./components/Table.vue";

interface Funcionario {
  nome: string;
  email: string;
  cargo: string;
  salario: number;
}

const funcionario = ref<Funcionario>({
  nome: "",
  email: "",
  cargo: "",
  salario: 0,
});

const fEdicao = ref<Funcionario | null>(null);

const lista = ref<Funcionario[]>([]);

const ordem = ref("N");

function editar(fun: Funcionario) {
  fEdicao.value = fun;
  funcionario.value = { ...fun };
}

function salvar() {
  if (!validacao()) return;

  if (fEdicao.value) {
    const index = lista.value.indexOf(fEdicao.value);

    if (index !== -1) {
      lista.value[index] = { ...funcionario.value };
    }

    fEdicao.value = null;
  } else {
    lista.value.push({ ...funcionario.value });
  }

  funcionario.value = {
    nome: "",
    email: "",
    cargo: "",
    salario: 0,
  };

  ordenar();
}

function ordenar() {
  if (ordem.value === "N") {
    lista.value.sort((a, b) => a.nome.localeCompare(b.nome));
  } else if (ordem.value === "C") {
    lista.value.sort((a, b) => a.cargo.localeCompare(b.cargo));
  } else {
    lista.value.sort((a, b) => a.salario - b.salario);
  }
}

function excluir(fun: Funcionario) {
  lista.value = lista.value.filter((f) => f !== fun);
}

function validacao() {
  if (!funcionario.value.nome) return false;
  if (!funcionario.value.cargo) return false;
  if (!funcionario.value.email.includes("@")) return false;
  if (funcionario.value.salario <= 0) return false;

  return true;
}
</script>

<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-12">
        <form @submit.prevent="salvar">
          <FormInput label="Nome" tipo="text" v-model="funcionario.nome" />

          <FormInput label="Email" tipo="email" v-model="funcionario.email" />

          <FormInput label="Cargo" tipo="text" v-model="funcionario.cargo" />

          <FormInput
            label="Salário"
            tipo="number"
            v-model="funcionario.salario"
          />

          <select class="form-select mb-3" v-model="ordem" @change="ordenar">
            <option value="N">Nome</option>
            <option value="C">Cargo</option>
            <option value="S">Salário</option>
          </select>

          <button type="submit" class="btn btn-primary">Salvar</button>
        </form>

        <Table :lista="lista" @editar="editar" @excluir="excluir" />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
