<script setup>
import { reactive } from 'vue';
import cabecalho from './components/cabecalho.vue';
import calculadora from './components/Calculadora.vue';

  const estado = reactive ({
    operador: '',
    valores: [
      { valor: 0 },
      { valor: 0 }
    ]
  });

  const adicao = () => {
    return Number(estado.valores[0].valor) + Number(estado.valores[1].valor);
  }

  const subtracao = () => {
    return estado.valores[0].valor - estado.valores[1].valor;
  }

  const multiplicacao = () => {
    return estado.valores[0].valor * estado.valores[1].valor;
  }

  const divisao = () => {
    return estado.valores[0].valor / estado.valores[1].valor;
  }

  const calcular = () => {
    switch (estado.operador) {
      case '+':
        return adicao();
      case '-':
        return subtracao();
      case '*':
        return multiplicacao();
      case '/':
        return divisao();
      default:
        return 'Operador inválido';
    }
  }
</script>

<template>
  <div class="container px-4 py-5 my-5 text-center">
    <cabecalho />
    <calculadora :calcular="calcular" :estado="estado" />
  </div>
</template>

<style scoped></style>
