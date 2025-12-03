<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { ref, computed } from 'vue'

const courses = ref([
  {
    id:1,
    title: "Italian Pasta Making",
    chef: "Gordan Ramsay",
    skillLevel: "Expert",
    price: "R1200",
    soldOut: false,
  },
  {
    id: 2,
    title: "French Pastry Basics",
    chef: "Antoine Dubois",
    skillLevel: "Intermediate",
    price: "R699",
    soldOut: false,
  },
  {
    id: 3,
    title: "Sushi Rolling",
    chef: "James Saito",
    skillLevel: "Beginner ",
    price: "R599",
    soldOut: true, 
  },
  {
    id: 4,
    title: "The Ultimate Guide to Sourdough Bread",
    chef: "Maria Lopez",
    skillLevel: "Advanced",
    price: "R799",
    soldOut: false,  
  },
  {
    id: 5,
    title: "Cape Malay Cooking",
    chef: "Amina Patel",
    skillLevel: "Intermediate",
    price: "R650",
    soldOut: false,
  },
  {
    id: 6,
    title: "Vegan Cooking Essentials",
    chef: "Lisa Green",
    skillLevel: "Beginner",
    price: "R550",
    soldOut: false,
  },
])


const cart = ref({})


function parsePrice(priceStr) {
  return Number(String(priceStr).replace(/[^\d.-]/g, "")) || 0
}

function addToCart(courseId) {
  const course = courses.value.find(c => c.id === courseId)
  if (!course || course.soldOut) return // prevent adding sold-out classes
  cart.value[courseId] = (cart.value[courseId] || 0) + 1
}

function removeFromCart(courseId) {
  if (!cart.value[courseId]) return
  cart.value[courseId]--
  if (cart.value[courseId] <= 0) delete cart.value[courseId]
}

function setQuantity(courseId, qty) {
  qty = Number(qty) || 0
  if (qty <= 0) {
    delete cart.value[courseId]
  } else {
    cart.value[courseId] = Math.floor(qty)
  }
}

const cartCount = computed(() =>
  Object.values(cart.value).reduce((sum, q) => sum + q, 0)
)

const cartItems = computed(() =>
  Object.keys(cart.value).map((idStr) => {
    const id = Number(idStr)
    const course = courses.value.find((c) => c.id === id)
    const qty = cart.value[id] || 0
    const unitPrice = parsePrice(course.price)
    return {
      id,
      title: course.title,
      chef: course.chef,
      unitPrice,
      priceLabel: course.price,
      qty,
      subtotal: unitPrice * qty,
    }
  })
)

const totalPrice = computed(() =>
  cartItems.value.reduce((s, item) => s + item.subtotal, 0)
)
</script>

<template>
  <RouterView />
  <header class="welcome">
    <h1>🍲 Cooking Masterclass 🍲</h1>
  
    <section class="cart-panel">
    <h3>Your Cart</h3>
    <div v-if="cartItems.length === 0">Your cart is empty.</div>
    <div v-else>
      <ul>
        <li v-for="item in cartItems" :key="item.id" class="cart-item">
          <div class="cart-item-info">
            <strong>{{ item.title }}</strong>
            <div class="cart-item-meta">{{ item.priceLabel }} •  {{ item.chef }}</div>
          </div>
          <div class="cart-controls">
            <button @click="removeFromCart(item.id)">−</button>
            <input
              type="number"
              min="0"
              :value="item.qty"
              @input="setQuantity(item.id, $event.target.value)"
              style="width:60px; text-align:center"
            />
            <button @click="addToCart(item.id)">+</button>
          </div>
          <div class="cart-subtotal">R{{ item.subtotal }}</div>
        </li>
      </ul>
      <div class="cart-summary">
        <strong>Total:</strong> R{{ totalPrice }}
      </div>
    </div>
  </section>

  </header>

  <div class="course-catalog">
    <div
      class="card"
      v-for="course in courses"
      :key="course.id"
    >
      <div class="card-info">
        <h2 class="title">{{ course.title }}</h2>
        <p class="course-info"><strong>Chef:</strong> {{ course.chef }}</p>
        <p class="course-info"><strong>Skill Level:</strong> {{ course.skillLevel }}</p>
        <p class="course-info"><strong>Price:</strong> {{ course.price }}</p>

        <!-- sold out badge + disabled button -->
        <span class="sold-badge" v-if="course.soldOut">Sold Out</span>
        <button
          class="addBtn"
          @click="addToCart(course.id)"
          :disabled="course.soldOut"
          :title="course.soldOut ? 'This class is sold out' : 'Add to cart'"
        >
          Add To Cart
        </button>
      </div>
    </div>
  </div>

  
</template>

<style>


.welcome {
    background-color: #5d4c0ac7;
    padding: 20px;
    text-align: center;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.course-catalog {
    display: flex;
    flex-wrap: wrap;
    gap: 40px;
    justify-content: center;
    padding: 20px;
}

.card {
    background-color: #f9f9f9;
    border: 1px solid #ddd;
    border-radius: 8px;
    width: 80%;
    max-width: 600px;
    margin-bottom: 20px;
    padding: 20px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.cta-button {
    display: inline-block;
    padding: 10px 15px;
    background-color: #21c521;
    color: white;
    text-decoration: none;
    border-radius: 4px;
    margin-top: 10px;
}

.card-info {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
  background-color: #ae871d;
}

.addBtn {
  background-color: #159615;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 4px;
  cursor: pointer;
}

.addBtn:hover {
  background-color: #0e890e;
} 

.cart {
  float: right;
  font-size: 24px;
  margin-top: -40px;
  margin-right: 20px;
}


.cart-panel {
  width: 80%;
  max-width: 800px;
  margin: 0 auto 40px;
  background: #ffffff69;
  padding: 12px 16px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.cart-item-info {
  flex: 1 1 50%;
}

.cart-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 0 0 auto;
}

.cart-subtotal {
  width: 100px;
  text-align: right;
  flex: 0 0 100px;
}

.cart-summary {
  text-align: right;
  margin-top: 12px;
  font-size: 18px;
}

.addBtn[disabled] {
  opacity: 0.5;
  cursor: not-allowed;
}

.sold-badge {
  display: inline-block;
  background: #c43e3e;
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  margin-right: 8px;
}
</style>

