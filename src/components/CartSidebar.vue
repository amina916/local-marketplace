<template>
  <div class="offcanvas offcanvas-end" tabindex="-1" id="cartOffcanvas">
    <div class="offcanvas-header">
      <h5 class="offcanvas-title">Корзина</h5>
      <button type="button" class="btn-close" data-bs-dismiss="offcanvas"></button>
    </div>
    <div class="offcanvas-body">
      <div v-if="cartItems.length === 0" class="text-center text-muted">
        Корзина пуста
      </div>
      <div v-else>
        <div v-for="item in cartItems" :key="item.id" class="d-flex justify-content-between mb-3">
          <div>
            <div class="fw-bold">{{ item.name }}</div>
            <div class="text-muted">{{ item.price }} ₽</div>
          </div>
          <div class="d-flex align-items-center gap-2">
            <span>× {{ item.quantity }}</span>
            <button class="btn btn-sm btn-outline-danger" @click="$emit('remove-from-cart', item.id)">🗑️</button>
          </div>
        </div>
        <hr>
        <div class="d-flex justify-content-between fw-bold">
          <span>Итого:</span>
          <span>{{ total }} ₽</span>
        </div>
        <button class="btn btn-success w-100 mt-3">Оформить заказ</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps(['cartItems'])
defineEmits(['remove-from-cart'])

const total = computed(() => {
  return props.cartItems.reduce((sum, item) => sum + item.price * item.quantity, 0)
})
</script>