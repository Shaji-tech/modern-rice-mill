<template>
  <div class="products-page container page-padding">
    <!-- Rice Slider Section -->
    <section class="products-slider-section">
      <h2>Our Rice Brands & Varieties</h2>
      <div 
        class="rice-slider" 
        @click="toggleSlider" 
        :class="{ paused: isPaused }"
      >
        <div class="slide-track">
          <div class="slide" v-for="(item, index) in riceVarieties" :key="'a' + index">
            <img :src="item.src" :alt="item.name" class="rice-img" />
            <p class="rice-name">{{ item.name }}</p>
          </div>
          <div class="slide" v-for="(item, index) in riceVarieties" :key="'b' + index">
            <img :src="item.src" :alt="item.name" class="rice-img" />
            <p class="rice-name">{{ item.name }}</p>
          </div>
        </div>
      </div>
      <p class="click-note">Click the slider to {{ isPaused ? 'resume' : 'pause' }}</p>
    </section>

    <hr class="divider" />

    <!-- Branches Section -->
    <section class="branches-section">
      <h2>Our Retail Network (17 Branches)</h2>
      <div class="branches-grid">
        <div class="branch-card" v-for="(branch, index) in branches" :key="index">
          <h4>{{ branch.location }}</h4>
          <p>{{ branch.name }}</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "ProductsPage",
  data() {
    return {
      riceVarieties: [
        { name: "Ponni", src: require('@/assets/ponni.jpg') },
        { name: "IR20", src: require('@/assets/IR20.jpg') },
        { name: "CO 51", src: require('@/assets/CO51.jpg') },
        { name: "Rajabogam", src: require('@/assets/Rajabogam.jpg') },
      ],
      branches: [
        { location: "PERUMANALLUR", name: "RP RICE MUNDY" },
        { location: "KANAKKAMPALAYAM", name: "RP Modern Rice Mill - Retail" },
        { location: "KUNNATHUR", name: "RP Modern Rice Mill Shop - 3" },
        { location: "SAMALLAPURAM", name: "RP RICE MUNDY" },
        { location: "VIJAYAMANAGALAM", name: "RP RICE MUNDY" },
        { location: "MALAYAPALAYAM", name: "RP RICE MUNDY" },
        { location: "PALLAGOUNDENPALAYAM", name: "RP RICE MUNDY" },
        { location: "GETICHIVIYUR", name: "RP RICE MUNDY" },
        { location: "THINGALORE", name: "RP RICE MUNDY" },
        { location: "PERUNDHURAI", name: "RP RICE MUNDY" },
        { location: "VELLERAVELI", name: "RP RICE MUNDY" },
        { location: "SAVAKATTUPALAYAM", name: "RP MODERN RICE MILL - RETAIL" },
        { location: "PANDIYAN NAGAR", name: "RP RICE MUNDY" },
        { location: "THORAVALLUR", name: "RP RICE MUNDY" },
        { location: "CHENGAPALLI", name: "RP MODERN RICE MILL-RETAIL" },
        { location: "VAVIPALAYAM", name: "RP MODERN RICE MILL RETAIL SHOP" },
        { location: "NEGAMAM", name: "RP RICE MUNDY" }
      ],
      isPaused: false
    };
  },
  methods: {
    toggleSlider() {
      this.isPaused = !this.isPaused;
    }
  }
};
</script>

<style scoped>
.page-padding {
  padding: 60px 20px;
  margin-top: 80px;
}

/* Section Titles */
h2 {
  text-align: center;
  color: #b22222;
  margin-bottom: 30px;
  font-family: 'Playfair Display', serif;
}

.divider {
  margin: 50px 0;
  border: 0;
  border-top: 1px solid #eee;
}

/* Rice Slider */
.rice-slider {
  width: 100%;
  overflow: hidden;
  margin-bottom: 20px;
  cursor: pointer;
}

.slide-track {
  display: flex;
  width: calc(300px * 8);
  animation: scroll 15s linear infinite;
}

.rice-slider.paused .slide-track {
  animation-play-state: paused;
}

.slide {
  width: 300px;
  flex-shrink: 0;
  text-align: center;
  margin-right: 20px;
}

.rice-img {
  width: 200px;
  height: 250px;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.rice-name {
  margin-top: 10px;
  font-weight: bold;
  color: #2e7d32;
  font-size: 1rem;
}

.click-note {
  text-align: center;
  font-size: 0.9rem;
  color: #555;
  margin-top: 10px;
}

/* Slider Animation */
@keyframes scroll {
  0% { transform: translateX(0); }
  100% { transform: translateX(calc(-300px * 4 - 20px*4)); }
}

/* Branches Grid */
.branches-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}

.branch-card {
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 8px;
  transition: 0.3s;
}

.branch-card:hover {
  border-color: #2e7d32;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.branch-card h4 {
  color: #2e7d32;
  margin-bottom: 5px;
}
</style>
