<template>
  <div class="mb-4">
    <label class="form-label fw-bold">Категории:</label>
    <div class="d-flex flex-wrap gap-2">
      <button 
        v-for="cat in categories" 
        :key="cat"
        @click="$emit('update:selectedCategory', cat)"
        :class="['btn', selectedCategory === cat ? 'btn-primary' : 'btn-outline-secondary']"
      >
        {{ cat }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps(['categories', 'selectedCategory'])
defineEmits(['update:selectedCategory'])
</script>