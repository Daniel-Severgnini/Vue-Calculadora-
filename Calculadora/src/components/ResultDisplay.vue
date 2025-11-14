<template>
  <div class="result-display">
    <!-- Cálculo -->
    <div class="calculation-section mb-3">
      <h6 class="text-muted mb-2">Cálculo:</h6>
      <div class="display-6 fw-bold text-primary">
        {{ formattedNumber1 }} 
        <span class="operation-symbol">{{ operationSymbol }}</span> 
        {{ formattedNumber2 }}
      </div>
    </div>

    <!-- Resultado -->
    <div class="result-section">
      <h6 class="text-muted mb-2">Resultado:</h6>
      <div 
        class="result-value display-4 fw-bold"
        :class="resultClass"
      >
        {{ formattedResult }}
      </div>
    </div>

    <!-- Detalhes -->
    <div v-if="showDetails" class="details-section mt-4 p-3 bg-light rounded">
      <h6 class="text-muted mb-2">Detalhes:</h6>
      <div class="row text-center">
        <div class="col-4">
          <div class="text-sm text-muted">Número 1</div>
          <div class="fw-semibold">{{ number1 || 0 }}</div>
        </div>
        <div class="col-4">
          <div class="text-sm text-muted">Operação</div>
          <div class="fw-semibold">{{ operationName }}</div>
        </div>
        <div class="col-4">
          <div class="text-sm text-muted">Número 2</div>
          <div class="fw-semibold">{{ number2 || 0 }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'ResultDisplay',
  props: {
    number1: {
      type: [Number, String],
      default: 0
    },
    number2: {
      type: [Number, String],
      default: 0
    },
    operation: {
      type: String,
      default: '+'
    },
    result: {
      type: [Number, String],
      default: 0
    },
    showDetails: {
      type: Boolean,
      default: true
    }
  },
  setup(props) {
    const operationSymbols = {
      '+': '+',
      '-': '−',
      '*': '×',
      '/': '÷'
    }

    const operationNames = {
      '+': 'Adição',
      '-': 'Subtração',
      '*': 'Multiplicação',
      '/': 'Divisão'
    }

    const formattedNumber1 = computed(() => {
      return props.number1 || props.number1 === 0 ? props.number1 : '?'
    })

    const formattedNumber2 = computed(() => {
      return props.number2 || props.number2 === 0 ? props.number2 : '?'
    })

    const operationSymbol = computed(() => {
      return operationSymbols[props.operation] || props.operation
    })

    const operationName = computed(() => {
      return operationNames[props.operation] || 'Operação'
    })

    const formattedResult = computed(() => {
      if (typeof props.result === 'string') {
        return props.result
      }
      return Number.isInteger(props.result) ? props.result : props.result.toFixed(2)
    })

    const resultClass = computed(() => {
      if (typeof props.result === 'string' && props.result.includes('Erro')) {
        return 'text-danger'
      }
      return 'text-success'
    })

    return {
      formattedNumber1,
      formattedNumber2,
      operationSymbol,
      operationName,
      formattedResult,
      resultClass
    }
  }
}
</script>

<style scoped>
.calculation-section {
  border-bottom: 2px dashed #dee2e6;
  padding-bottom: 1rem;
}

.operation-symbol {
  color: #6c757d;
  margin: 0 0.5rem;
}

.result-value {
  transition: all 0.3s ease;
}

.details-section {
  font-size: 0.9rem;
}
</style>