<template>
  <div class="number-input" :class="customClass">
    <label :for="inputId" class="form-label fw-semibold text-dark">
      {{ label }}
    </label>
    <input
      :id="inputId"
      type="number"
      :value="modelValue"
      @input="handleInput"
      placeholder="Digite um número"
      class="form-control form-control-lg"
    />
    <div v-if="hint" class="form-text text-muted">
      {{ hint }}
    </div>
  </div>
</template>

<script>
export default {
  name: 'NumberInput',
  props: {
    modelValue: {
      type: [Number, String],
      default: 0
    },
    label: {
      type: String,
      required: true
    },
    customClass: {
      type: String,
      default: ''
    },
    hint: {
      type: String,
      default: ''
    }
  },
  emits: ['update:modelValue'],
  data() {
    return {
      inputId: `number-input-${Math.random().toString(36).substr(2, 9)}`
    }
  },
  methods: {
    handleInput(event) {
      this.$emit('update:modelValue', event.target.value)
    }
  }
}
</script>

<style scoped>
.number-input input {
  transition: all 0.3s ease;
}

.number-input input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 0.2rem rgba(102, 126, 234, 0.25);
}
</style>