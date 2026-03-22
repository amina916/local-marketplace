<template>
  <div>
    <!-- Шапка -->
    <nav class="navbar navbar-dark bg-success px-3">
      <div class="container-fluid">
        <span class="navbar-brand mb-0 h1">🌱 Локальные продукты</span>
        <button class="btn btn-light" data-bs-toggle="offcanvas" data-bs-target="#cartOffcanvas">
          🛒 Корзина ({{ cartCount }})
        </button>
      </div>
    </nav>

    <!-- Основной контент -->
    <div class="container py-4">
      <h1 class="text-center mb-4">Свежие продукты от местных фермеров</h1>
      
      <!-- Фильтр -->
      <CategoryFilter 
        :categories="categories" 
        :selectedCategory="selectedCategory"
        @update:selectedCategory="selectedCategory = $event"
      />
      
      <!-- Товары -->
      <div class="row">
        <ProductCard 
          v-for="product in filteredProducts" 
          :key="product.id"
          :product="product"
          @add-to-cart="addToCart"
        />
      </div>
    </div>

    <!-- Корзина -->
    <CartSidebar 
      :cartItems="cart" 
      @remove-from-cart="removeFromCart"
    />
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import ProductCard from './components/ProductCard.vue'
import CartSidebar from './components/CartSidebar.vue'
import CategoryFilter from './components/CategoryFilter.vue'

// Данные товаров
const products = ref([
  { id: 1, name: 'Морковь свежая', description: 'Сладкая и хрустящая', price: 120, category: 'Овощи' },
  { id: 2, name: 'Яблоки Гренни Смит', description: 'Кисло-сладкие', price: 200, category: 'Фрукты' },
  { id: 3, name: 'Куриное филе', description: 'Фермерское', price: 450, category: 'Мясо' },
  { id: 4, name: 'Домашний сыр', description: 'Натуральный', price: 350, category: 'Молочное' },
  { id: 5, name: 'Молодой картофель', description: 'Новый урожай', price: 150, category: 'Овощи' },
  { id: 6, name: 'Фермерское молоко', description: '3,2% жирности', price: 90, category: 'Молочное' }
])

// Корзина
const cart = ref([])

// Фильтр
const categories = ref(['Все', 'Овощи', 'Фрукты', 'Мясо', 'Молочное'])
const selectedCategory = ref('Все')

// Фильтрованные товары
const filteredProducts = computed(() => {
  if (selectedCategory.value === 'Все') return products.value
  return products.value.filter(p => p.category === selectedCategory.value)
})

// Количество товаров в корзине
const cartCount = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.quantity, 0)
})

// Добавление в корзину
const addToCart = (product) => {
  const existing = cart.value.find(item => item.id === product.id)
  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
}

// Удаление из корзины
const removeFromCart = (id) => {
  cart.value = cart.value.filter(item => item.id !== id)
}

// Сохранение в localStorage
watch(cart, (newCart) => {
  localStorage.setItem('cart', JSON.stringify(newCart))
}, { deep: true })

// Загрузка из localStorage
const savedCart = localStorage.getItem('cart')
if (savedCart) {
  cart.value = JSON.parse(savedCart)
}
</script>

<style>
body {
  background-color: #f8f9fa;
}
</style>