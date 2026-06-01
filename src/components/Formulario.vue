<script setup>
import { ref } from 'vue'
import Inputs from './Inputs.vue'

defineProps({
  usuarios: Array
})

const nombre = ref('')
const email = ref('')
const comentario = ref('')

const handleSubmit = () => {
  if (nombre.value.trim() === '' || email.value.trim() === '' || comentario.value.trim() === '') {
    alert('Por favor, complete todos los campos.')
    return
  }
  
  if (nombre.value.length > 50) {
    alert('El nombre no puede exceder los 50 caracteres.')
    return
  }

  if (nombre.value.length < 2) {
    alert('El nombre debe tener al menos 2 caracteres.')
    return
  }

  if (!/\S+@\S+\.\S+/.test(email.value)) {
    alert('Por favor, ingrese un correo electrónico válido.')
    return
  }

  if (comentario.value.length > 500) {
    alert('El comentario no puede exceder los 500 caracteres.')
    return
  }

  alert(`Nombre: ${nombre.value}\nEmail: ${email.value}\nComentario: ${comentario.value}`)

  nombre.value = ''
  email.value = ''
  comentario.value = ''
}

const handleReset = () => {
  nombre.value = ''
  email.value = ''
  comentario.value = ''
}
</script>

<template>
  <section id="formulario">
    <h2>Realiza tu pedido</h2>
    <form action="#formulario" method="POST" class="contact-form" @submit.prevent="handleSubmit" @reset.prevent="handleReset">
      <Inputs
        v-model:nombre="nombre"
        v-model:email="email"
        v-model:comentario="comentario"
      />
      <div class="button-container">
        <button class="button-submit" type="submit">Submit</button>
        <button class="button-reset" type="reset">Eliminar</button>
      </div>
    </form>
  </section>
</template>
