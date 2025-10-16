<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>S. S Trading</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; }
    header { background: #2E8B57; color: white; padding: 20px; text-align:center; }
    nav a { margin: 0 15px; color:white; text-decoration:none; font-weight:bold; }
    section { padding: 40px 20px; }
    h2 { color: #2E8B57; }
    .services, .gallery { display: flex; flex-wrap: wrap; gap: 20px; }
    .service, .photo { flex: 1 1 200px; border: 1px solid #ccc; padding:20px; border-radius:10px; }
    footer { background:#333; color:white; text-align:center; padding:10px; }
    form input, form textarea { width: 100%; padding:10px; margin:5px 0; border-radius:5px; border:1px solid #ccc; }
    form button { background:#2E8B57; color:white; padding:10px 20px; border:none; border-radius:5px; cursor:pointer; }
    form button:hover { background:#246b45; }
  </style>
</head>
<body>

  <header>
    <h1>S. S Trading</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About Us</a>
      <a href="#services">Services</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="home">
    <h2>Welcome to S. S Trading</h2>
    <p>Your trusted partner in disposal solutions for homes and offices. We handle all types of waste and recycling efficiently.</p>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>S. S Trading is committed to providing fast, safe, and eco-friendly disposal services. Our mission is to keep your space clean and organized.</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <div class="services">
      <div class="service">
        <h3>Residential Disposal</h3>
        <p>Quick and efficient removal of household waste and unwanted items.</p>
      </div>
      <div class="service">
        <h3>Commercial Disposal</h3>
        <p>Reliable disposal services for offices, shops, and commercial spaces.</p>
      </div>
      <div class="service">
        <h3>Recycling Services</h3>
        <p>We sort and recycle materials to reduce environmental impact.</p>
      </div>
      <div class="service">
        <h3>Special Pickup</h3>
        <p>Handling bulky items and special waste on request.</p>
      </div>
    </div>
  </section>

  <section id="gallery">
    <h2>Gallery</h2>
    <div class="gallery">
      <div class="photo"><img src="https://via.placeholder.com/200" alt="Disposal 1"></div>
      <div class="photo"><img src="https://via.placeholder.com/200" alt="Disposal 2"></div>
      <div class="photo"><img src="https://via.placeholder.com/200" alt="Disposal 3"></div>
      <div class="photo"><img src="https://via.placeholder.com/200" alt="Disposal 4"></div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <form action="#" method="post">
      <input type="text" name="name" placeholder="Your Name" required>
      <input type="email" name="email" placeholder="Your Email" required>
      <input type="tel" name="phone" placeholder="Your Phone" required>
      <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
    <p>Email: info@sstrading.com | Phone: +91 9876543210</p>
  </section>

  <footer>
    <p>&copy; 2025 S. S Trading. All rights reserved.</p>
  </footer>

</body>
</html>
