<template>
  <div>
    <q-btn @click="modal = !modal" color="green" class="btn__add">
      {{ modal ? 'Cancelar adição' : 'Adicionar novo' }}
    </q-btn>
    <div class="modal" v-if="modal">
      <div class="modal__content">
        <h1 class="form__title">Formulário de cadastro</h1>

        <q-form class="form" @submit.prevent="adicionarNovo">
          <q-input
            type="text"
            outlined
            label="Nome completo"
            v-model="formulario.nome"
            :rules="erroNome"
          />
          <q-input
            type="text"
            label="E-mail"
            v-model="formulario.email"
            outlined
            :rules="erroEmail"
          />

          <q-input
            type="text"
            label="(xx) 9.xxxx-xxxx"
            mask="(##)#.####-####"
            v-model="formulario.telefone"
            outlined
            :rules="erroTelefone"
          />

          <q-input
            type="text"
            label="Profissão"
            v-model="formulario.profissao"
            outlined
            :rules="erroProfissao"
          />

          <q-btn color="green" type="submit">Adicionar novo</q-btn>
          <q-btn color="red" @click="modal = !modal" type="button"
            >Cancelar</q-btn
          >
        </q-form>
      </div>
    </div>

    <ul class="cards">
      <li v-for="usuario in usuarios" :key="usuario.id" class="card">
        <p class="line__name">{{ usuario.nome }}</p>
        <p>{{ usuario.email }}</p>
        <p>{{ usuario.telefone }}</p>
        <p>{{ usuario.profissao }}</p>
        <div>
          <q-btn icon="delete" @click="remover(usuario.id)" />
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { useQuasar } from 'quasar';
const modal = ref(false);

const $q = useQuasar();

const url = 'https://6a8529b09c451dc67a6351f4.mockapi.io/usuarios';

interface Formulario {
  nome: string;
  email: string;
  telefone: string;
  profissao: string;
}

interface Usuario extends Formulario {
  id: number;
}

const formulario = ref<Formulario>({
  nome: '',
  email: '',
  telefone: '',
  profissao: '',
});

const usuarios = ref<Usuario[]>([]);

async function listarTodos() {
  const response = await axios.get(url);
  usuarios.value = response.data;
}

onMounted(() => {
  listarTodos();
});

async function remover(id: number) {
  await axios.delete(`${url}/${id}`);
  usuarios.value = usuarios.value.filter((u) => u.id !== id);

  $q.notify({
    type: 'positive',
    position: 'center',
    message: 'Excluído com sucesso!',
    timeout: 1000,
  });
}

async function adicionarNovo() {
  const emailDigitado = formulario.value.email.trim().toLowerCase();

  const emailJaCadastrado = usuarios.value.some(
    (u) => (u.email ?? '').trim().toLowerCase() === emailDigitado
  );

  if (emailJaCadastrado) {
    $q.notify({
      type: 'negative',
      message: 'E-mail já cadastrado, escolha outro!',
      position: 'top',
      timeout: 2000,
    });
    return;
  }

  await axios.post(url, {
    nome: formulario.value.nome.trim(),
    email: emailDigitado,
    telefone: formulario.value.telefone.trim(),
    profissao: formulario.value.profissao.trim(),
  });

  $q.notify({
    type: 'positive',
    message: 'Cadastrado com sucesso!',
    position: 'center',
    timeout: 1500,
  });

  formulario.value = {
    nome: '',
    email: '',
    telefone: '',
    profissao: '',
  };

  modal.value = !modal.value;

  await listarTodos();
}

/*** ERROS DOS CAMPOS  ***/
const erroNome = [
  (val: string) =>
    (val && val.trim().length > 0) || 'Nome completo é obrigatório',
  (val: string) =>
    Boolean(val && val.trim().length >= 3) || 'Digite pelo menos 3 caracteres',
];

const erroEmail = [
  (val: string) =>
    Boolean(val && val.trim().length > 0) || 'E-mail é obrigatório',
  (val: string) =>
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(val.trim()) || 'Digite um e-mail válido',
];

const erroTelefone = [
  (val: string) =>
    Boolean(val && val.trim().length > 0) || 'Telefone é obrigatório',
  (val: string) =>
    /^\(\d{2}\)\d\.\d{4}-\d{4}$/.test(val) ||
    'Digite um telefone válido: (xx)x.xxxx-xxxx',
];

const erroProfissao = [
  (val: string) => (val && val.trim().length > 0) || 'Profissão é obrigatório',
  (val: string) =>
    Boolean(val && val.trim().length >= 4) || 'Digite pelo menos 4 caracteres',
];
</script>

<style scoped>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

li {
  list-style: none;
}

.modal {
  background: #f2f2f2;
  padding: 2rem 1rem;
  position: fixed;
  left: 0;
  top: 0;
  width: 100%;
  height: 100vh;
  z-index: 1000;
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal__content {
  background: white;
  padding: 1rem;
  margin: 0 auto;
  max-width: 550px;
  width: 100%;
}

.form,
.cards,
.card {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.form__title {
  font-size: 2rem;
  font-weight: bold;
  margin: 0;
  padding: 1rem 0 0 0;
  line-height: 100%;
  text-align: center;
  margin: 2.5rem 0 1rem 0;
}

.card {
  border: 1px solid #ccc;
  padding: 1rem;
}

.line__name {
  font-size: 1.1rem;
  font-weight: bold;
}

.btn__add {
  padding: 0 1rem;
  margin: 2rem;
}
</style>
