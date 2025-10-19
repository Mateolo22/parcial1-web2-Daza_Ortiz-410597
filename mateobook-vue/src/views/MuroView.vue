<template>
  <div class="section active">
    <div class="post-box">
      <textarea placeholder="Escribe algo..."></textarea>
      <div class="actions">
        <button>Enviar</button>
        <button class="share-btn">Compartir</button>
      </div>
    </div>

    <PostComponent
      nombre="Mateo Daza"
      fecha="20 abr"
      mensaje="Mi primer post en MateoBook 😎"
      avatar="https://i.pinimg.com/736x/45/88/56/458856c45fb8da1a3c80ecd0a9bf4193.jpg"
    />
  </div>
</template>

<script setup>
import PostComponent from '../components/Post.vue'
</script>
