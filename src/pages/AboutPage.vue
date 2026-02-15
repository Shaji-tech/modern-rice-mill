<template>
  <div class="about-page">
    <section class="about-hero">
      <div class="overlay"></div>
      <div class="container hero-content">
        <h1>Our Legacy</h1>
        <p>From a small grocery store to a leading modern rice mill.</p>
      </div>
    </section>

    <div class="container main-content">
      <section class="story-grid">
        <div class="text-block">
          <h2 class="section-title">Founders & Vision</h2>
          <p>
            The journey of <strong>RP Modern Rice Mill</strong> began with the vision of 
            <strong>Mr. R. Palanisamy</strong>. He started his career alongside his wife as a 
            small <em>malligai</em> (grocery) store owner, building a foundation of trust within the community.
          </p>
          <p>
            With unwavering dedication, he established <strong>Sri Palani Andavar Rice Mill</strong> in 1985. 
            The transition from retail to production marked a new era in quality rice manufacturing for the region.
          </p>
        </div>
        <div class="image-placeholder">
          <img src="@/assets/ricemill.jpg" alt="Legacy Image" class="rounded-img" />
        </div>
      </section>

      <section class="expansion-section">
        <div class="highlight-card">
          <h3>The Next Generation</h3>
          <p>
            In 2009, the legacy expanded. Mr. R. Palanisamy, together with his two sons, 
            <strong>Mr. P. Gunasekaran</strong> and <strong>Mr. P. Govindasamy</strong>, 
            launched the <strong>RP Modern Rice Mill</strong>. This new venture 
            incorporated state-of-the-art machinery and advanced processing technology.
          </p>
        </div>
      </section>

      <section class="tech-stats">
        <h2 class="section-title">Growth & Capacity</h2>
        <div class="stats-container">
          <div class="stat-card">
            <div class="year">2009</div>
            <div class="capacity">20 Tons / Day</div>
            <p>Initial production capacity with early modern technology.</p>
          </div>
          <div class="arrow">➔</div>
          <div class="stat-card featured">
            <div class="year">2026</div>
            <div class="capacity">40 Tons / Day</div>
            <p>Doubled capacity through strict quality control and technology upgrades.</p>
          </div>
        </div>
      </section>

      <section class="values">
        <div class="value-item">
          <h4>Tradition</h4>
          <p>Preserving the authentic taste and nutritional value of rice varieties like Ponni and Rajabogam.</p>
        </div>
        <div class="value-item">
          <h4>Technology</h4>
          <p>Using modern milling processes to ensure every grain is pure and dust-free.</p>
        </div>
        <div class="value-item">
          <h4>Trust</h4>
          <p>Serving our customers through 17 dedicated retail outlets within a 100km radius.</p>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
/* Hero Header */
.about-hero {
  height: 400px;
  background: url('@/assets/ricemill.jpg') center/cover no-repeat;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
}
.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
}
.hero-content { position: relative; z-index: 1; }
.hero-content h1 { font-family: 'Playfair Display', serif; font-size: 3.5rem; margin-bottom: 10px; }

/* Content Sections */
.main-content { padding: 80px 20px; }
.section-title { 
  font-family: 'Playfair Display', serif; 
  color: #b22222; 
  font-size: 2rem; 
  margin-bottom: 25px; 
}

/* Story Grid */
.story-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  align-items: center;
  margin-bottom: 80px;
}
.text-block p { font-size: 1.1rem; color: #555; margin-bottom: 20px; line-height: 1.8; }
.rounded-img { width: 100%; border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); }

/* Expansion Card */
.expansion-section { margin-bottom: 80px; }
.highlight-card { 
  background: #2e7d32; 
  color: white; 
  padding: 50px; 
  border-radius: 20px; 
  text-align: center;
}
.highlight-card h3 { font-size: 2rem; margin-bottom: 15px; }
.highlight-card p { font-size: 1.2rem; opacity: 0.9; max-width: 800px; margin: 0 auto; }

/* Tech Stats */
.tech-stats { text-align: center; margin-bottom: 80px; }
.stats-container { 
  display: flex; 
  align-items: center; 
  justify-content: center; 
  gap: 30px; 
  margin-top: 40px; 
}
.stat-card { 
  background: #f9f9f9; 
  padding: 30px; 
  border-radius: 15px; 
  width: 280px;
  border: 1px solid #eee;
}
.stat-card.featured { border: 2px solid #b22222; background: #fff; }
.year { font-weight: bold; color: #b22222; font-size: 1.2rem; }
.capacity { font-size: 1.5rem; font-weight: 800; margin: 10px 0; color: #333; }
.arrow { font-size: 2rem; color: #2e7d32; }

/* Values */
.values { 
  display: grid; 
  grid-template-columns: repeat(3, 1fr); 
  gap: 30px; 
  border-top: 1px solid #eee; 
  padding-top: 60px; 
}
.value-item h4 { color: #b22222; font-size: 1.4rem; margin-bottom: 10px; }

@media (max-width: 768px) {
  .story-grid, .stats-container, .values { grid-template-columns: 1fr; flex-direction: column; }
  .arrow { transform: rotate(90deg); }
  .about-hero h1 { font-size: 2.5rem; }
}
</style>