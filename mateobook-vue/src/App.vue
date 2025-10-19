<template>
  <div>
    <HeaderComponent />

    <main class="layout">
      <SidebarComponent />

      <section class="main-content">
        <nav>
          <RouterLink to="/muro" class="nav-link">Muro</RouterLink>
          <RouterLink to="/info" class="nav-link">Info</RouterLink>
          <RouterLink to="/photos" class="nav-link">Photos</RouterLink>
          <RouterLink to="/boxes" class="nav-link">Boxes</RouterLink>
        </nav>

        <RouterView />
      </section>
    </main>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HeaderComponent from './components/Header.vue'
import SidebarComponent from './components/Sidebar.vue'
</script>

<style>
.nav-link {
  border: none;
  padding: 6px 10px;
  border-radius: 6px;
  background: #e7f3ff;
  cursor: pointer;
  text-decoration: none;
  color: black;
}

.nav-link.router-link-active {
  background: #e60202;
  color: white;
}
</style>
