<script setup lang="ts">
defineProps<{
  label: string;
  tipo: string;
  modelValue: string | number;
}>();

const emit = defineEmits(["update:modelValue"]);
</script>

<template>
  <div class="mb-3">
    <label class="form-label">
      {{ label }}
    </label>

    <input
      class="form-control"
      :type="tipo"
      :value="modelValue"
      @input="
        emit('update:modelValue', ($event.target as HTMLInputElement).value)
      "
    />
  </div>
</template>
