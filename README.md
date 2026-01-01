# Fishing-website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Deep Water Fishing</title>
  <link rel="stylesheet" href="style.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
  <header>
    <h1><i class="fas fa-fish"></i> Deep Water Fishing</h1>
    <nav>
      <a href="#home" class="active"><i class="fas fa-home"></i> Home</a>
      <a href="#about"><i class="fas fa-user"></i> About</a>
      <a href="#tips"><i class="fas fa-lightbulb"></i> Tips</a>
      <a href="#gallery"><i class="fas fa-images"></i> Gallery</a>
      <a href="#contact"><i class="fas fa-envelope"></i> Contact</a>
    </nav>
  </header>
  
  <div class="hero" id="home">
    <h2>Explore the Depths of Real Fishing</h2>
    <p>Personal fishing stories, deep water techniques, and unforgettable adventures from the open waters.</p>
    <a href="#about" class="cta-button">Start Exploring <i class="fas fa-arrow-down"></i></a>
  </div>
  
  <section id="about">
    <h3><i class="fas fa-anchor"></i> About Me</h3>
    <p>Welcome to <strong>Deep Water Fishing</strong>. This is my personal fishing space where I share my passion for deep sea and offshore fishing. From quiet mornings on the water to battling powerful fish, every trip is an experience worth sharing.</p>
  </section>
  
  <section id="tips">
    <h3><i class="fas fa-graduation-cap"></i> Fishing Tips</h3>
    <div class="cards">
      <div class="card">
        <h4><i class="fas fa-clock"></i> Best Time to Fish</h4>
        <p>Early mornings and late evenings are the most productive times for deep water fishing.</p>
      </div>
      <div class="card">
        <h4><i class="fas fa-tools"></i> Right Gear</h4>
        <p>Strong rods, quality reels, and deep-diving lures make all the difference offshore.</p>
      </div>
      <div class="card">
        <h4><i class="fas fa-life-ring"></i> Safety First</h4>
        <p>Always check weather conditions and wear a life jacket when fishing in deep waters.</p>
      </div>
    </div>
  </section>
  
  <section id="gallery">
    <h3><i class="fas fa-camera"></i> Gallery</h3>
    <div class="gallery-grid">
      <img src="https://images.unsplash.com/photo-1550950158-8c2cabab5fd2?w=400&fit=crop" alt="Fishing boat">
      <img src="https://images.unsplash.com/photo-1544551763-46a013bb70d5?w-400&fit=crop" alt="Big catch">
      <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=400&fit=crop" alt="Sunset fishing">
      <img src="https://images.unsplash.com/photo-1599580420608-49b8f1c6f1c2?w=400&fit=crop" alt="Fishing gear">
    </div>
  </section>
  
  <section id="contact">
    <h3><i class="fas fa-envelope"></i> Contact Me</h3>
    <form class="contact-form" id="contactForm">
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea placeholder="Your Message" rows="5" required></textarea>
      <button type="submit"><i class="fas fa-paper-plane"></i> Send Message</button>
    </form>
    
    <div class="contact-info">
      <p><i class="fas fa-envelope"></i> Email: <strong>deepwaterfishing@email.com</strong></p>
      <p><i class="fab fa-instagram"></i> Instagram: <strong>@deepwaterfishing</strong></p>
    </div>
  </section>
  
  <footer>
    <p>© 2025 Deep Water Fishing. Built with passion for the ocean. <i class="fas fa-heart"></i></p>
  </footer>
  
  <script src="script.js"></script>
</body>
</html>
