<!-- src/components/MeuBotao.vue -->
<template>
  <button @click="clicar">Clique aqui</button>
</template>

<script>
export default {
  name: 'MeuBotao',
  methods: {
    clicar() {
      alert('Você clicou!');
    }
  }
}
</script>