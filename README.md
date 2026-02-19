<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Clean Water Project</title>

<style>

/* ------------------------
   RESET
-------------------------*/
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* ------------------------
   BODY
-------------------------*/
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: #333;
}

/* ------------------------
   STICKY TOP BAR
-------------------------*/
.top-bar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: #1f1b1b;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  z-index: 1000;
  box-shadow: 0 2px 6px rgba(0,0,0,0.3);
}

.top-bar h1 {
  font-size: 22px;
}

.top-bar .btn {
  padding: 10px 25px;
  font-size: 16px;
}

/* Spacer for fixed header */
.spacer {
  height: 80px;
}

/* ------------------------
   BUTTON
-------------------------*/
.btn {
  background: #e06b47;
  color: white;
  padding: 15px 40px;
  font-size: 18px;
  border: none;
  border-radius: 30px;
  cursor: pointer;
}

.btn:hover {
  background: #c45736;
}

/* ------------------------
   HERO SECTION
-------------------------*/
.hero {
  background: linear-gradient(to bottom right, #2b1d1a, #4a2c25);
  color: white;
  text-align: center;
  padding: 120px 20px 80px;
}

.hero h2 {
  font-size: 42px;
  max-width: 800px;
  margin: 0 auto 20px;
}

.hero span {
  color: #f07c59;
}

.hero p {
  max-width: 600px;
  margin: 0 auto;
  color: #ddd;
  font-size: 18px;
}

/* ------------------------
   BIG STAT
-------------------------*/
.big-stat {
  background: linear-gradient(to right, #e06b47, #c45736);
  color: white;
  text-align: center;
  padding: 80px 20px;
}

.big-stat h2 {
  font-size: 48px;
}

.big-stat span {
  color: #ffe0d4;
}

.big-stat p {
  max-width: 700px;
  margin: 20px auto 0;
  font-size: 18px;
}

/* ------------------------
   BEFORE / AFTER
-------------------------*/
.info-section {
  background: #f4f0ec;
  padding: 80px 60px;
}

.cards {
  display: flex;
  justify-content: space-between;
  gap: 40px;
  max-width: 1000px;
  margin: auto;
}

.card {
  background: white;
  padding: 40px;
  border-radius: 10px;
  width: 48%;
}

.card h3 {
  margin-bottom: 20px;
  font-size: 24px;
}

.card p {
  color: #555;
}

/* ------------------------
   STORIES SECTION
-------------------------*/
.stories {
  padding: 80px 60px;
  background: #ffffff;
}

.stories h2 {
  text-align: center;
  font-size: 36px;
  margin-bottom: 50px;
}

.story-cards {
  display: flex;
  gap: 40px;
  max-width: 1100px;
  margin: auto;
}

.story-card {
  background: #f9f6f3;
  padding: 30px;
  border-radius: 12px;
  flex: 1;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}

.story-card img {
  width: 100%;
  border-radius: 12px;
  margin-bottom: 15px;
  height: 200px;
  object-fit: cover;
}

.story-card h3 {
  margin-bottom: 15px;
  font-size: 22px;
}

.story-card p {
  font-size: 16px;
  color: #555;
  margin-bottom: 20px;
}

.story-card a {
  color: #e06b47;
  font-weight: bold;
  text-decoration: none;
}

.story-card a:hover {
  text-decoration: underline;
}

/* ------------------------
   FINAL IMAGE SECTION
-------------------------*/
.story {
  padding: 80px 60px;
  max-width: 1000px;
  margin: auto;
}

.story p {
  font-size: 20px;
  color: #555;
  margin-bottom: 40px;
}

.story img {
  width: 100%;
  border-radius: 20px;
}

/* ------------------------
   FOOTER
-------------------------*/
footer {
  background: #1f1b1b;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 60px;
}

/* ------------------------
   SCROLL FADE ANIMATION
-------------------------*/
.fade-in {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

</style>
</head>

<body>

<div class="spacer"></div>

<header class="top-bar">
  <h1>Clean Water Project</h1>
  <a href="https://www.charitywater.org/donate" target="_blank">

    <button class="btn">Donate $10/mo — Give 3 people clean water every year</button>
  </a>
</header>

<main>

<section class="hero fade-in">
  <h2>
    Be the Reason Someone <span>Drinks Clean Water</span> Today
  </h2>
  <p>
    100% of your donation funds water projects. Join over a million donors
    who have helped bring clean water to millions worldwide.
  </p>
</section>

<section class="big-stat fade-in">
  <h2><span>696 million</span> people lack access to clean water.</h2>
  <p>
    Nearly 1 in 10 people drink contaminated water daily.
    It keeps children out of school and traps communities in poverty.
  </p>
</section>

<section class="info-section fade-in">
  <div class="cards">
    <div class="card">
      <h3>Before Clean Water</h3>
      <p>
        Women and children walk miles daily to collect unsafe water.
        Disease spreads. Education suffers. Poverty continues.
      </p>
    </div>
    <div class="card">
      <h3>After Clean Water</h3>
      <p>
        School attendance rises. Income increases. Health improves.
        Communities gain time, dignity, and opportunity.
      </p>
    </div>
  </div>
</section>

<section class="stories fade-in">
  <h2>Real Stories of Change</h2>

  <div class="story-cards">

    <div class="story-card fade-in">
      <img src="https://images.ctfassets.net/2w85ks0ylymt/1zPOm5GOELV2qI9zYROm1z/c5a4ba99d41824f88fbedd4c2f44ec41/Netra_10.jpeg?w=1120" alt="Students at school with clean water">
      <h3>Netra’s New Dreams</h3>
      <p>
        Clean water transformed education and possibility for Netra and his classmates.
      </p>
      <a href="https://www.charitywater.org/stories/between-heaven-and-earth" target="_blank">
        Read Full Story →
      </a>
    </div>

    <div class="story-card fade-in">
      <img src="https://images.ctfassets.net/2w85ks0ylymt/7xszLN0cNRgd0Dxj3WmHv/9a67346dce02a9830d5bf261c3a9ff94/1_WhcBFi8n50hplKG7YCa7Ag.jpeg?w=1120" alt="Woman carrying water in Africa">
      <h3>Bintou’s Pottery & Hope</h3>
      <p>
        With access to clean water, Bintou now earns income and supports her family.
      </p>
      <a href="https://www.charitywater.org/stories/waiting-for-clean-water" target="_blank">
        Read Full Story →
      </a>
    </div>

    <div class="story-card fade-in">
      <img src="https://images.ctfassets.net/2w85ks0ylymt/3XMsUt71cExVS2cUREwkRt/f8f05261f32c9284208063ba2f5efe1d/1_QteP4xQoYDoc8jPeiEOZ1g.jpeg?w=1120" alt="Village woman smiling">
      <h3>What Helen Taught Us</h3>
      <p>
        Clean water helped Helen build businesses and watch her family thrive.
      </p>
      <a href="https://www.charitywater.org/stories/what-helen-taught-us" target="_blank">
        Read Full Story →
      </a>
    </div>

  </div>
</section>

<section class="story fade-in">
  <p>
    Clean water doesn’t just improve health — it transforms futures.
  </p>
  <img src="https://cdn.greatnonprofits.org/images/uploads/organizations/well-10.jpg" alt="Community celebrating clean water">
</section>

</main>

<footer>
  © 2026 Clean Water Project
</footer>

<script>
  const faders = document.querySelectorAll('.fade-in');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.2 });
  faders.forEach(el => observer.observe(el));
</script>

</body>
</html>
