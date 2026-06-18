<template>
  <div class="row justify-center q-pa-md">
    <q-input
      :model-value="modelValue"
      @update:model-value="(val) => $emit('update:modelValue', val)"
      outlined
      rounded
      debounce="300"
      placeholder="Buscar personaje..."
      bg-color="white"
      class="search-input"
    >
      <template #prepend>
        <q-icon name="search" />
      </template>
    </q-input>
  </div>
</template>

<script setup>
defineProps({
  modelValue: { type: String, default: '' },
})
defineEmits(['update:modelValue'])
</script>

<style scoped>
.search-input {
  width: 100%;
  max-width: 480px;
}
</style>
