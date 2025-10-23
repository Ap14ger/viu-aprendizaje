<script setup>
import { ref } from 'vue'
import mediasVerdes from './assets/images/socks_green.jpeg'

const product = ref('Socks')
const image = ref(mediasVerdes)

</script>

<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <!-- image goes here -->
         <img v-bind:src="image" alt="medias">
      </div>
      <div class="product-info">
        <h1>{{ product }}</h1>
      </div>
    </div>
  </div>
</template>