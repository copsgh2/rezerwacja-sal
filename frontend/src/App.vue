<template>
  <nav class="navbar navbar-expand-lg navbar-dark custom-navbar shadow-sm sticky-top">
    <div class="container py-2">
      <router-link class="navbar-brand fw-bolder d-flex align-items-center gap-2" to="/">
        <!-- Ikona kalendarza z Bootstrap Icons -->
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 16 16">
          <path d="M10.854 7.146a.5.5 0 0 1 0 .708l-3 3a.5.5 0 0 1-.708 0l-1.5-1.5a.5.5 0 1 1 .708-.708L7.5 9.793l2.646-2.647a.5.5 0 0 1 .708 0z"/>
          <path d="M3.5 0a.5.5 0 0 1 .5.5V1h8V.5a.5.5 0 0 1 1 0V1h1a2 2 0 0 1 2 2v11a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2V3a2 2 0 0 1 2-2h1V.5a.5.5 0 0 1 .5-.5zM1 4v10a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V4H1z"/>
        </svg>
        SYSTEM SAL<span class="text-info">.IT</span>
      </router-link>
      
      <div class="navbar-nav ms-auto align-items-center">
        <template v-if="!isLogged">
          <router-link class="nav-link fw-semibold" to="/login">Logowanie</router-link>
          <router-link class="btn btn-info text-white fw-bold ms-3 px-4 rounded-pill shadow-sm" to="/register">Rejestracja</router-link>
        </template>
        
        <template v-else>
          <router-link class="nav-link text-white fw-semibold me-3" to="/dashboard">Mój Panel</router-link>
          <button @click="logout" class="btn btn-light text-danger fw-bold px-4 rounded-pill shadow-sm d-flex align-items-center gap-2">
            Wyloguj
          </button>
        </template>
      </div>
    </div>
  </nav>
  
  <div class="container mt-5 mb-5">
    <router-view></router-view>
  </div>
</template>

<script setup>
import { ref, watchEffect } from 'vue';
import { useRouter, useRoute } from 'vue-router';

const router = useRouter();
const route = useRoute();
const isLogged = ref(false);

watchEffect(() => {
  const path = route.path; 
  isLogged.value = !!localStorage.getItem('token');
});

const logout = () => {
  localStorage.removeItem('token');
  isLogged.value = false;
  router.push('/login');
};
</script>

<style>
@import 'bootstrap/dist/css/bootstrap.min.css';
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&display=swap');

body { 
  font-family: 'Nunito', sans-serif;
  background-color: #f4f7fa; 
  color: #334155;
}

/* Nowoczesny pasek nawigacji */
.custom-navbar {
  background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
  backdrop-filter: blur(10px);
}

/* Wygładzenie przejść dla wszystkich przycisków */
.btn {
  transition: all 0.2s ease-in-out;
}
.btn:hover {
  transform: translateY(-2px);
}
</style>