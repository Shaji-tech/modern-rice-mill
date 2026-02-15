<template>
  <div class="slider-container">
    <div class="slider">
      <div class="slide-track">
        <div class="slide" v-for="(img, index) in sliderImages" :key="'a' + index">
          <img :src="img.src" :alt="img.name" class="brand-img" />
          <p class="brand-name">{{ img.name }}</p>
        </div>
        <div class="slide" v-for="(img, index) in sliderImages" :key="'b' + index">
          <img :src="img.src" :alt="img.name" class="brand-img" />
          <p class="brand-name">{{ img.name }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "BrandSlider",
  data() {
    return {
      sliderImages: [
        { name: "Annai Rice", src: require("@/assets/Annai.png") },
        { name: "RP Brand", src: require("@/assets/RP.png") },
        { name: "Palani Andavar", src: require("@/assets/Palani.png") }
      ]
    };
  }
};
</script>

<style scoped>
.slider-container {
  width: 100%;
  padding: 40px 0;
  background: #fff;
  overflow: hidden;
}

.slider {
  margin: auto;
  position: relative;
  width: 100%;
}

.slide-track {
  display: flex;
  width: calc(300px * 6); /* Width of one slide * total number of slides */
  animation: scroll 15s linear infinite;
}

.slide {
  width: 300px;
  text-align: center;
  flex-shrink: 0;
}

.brand-img {
  width: 200px;
  height: 250px;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.brand-name {
  margin-top: 15px;
  font-weight: bold;
  color: #2e7d32;
}

@keyframes scroll {
  0% { transform: translateX(0); }
  100% { transform: translateX(calc(-300px * 3)); } /* Moves by the number of original images */
}

.slider:hover .slide-track {
  animation-play-state: paused;
}
</style>