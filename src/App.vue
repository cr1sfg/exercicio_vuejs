<!--  
• Criar um projeto utilizando VueJS;

• Este projeto será uma calculadora aritmética;

• Deverá conter dois campos para inserir os números;

• Um campo do tipo select para escolher a operação aritmética;

• Ao alterar os valores o cálculo já deverá ser realizado, sem precisar clicar em nenhum botão;

• Crie um repositório no Github para esta tarefa e nos envie o link pela plataforma. -->

<template>
  <div class="container">
    <div>
    <h2>Calculadora Aritmética</h2>
    <input
      type="number"
      v-model.number="estado.primeiroValor"
      placeholder="Digite o primeiro número"
    />
    <select v-model="estado.operacao" class="form-control">
      <option value="soma">Somar</option>
      <option value="subtracao">Subtrair</option>
      <option value="multiplicacao">Multiplicar</option>
      <option value="divisao">Dividir</option>
    </select>
    <input
      type="number"
      v-model.number="estado.segundoValor"
      placeholder="Digite o segundo número"
    />
    <div id="resultado">
      Resultado: {{ resultado }}
    </div>
  </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue'

const estado = reactive({
  primeiroValor: 0,
  segundoValor: 0,
  operacao: 'soma',
})

const resultado = computed(() => {
  const a = Number(estado.primeiroValor)
  const b = Number(estado.segundoValor)
  switch (estado.operacao) {
    case 'soma':
      return a + b
    case 'subtracao':
      return a - b
    case 'multiplicacao':
      return a * b
    case 'divisao':
      return b !== 0 ? a / b : 'Divisão por zero'
    default:
      return 0
  }
})
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
input, select {
  margin: 0.5rem;
}

body {
  text-align: center;
  justify-content: center;
  align-items: center;
  height: 100vh;
  display: flex;
  margin: 0;
  background-color: #000;
  color: #7900ac;
}

h2 {
  font-size: 3em;
  text-shadow: 2px 2px 5px rgba(255, 0, 0, 0.5);
}

#resultado {
  padding-top: 16px;
  font-size: 1.5em;
  text-shadow: 2px 2px 5px rgba(255, 0, 0, 0.5);
}

input, select {
  margin: 10px;
  padding: 10px;
  background-color: #e6ccef;
  font-weight: bold;
  text-transform: uppercase;
}
</style>

