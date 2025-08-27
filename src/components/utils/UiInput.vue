<script setup>
defineProps({
    placeholder: {
        type: String,
        default: ''
    },
    modelValue: String
})
defineEmits(['update:modelValue'])
</script>

<template>
    <div class="input-group">
        <input type="text" 
            id="docName" 
            required 
            :placeholder="placeholder" 
            :value="modelValue" @input="$emit('update:modelValue', $event.target.value)" 
        />
    </div>
</template>

<style scoped>
.input-group {
  position: relative;
  margin: 20px 0;
}

.input-group input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  outline: none;
  font-size: 16px;
  padding: 8px 0;
  background: transparent;
}

.input-group label {
  position: absolute;
  top: 8px;
  left: 0;
  color: #999;
  font-size: 16px;
  pointer-events: none;
  transition: 0.2s ease all;
}

/* когда поле в фокусе или введен текст */
.input-group input:focus ~ label,
.input-group input:not(:placeholder-shown) ~ label {
  top: -12px;
  font-size: 12px;
  color: #007bff;
}

.input-group input:focus {
  border-bottom: 2px solid #007bff;
}
</style>