<template>
  <footer class="footer">
    <div class="container footer-grid">
      <div class="footer-box">
        <h3>RP Modern Rice Mill</h3>
        <p>Premium rice, 40 tons/day, 17 retail outlets in 100km radius.</p>
      </div>
      <div class="footer-box">
        <h4>Explore</h4>
        <ul>
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/about">Our Story</router-link></li>
          <li><router-link to="/products">Rice Varieties</router-link></li>
          <li><router-link to="/contact">Contact</router-link></li>
        </ul>
      </div>
      <div class="footer-box">
        <h4>Contact</h4>
        <p>📍 Perumanallur, TN</p>
        <p>📞 +91 90039 48888</p>
        <p>✉️ info@rpmodernricemill.com</p>
        <div class="socials"><span>FB</span><span>IG</span><span>WA</span></div>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="container">
        <p>&copy; 2026 RP Modern Rice Mill. Built for Quality & Trust.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer { background: #1b5e20; color: white; padding: 50px 20px 0; }
.footer-grid { display: grid; grid-template-columns: 1.5fr 1fr 1fr; gap: 40px; }
.footer-box h3,h4 { color: #fff; margin-bottom: 20px; font-family: 'Playfair Display', serif; }
.footer-box p { font-size: 14px; opacity: 0.9; }
.footer-box ul { list-style: none; }
.footer-box li { margin-bottom: 10px; }
.footer-box a { color: white; text-decoration: none; opacity: 0.8; transition: 0.3s; }
.footer-box a:hover { opacity: 1; color: #ffeb3b; }
.socials { display: flex; gap: 15px; margin-top: 15px; }
.socials span { cursor: pointer; background: rgba(255,255,255,0.1); padding: 5px 10px; border-radius: 4px; font-size: 12px; }
.footer-bottom { background: #0d3b12; padding: 20px 0; text-align: center; font-size: 13px; border-top: 1px solid rgba(255,255,255,0.05); }
@media(max-width:768px){ .footer-grid{grid-template-columns:1fr;text-align:center;} .socials{justify-content:center;} }
</style>
