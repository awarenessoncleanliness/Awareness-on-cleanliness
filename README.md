
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clean Rivers, Green Future</title>
  <link rel="stylesheet" href="style.css" />
  <script defer src="script.js"></script>
</head>
<body>
  <!-- Navigation -->
  <header>
    <nav class="navbar">
      <div class="logo">🌊 Clean Rivers</div>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About Us</a></li>
        <li><a href="#mission">Our Mission</a></li>
        <li><a href="#get-involved">Get Involved</a></li>
        <li><a href="#gallery">Gallery</a></li>
        <li><a href="#contact">Contact Us</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section id="home" class="hero">
    <div class="hero-content">
      <h1>Let’s come together to clean our rivers and protect our planet.</h1>
      <p class="slogan">“Clean Rivers, Green Future”</p>
      <a href="#get-involved" class="btn">Join the Movement</a>
    </div>
  </section>

  <!-- About Us -->
  <section id="about" class="section">
    <h2>About Us</h2>
    <p>
      Our organization is dedicated to spreading awareness about river cleanliness and the importance of protecting our natural water sources.
      Clean rivers mean healthier ecosystems and a better future for all living beings.
    </p>
  </section>

  <!-- Our Mission -->
  <section id="mission" class="section alt-bg">
    <h2>Our Mission</h2>
    <ul>
      <li>Organize river cleaning drives across communities.</li>
      <li>Educate people about waste management and pollution control.</li>
      <li>Promote sustainable practices that protect nature.</li>
      <li>Empower volunteers to make lasting environmental impact.</li>
    </ul>
  </section>

  <!-- Get Involved -->
  <section id="get-involved" class="section">
    <h2>Get Involved</h2>
    <p>Be part of our mission — volunteer, donate, or spread the word.</p>
    <form id="volunteer-form">
      <input type="text" id="name" placeholder="Your Name" required />
      <input type="email" id="email" placeholder="Your Email" required />
      <textarea id="message" placeholder="How would you like to help?" required></textarea>
      <button type="submit" class="btn">Join Now</button>
    </form>
  </section>

  <!-- Gallery -->
  <section id="gallery" class="section alt-bg">
    <h2>Gallery</h2>
    <div class="gallery-grid">
      <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e" alt="River" />
      <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Volunteers cleaning" />
      <img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6" alt="Nature" />
      <img src="https://images.unsplash.com/photo-1493815793580-41c07f8be6a0" alt="Clean water" />
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <h2>Contact Us</h2>
    <form id="contact-form">
      <input type="text" placeholder="Your Name" required />
      <input type="email" placeholder="Your Email" required />
      <textarea placeholder="Your Message" required></textarea>
      <button type="submit" class="btn">Send Message</button>
    </form>
  </section>

  <footer>
    <p>© 2025 Clean Rivers Initiative | “Save Nature, Save Ourselves.”</p>
  </footer>
</body>
</html>
:root {
  --green: #2e8b57;
  --blue: #00aaff;
  --white: #ffffff;
  --light-bg: #f0fdf4;
  --dark-text: #1c1c1c;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', sans-serif;
}

body {
  background: var(--white);
  color: var(--dark-text);
  scroll-behavior: smooth;
}

header {
  background: rgba(255, 255, 255, 0.9);
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 10;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
}

.logo {
  font-weight: bold;
  font-size: 1.4rem;
  color: var(--green);
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 1.5rem;
}

.nav-links a {
  text-decoration: none;
  color: var(--dark-text);
  font-weight: 500;
  transition: color 0.3s ease;
}

.nav-links a:hover {
  color: var(--green);
}

/* Hero Section */
.hero {
  background: linear-gradient(to bottom right, rgba(0,170,255,0.6), rgba(46,139,87,0.6)), url('https://images.unsplash.com/photo-1523978591478-c753949ff840?auto=format&fit=crop&w=1950&q=80') no-repeat center/cover;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: var(--white);
  padding: 0 1rem;
}

.hero-content {
  animation: fadeIn 2s ease;
}

.hero h1 {
  font-size: 2.5rem;
  max-width: 700px;
  margin-bottom: 1rem;
}

.slogan {
  font-style: italic;
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
}

.btn {
  background: var(--green);
  color: var(--white);
  padding: 0.8rem 1.6rem;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: background 0.3s ease;
}

.btn:hover {
  background: var(--blue);
}

/* Sections */
.section {
  padding: 5rem 2rem;
  text-align: center;
}

.section h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: var(--green);
}

.section p, .section ul {
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.6;
}

.section ul {
  list-style: disc inside;
  text-align: left;
}

.alt-bg {
  background: var(--light-bg);
}

/* Forms */
form {
  margin-top: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-items: center;
}

form input, form textarea {
  width: 100%;
  max-width: 400px;
  padding: 0.8rem;
  border: 1px solid #ccc;
  border-radius: 10px;
}

form textarea {
  height: 100px;
  resize: none;
}

/* Gallery */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.gallery-grid img {
  width: 100%;
  border-radius: 10px;
  transition: transform 0.3s ease;
}

.gallery-grid img:hover {
  transform: scale(1.05);
}

/* Footer */
footer {
  background: var(--green);
  color: var(--white);
  text-align: center;
  padding: 1rem;
}

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Responsive */
@media (max-width: 768px) {
  .nav-links {
    display: none;
  }
}
// Simple scroll fade-in animation
const sections = document.querySelectorAll('.section');

window.addEventListener('scroll', () => {
  const triggerBottom = window.innerHeight * 0.85;
  sections.forEach(section => {
    const sectionTop = section.getBoundingClientRect().top;
    if (sectionTop < triggerBottom) {
      section.style.opacity = '1';
      section.style.transform = 'translateY(0)';
    }
  });
});

// Handle form submission (dummy for now)
document.getElementById('volunteer-form').addEventListener('submit', e => {
  e.preventDefault();
  alert('Thank you for joining! We’ll contact you soon.');
});

document.getElementById('contact-form').addEventListener('submit', e => {
  e.preventDefault();
  alert('Thank you for reaching out!');
});
