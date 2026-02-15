<template>
  <header class="header">
    <div class="container nav-container">
      <router-link to="/" class="brand">
        <img src="@/assets/Logo.png" alt="RP Logo" class="logo" />
        <div class="title-group">
          <h1 class="title">RP Modern Rice Mill</h1>
          <span class="tagline">Quality Since 1985</span>
        </div>
      </router-link>

      <nav class="nav">
        <router-link to="/" active-class="active-link">Home</router-link>
        <router-link to="/about" active-class="active-link">About Us</router-link>
        <router-link to="/products" active-class="active-link">Products</router-link>
        <router-link to="/contact" active-class="active-link">Contact</router-link>
      </nav>

      <div class="menu-icon" @click="showMenu = !showMenu">
        <span>{{ showMenu ? '✕' : '☰' }}</span>
      </div>
    </div>

    <transition name="slide">
      <div v-if="showMenu" class="mobile-menu">
        <router-link @click="showMenu = false" to="/">Home</router-link>
        <router-link @click="showMenu = false" to="/about">About Us</router-link>
        <router-link @click="showMenu = false" to="/products">Products</router-link>
        <router-link @click="showMenu = false" to="/contact">Contact</router-link>
      </div>
    </transition>
  </header>
</template>

<script>
export default {
  data() { return { showMenu: false }; }
};
</script>

<style scoped>
.header {
  position: fixed;
  top: 0; width: 100%;
  background: #ffffff;
  box-shadow: 0 2px 15px rgba(0,0,0,0.1);
  z-index: 1000;
}
.nav-container {
  height: 80px; display: flex; justify-content: space-between; align-items: center;
}
.brand { display: flex; align-items: center; gap: 12px; text-decoration: none; }
.logo { width: 50px; height: auto; }
.title { font-family: 'Playfair Display', serif; font-size: 22px; color: #b22222; margin: 0; }
.tagline { font-size: 10px; color: #2e7d32; text-transform: uppercase; letter-spacing: 1px; }

.nav { display: flex; gap: 25px; }
.nav a { text-decoration: none; color: #333; font-weight: 500; transition: 0.3s; padding-bottom: 5px; }
.nav a:hover, .active-link { color: #b22222; border-bottom: 2px solid #b22222; }

.menu-icon { display: none; font-size: 24px; cursor: pointer; color: #b22222; }
.mobile-menu {
  position: absolute; top: 80px; left: 0; width: 100%;
  background: white; display: flex; flex-direction: column; padding: 20px; gap: 15px; border-top: 1px solid #eee;
}

@media (max-width: 768px) {
  .nav { display: none; }
  .menu-icon { display: block; }
}
</style>
