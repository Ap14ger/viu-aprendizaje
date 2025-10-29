<script setup>
import { ref } from 'vue'
import socksGreenImage from './assets/images/socks_green.jpeg'
import socksBlueImage from './assets/images/socks_blue.jpeg'


const product = ref('Socks')
const image = ref(socksGreenImage)
const inStock = true
  
const details = ref(['50% cotton', '30% wool', '20% polyester'])



const variants = ref([ //para mouseover escojer tipo de color de medias a mostrar
  { id: 2234, color: 'Green', image: socksGreenImage},
  { id: 2235, color: 'Blue', image:socksBlueImage},
])

const updateImage=(variantImage)=>{ image.value=variantImage}


const cart = ref(0)
const addToCart = () => cart.value+=1 //funcion para incrementar cada que se unda el mouse
const deleToCar = () => cart.value-=1
</script>
  
<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart({{ cart }})</div>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">    
        <img v-bind:src="image">
      </div>
      <div class="product-info">
        <h1>{{ product }}</h1>
        <p v-if="inStock">In Stock</p>
        <p v-else>Out of Stock</p>
        <ul>
          <li v-for="detail in details">{{ detail }}</li>
        </ul>
        <!-- el siguiente div permite que al posicionar el mouse en verde o azul traiga esa imagen de medias azules o verdes. -->
        <div class="colores"
          v-for="variant in variants"
          :key="variant.id"
          @mouseover="updateImage(variant.image)">
          {{ variant.color }}
        </div>
        <button class="button" v-on:click="addToCart">Add to Cart</button><!--v-on que escucha los clicks del mouse-->
        <button class="button" v-on:click="deleToCar">Delete to Cart</button><!-- para disminuir lo que hay en el carrito de compras -->
      </div>
    </div>
  </div>
</template>