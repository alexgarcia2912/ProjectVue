<script setup>
defineProps({
  nombre: String,
  email: String,
  comentario: String
})

const emit = defineEmits(['update:nombre', 'update:email', 'update:comentario'])
</script>

<template>
  <fieldset class="fieldset-form">
    <legend class="legend">Información Personal</legend>
    
    <label for="nombre">Nombre</label>
    <input 
      type="text" 
      id="nombre" 
      placeholder="Tu nombre completo" 
      :value="nombre" 
      @input="emit('update:nombre', $event.target.value)" 
    />

    <label for="email">Email</label>
    <input 
      type="email" 
      id="email" 
      placeholder="ejemplo@correo.com" 
      :value="email" 
      @input="emit('update:email', $event.target.value)" 
    />

    <label for="comentario">Comentario</label>
    <textarea 
      id="comentario" 
      placeholder="Escribe tu mensaje aquí..." 
      :value="comentario" 
      @input="emit('update:comentario', $event.target.value)"
      rows="4"
    ></textarea>
  </fieldset>
</template>
