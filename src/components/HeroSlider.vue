<template>
  <div class="hero-slider">
    <div class="slides" :style="{ transform: `translateX(-${currentSlide * 100}%)` }">
      <div class="slide" v-for="(image, index) in heroImages" :key="index">
        <div class="overlay"></div>
        <img :src="image.src" class="bg-image" />
        <div class="hero-content">
          <h2>{{ image.title }}</h2>
          <p>{{ image.subtitle }}</p>
          <router-link to="/products" class="cta-btn">Explore More</router-link>
        </div>
      </div>
    </div>
    <div class="dots">
      <span v-for="(_, i) in heroImages" :key="i" :class="['dot',{active:currentSlide===i}]" @click="currentSlide=i"></span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      currentSlide: 0,
      heroImages: [
        { src: require('@/assets/ricemill.jpg'), title:"Premium Quality Rice", subtitle:"Delivering Purity since 1985" },
        { src: require('@/assets/Slide0.jpg'), title:"Modern Technology", subtitle:"Advanced milling for finest texture" },
        { src: require('@/assets/Slide1.jpg'), title:"17+ Retail Outlets", subtitle:"Serving the community far and wide" }
      ]
    }
  },
  mounted() {
    setInterval(()=>{ this.currentSlide=(this.currentSlide+1)%this.heroImages.length }, 5000);
  }
}
</script>

<style scoped>
.hero-slider { position:relative; height:600px; overflow:hidden; background:#000; }
.slides { display:flex; height:100%; transition:transform 0.8s ease-in-out; }
.slide { min-width:100%; height:100%; position:relative; display:flex; align-items:center; justify-content:center; }
.bg-image { position:absolute; width:100%; height:100%; object-fit:cover; }
.overlay { position:absolute; inset:0; background:rgba(0,0,0,0.4); z-index:1; }
.hero-content { position:relative; z-index:2; text-align:center; color:#fff; padding:0 20px; }
.hero-content h2 { font-family:'Playfair Display', serif; font-size:52px; margin-bottom:15px; }
.hero-content p { font-size:18px; margin-bottom:30px; opacity:0.9; }
.cta-btn { background:#b22222; color:white; padding:14px 35px; border-radius:50px; text-decoration:none; font-weight:600; transition:0.3s; }
.cta-btn:hover { background:#2e7d32; }
.dots { position:absolute; bottom:30px; width:100%; display:flex; justify-content:center; gap:10px; z-index:3; }
.dot { width:12px; height:12px; background:rgba(255,255,255,0.5); border-radius:50%; cursor:pointer; transition:0.3s; }
.dot.active { width:30px; border-radius:10px; background:#fff; }
@media(max-width:768px){ .hero-slider{height:450px;} .hero-content h2{font-size:32px;} }
</style>
