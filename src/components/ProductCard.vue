<template>
  <div class="col-md-4 col-sm-6 mb-4">
    <div class="card h-100 shadow-sm">
      <div class="card-body">
        <h5 class="card-title">{{ product.name }}</h5>
        <p class="card-text text-muted">{{ product.description }}</p>
        <p class="h5 text-success">{{ product.price }} ₽</p>
        <button 
          class="btn btn-primary w-100 mt-2"
          @click="$emit('add-to-cart', product)"
        >
          🛒 В корзину
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['product'])
defineEmits(['add-to-cart'])
</script>