<template>
  <div id="app">
    <Mensagem />
    <MeuBotao />
  </div>
</template>

<script>
import Mensagem from './components/HelloWorld.vue';
import MeuBotao from './components/meuBorao.vue';

export default {
  name: 'App',
  components: {
    Mensagem,
    MeuBotao
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  margin-top: 60px;
}
</style>