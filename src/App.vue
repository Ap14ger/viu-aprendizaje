<script setup>
import { ref } from 'vue'
import socksGreenImage from './assets/images/socks_green.jpeg'

const product = ref('Socks')
const image = ref(socksGreenImage)
const inventory= ref(200) //cuando hay producto en stock
const onSale =ref(true) // en oferta si es verdadero 

</script>
  
<template>
  <div class="nav-bar"></div>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">    
        <img v-bind:src="image">
      </div>
      <div class="product-info">
        <h1>{{ product }}</h1>
        <div><!--condicionales si hay o no en stock o hay poco-->
        <p v-if="inventory > 10">In Stock</p>
        <p v-else-if="inventory<=10 && inventory > 0">Almos sold out</p>
        <p v-else>Out of Stock</p>
        </div>
        <div><!--En oferta condicional si hay mayor a 200 si hay ofertas -->

          <p v-if="onSale && inventory >=200">En oferta</p>
          <p v-else>No hay ofertas</p>
        </div>
      </div>
    </div>
  </div>
</template>