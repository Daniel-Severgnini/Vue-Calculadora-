<template>
  <div class="operation-select" :class="customClass">
    <label for="operation" class="form-label fw-semibold text-dark">
      Operação Aritmética
    </label>
    <select
      id="operation"
      :value="modelValue"
      @change="handleChange"
      class="form-select form-select-lg"
    >
      <option value="+">Adição (+)</option>
      <option value="-">Subtração (-)</option>
      <option value="*">Multiplicação (×)</option>
      <option value="/">Divisão (÷)</option>
    </select>
    <div class="form-text text-muted">
      Selecione a operação desejada
    </div>
  </div>
</template>

<script>
export default {
  name: 'OperationSelect',
  props: {
    modelValue: {
      type: String,
      default: '+'
    },
    customClass: {
      type: String,
      default: ''
    }
  },
  emits: ['update:modelValue'],
  methods: {
    handleChange(event) {
      this.$emit('update:modelValue', event.target.value)
    }
  }
}
</script>

<style scoped>
.operation-select select {
  transition: all 0.3s ease;
  cursor: pointer;
}

.operation-select select:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 0.2rem rgba(102, 126, 234, 0.25);
}
</style>