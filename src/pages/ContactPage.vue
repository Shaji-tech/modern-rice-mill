<template>
  <div class="contact-page container page-padding">
    <div class="contact-header">
      <h1>Contact Us</h1>
      <p>Have questions about our rice varieties or bulk orders? Reach out to us!</p>
    </div>

    <div class="contact-grid">
      <div class="info-section">
        <div class="info-item">
          <span class="icon">📍</span>
          <div>
            <h3>Main Mill Location</h3>
            <p>RP Modern Rice Mill,<br>Perumanallur, Tamil Nadu, India</p>
          </div>
        </div>
        <div class="info-item">
          <span class="icon">📞</span>
          <div>
            <h3>Phone</h3>
            <p>+91 90039 48888</p>
          </div>
        </div>
        <div class="info-item">
          <span class="icon">✉️</span>
          <div>
            <h3>Email</h3>
            <p>info@rpmodernricemill.com</p>
          </div>
        </div>
      </div>

      <form class="contact-form" @submit.prevent="handleSubmit">
        <div class="form-group">
          <label>Full Name</label>
          <input type="text" placeholder="Enter your name" required />
        </div>
        <div class="form-group">
          <label>Email Address</label>
          <input type="email" placeholder="Enter your email" required />
        </div>
        <div class="form-group">
          <label>Message</label>
          <textarea rows="5" placeholder="How can we help you?"></textarea>
        </div>
        <button type="submit" class="submit-btn">Send Message</button>
      </form>
    </div>

    <div class="map-container">
      <h3>Find Us on Google Maps</h3>
      <iframe 
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d15664.123456789!2d77.3754!3d11.1685!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTHCsDEwJzA2LjYiTiA3N8KwMjInMzEuNCJF!5e0!3m2!1sen!2sin!4v1620000000000!5m2!1sen!2sin" 
        width="100%" 
        height="450" 
        style="border:0;" 
        allowfullscreen="" 
        loading="lazy">
      </iframe>
    </div>
  </div>
</template>

<script>
export default {
  name: "ContactPage",
  methods: {
    handleSubmit() {
      alert("Thank you for your message! We will get back to you soon.");
    }
  }
};
</script>

<style scoped>
.page-padding { padding: 60px 20px; margin-top: 80px; }
.contact-header { text-align: center; margin-bottom: 50px; }
.contact-header h1 { color: #b22222; font-size: 2.5rem; }

.contact-grid { display: grid; grid-template-columns: 1fr 1.5fr; gap: 50px; }

.info-section { display: flex; flex-direction: column; gap: 30px; }
.info-item { display: flex; gap: 15px; }
.info-item h3 { color: #2e7d32; margin: 0; }

.contact-form { background: #f9f9f9; padding: 30px; border-radius: 12px; }
.form-group { margin-bottom: 20px; }
.form-group label { display: block; margin-bottom: 5px; font-weight: bold; }
.form-group input, .form-group textarea { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 4px; }

.submit-btn { background: #b22222; color: white; border: none; padding: 12px 25px; border-radius: 4px; cursor: pointer; font-weight: bold; width: 100%; }

.map-container { margin-top: 50px; }

@media (max-width: 768px) {
  .contact-grid { grid-template-columns: 1fr; }
}
</style>