<template>
  <div class="home-page">
    <HeroSlider /> 
    
    <div class="container">
       <h2 style="text-align:center; margin: 40px 0;">Welcome to RP Modern Rice Mill</h2>
    </div>

    <BrandSlider /> 
  </div>
</template>

<script>
import HeroSlider from "../components/HeroSlider.vue";
import BrandSlider from "../components/BrandSlider.vue";

export default {
  name: "HomePage",
  components: {
    HeroSlider,
    BrandSlider
  }
};
</script>