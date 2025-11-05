![alt](url)<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aisha Olajumoke | Portfolio</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <nav class="navbar">
      <h1 class="logo">Aisha Olajumoke<span>.</span></h1>
      <ul class="nav-links">
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>

    <div class="hero">
      <h2>Hey, I'm <span>Aisha</span> 👋</h2>
      <p>Enterpreneur| Data Analyst| Tech Enthusiast</p>
      <a href="#projects" class="btn">See My Work</a>
    </div>
  </header>

  <section id="about" class="section">
    <h2>About Me</h2>
    <p>
      I’m an Enterpreneur passionate about technology, Data Visualization, and web development. 
      I enjoy building projects that solve problems and look great doing it.
    </p>
  </section>

  <section id="projects" class="section">
    <h2>Projects</h2>
    <div class="projects-grid">
      <div class="project-card">
        <h3>🛍️Customer shopping behaviour</h3>
        <p>
          A Power Bi project that analyzes customer shopping behavior using data visualization techniques.
  
        </p>
        <a href="#" target="_blank" class="btn-secondary">View on GitHub</a>
      </div>

  

      <div class="project-card">
        <h3>🌟 Personal Portfolio</h3>
        <p>
          A responsive portfolio website to showcase my work and skills, built from scratch with HTML and CSS.
        </p>
        <a href="#" target="_blank" class="btn-secondary">View on GitHub</a>
      </div>
    </div>
  </section>

  <section id="contact" class="section contact">
    <h2>Contact</h2>
    <p>Let’s connect! Feel free to reach out through any of the platforms below.</p>
    <ul>
      <li>📧 <a href="mailto:youremail@example.com">aishaolajumoke1@gmail.com</a></li>
      <li>💻 <a href="https://github.com/jumokeaisha/jumokeaisha.github.io" target="_blank" rel="noopener noreferrer">GitHub</a></li>
    </ul>
  </section>

  <footer>
    <p>© 2025 Aishaolajumoke | Built with ❤️ and GitHub Pages</p>
  </footer>
</body>
</html>






/* -------- GLOBAL STYLES -------- */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg, #f3f6fd, #e0e7ff);
  color: #222;
  scroll-behavior: smooth;
}

h1, h2, h3 {
  color: #1f2937;
}

a {
  text-decoration: none;
  color: inherit;
}

/* -------- NAVBAR -------- */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 10%;
  background: rgba(255, 255, 255, 0.9);
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: #3b82f6;
}

.logo span {
  color: #6366f1;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 25px;
}

.nav-links li a {
  font-weight: 600;
  color: #333;
  transition: color 0.3s ease;
}

.nav-links li a:hover {
  color: #3b82f6;
}

/* -------- HERO -------- */
.hero {
  text-align: center;
  padding: 100px 20px;
  background: linear-gradient(135deg, #6366f1, #3b82f6);
  color: white;
}

.hero h2 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.hero span {
  color: #ffeb3b;
}

.hero .btn {
  display: inline-block;
  margin-top: 20px;
  background: white;
  color: #3b82f6;
  padding: 10px 25px;
  border-radius: 30px;
  font-weight: 600;
  transition: all 0.3s ease;
}

.hero .btn:hover {
  background: #ffeb3b;
  color: #333;
}

/* -------- SECTIONS -------- */
.section {
  padding: 80px 10%;
  text-align: center;
}

.section h2 {
  font-size: 2rem;
  margin-bottom: 30px;
  color: #3b82f6;
}

/* -------- PROJECTS -------- */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 25px;
}

.project-card {
  background: white;
  border-radius: 15px;
  padding: 25px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 18px rgba(0,0,0,0.1);
}

.btn-secondary {
  display: inline-block;
  margin-top: 15px;
  color: #3b82f6;
  font-weight: 600;
  border: 2px solid #3b82f6;
  border-radius: 25px;
  padding: 8px 20px;
  transition: all 0.3s ease;
}

.btn-secondary:hover {
  background: #3b82f6;
  color: white;
}

/* -------- CONTACT -------- */
.contact ul {
  list-style: none;
  padding: 0;
}

.contact li {
  margin: 10px 0;
}

.contact a {
  color: #3b82f6;
  font-weight: 500;
}

/* -------- FOOTER -------- */
footer {
  background: #1f2937;
  color: #fff;
  text-align: center;
  padding: 20px 0;
  font-size: 0.9rem;
  margin-top: 50px;
}
