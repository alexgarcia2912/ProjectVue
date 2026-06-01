<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import ContenedorSomos from './components/ContenedorSomos.vue'
import ContenedorPizza from './components/ContenedorPizza.vue'
import Formulario from './components/Formulario.vue'
import Footer from './components/Footer.vue'

const usuarios = [
  {
    id: crypto.randomUUID(),
    nombre: 'Diego',
    email: 'diego@example.com'
  },
  {
    id: crypto.randomUUID(),
    nombre: 'María',
    email: 'maria@example.com'
  }
]
</script>

<template>
  <Navbar />
  <main>
    <Hero />
    <ContenedorSomos />
    <ContenedorPizza />
  </main>
  <Formulario :usuarios="usuarios" />
  <Footer />
</template>

<style>
/* 
Styles are now in style.css which is imported in main.js.
We can remove any existing styles here to keep it clean.
*/
</style>
