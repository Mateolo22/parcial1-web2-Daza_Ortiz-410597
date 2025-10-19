<template>
  <article class="post">
    <img :src="avatar" alt="Usuario" class="avatar" />
    <div>
      <h3>{{ nombre }}</h3>
      <p>{{ fecha }}</p>
      <p>{{ mensaje }}</p>
      <div class="post-actions">
        <button>👍 Me gusta</button>
        <button>💬 Compartir</button>
      </div>
    </div>
  </article>
</template>

<script setup>
defineProps({
  nombre: String,
  fecha: String,
  mensaje: String,
  avatar: String,
})
</script>
