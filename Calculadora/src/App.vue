<template>
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-12 col-md-8 col-lg-6">
        <!-- Cabeçalho -->
        <div class="text-center mb-4">
          <h1 class="text-white display-4 fw-bold mb-3">Calculadora</h1>
          <p class="text-white-50 lead">Calculadora aritmética</p>
        </div>

        <!-- Card da Calculadora -->
        <div class="card shadow-lg border-0">
          <div class="card-body p-4">
            <NumberInput 
              label="Primeiro Número"
              :modelValue="number1"
              @update:modelValue="updateNumber1"
              class="mb-3"
            />
            
            <OperationSelect 
              :modelValue="operation"
              @update:modelValue="updateOperation"
              class="mb-3"
            />
            
            <NumberInput 
              label="Segundo Número"
              :modelValue="number2"
              @update:modelValue="updateNumber2"
              class="mb-4"
            />
            
            <ResultDisplay 
              :number1="number1"
              :number2="number2"
              :operation="operation"
              :result="result"
            />
          </div>
        </div>

        <!-- Rodapé -->
        <div class="text-center mt-4">
          <small class="text-white-50">Altere os valores para ver o cálculo em tempo real</small>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import NumberInput from './components/NumberInput.vue'
import OperationSelect from './components/OperationSelect.vue'
import ResultDisplay from './components/ResultDisplay.vue'
import { computed, ref } from 'vue'

export default {
  name: 'App',
  components: {
    NumberInput,
    OperationSelect,
    ResultDisplay
  },
  setup() {
    const number1 = ref(0)
    const number2 = ref(0)
    const operation = ref('+')

    const result = computed(() => {
      const num1 = parseFloat(number1.value) || 0
      const num2 = parseFloat(number2.value) || 0
      
      switch (operation.value) {
        case '+':
          return num1 + num2
        case '-':
          return num1 - num2
        case '*':
          return num1 * num2
        case '/':
          return num2 !== 0 ? num1 / num2 : 'Erro: Divisão por zero'
        default:
          return 0
      }
    })

    const updateNumber1 = (value) => {
      number1.value = value
    }

    const updateNumber2 = (value) => {
      number2.value = value
    }

    const updateOperation = (value) => {
      operation.value = value
    }

    return {
      number1,
      number2,
      operation,
      result,
      updateNumber1,
      updateNumber2,
      updateOperation
    }
  }
}
</script>

<style scoped>
.card {
  border-radius: 15px;
  background: linear-gradient(145deg, #ffffff 0%, #f8f9fa 100%);
}

.card-body {
  border-radius: 15px;
}
</style>