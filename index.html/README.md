<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hamna Manzoor | Web Developer</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif}
  body{background:#fff7f9;color:#333;line-height:1.6}
  header{background:linear-gradient(135deg,#ff6b9d,#ff9a8b);color:white;padding:60px 20px;text-align:center}
  header h1{font-size:42px;margin-bottom:8px}
  header p{font-size:18px;opacity:.95}
  .btn{display:inline-block;background:white;color:#ff6b9d;padding:12px 28px;border-radius:30px;text-decoration:none;font-weight:bold;margin-top:20px;margin-right:10px}
  .btn-dark{background:#2d2d2d;color:white}
  .container{max-width:900px;margin:auto;padding:30px 20px}
  h2{font-size:28px;margin:40px 0 15px;color:#ff6b9d}
  .card{background:white;border:1px solid #ffe0e8;border-radius:16px;padding:22px;margin-bottom:20px;box-shadow:0 5px 15px rgba(0,0,0,0.05)}
  .card h3{font-size:22px;margin-bottom:8px}
  .tag{display:inline-block;background:#ffeef2;color:#ff6b9d;padding:4px 12px;border-radius:20px;font-size:13px;margin:4px 4px 10px 0}
  .card a{color:#ff6b9d;font-weight:bold;text-decoration:none}
  .skills span{display:inline-block;background:#2d2d2d;color:white;padding:8px 16px;border-radius:20px;margin:5px;font-size:14px}
  .price-box{display:grid;grid-template-columns:1fr 1fr 1fr;gap:15px}
  .price{background:#fff;border:2px solid #ffd6e0;border-radius:16px;padding:20px;text-align:center}
  .price b{font-size:24px;color:#ff6b9d}
  footer{background:#2d2d2d;color:white;text-align:center;padding:25px;margin-top:40px}
  @media(max-width:600px){header h1{font-size:32px}.price-box{grid-template-columns:1fr}}
</style>
</head>
<body>

<header>
  <h1>Hi, I'm Hamna Manzoor 👋</h1>
  <p>BSCS Student | Front-End Web Developer</p>
  <p>I create beautiful, responsive & user-friendly websites</p>
  <a class="btn" href="#projects">View My Work</a>
  <a class="btn btn-dark" href="#contact">Hire Me</a>
</header>

<div class="container">
  <h2>About Me</h2>
  <p>Assalam-o-Alaikum! I am a BSCS student at Ghazi University, Dera Ghazi Khan. I love turning ideas into beautiful websites using HTML, CSS & JavaScript. My focus is on clean design, mobile-friendly layout and fast loading websites for small businesses, shops, cafes and personal brands.</p>

  <h2>My Skills</h2>
  <div class="skills">
    <span>HTML5</span><span>CSS3</span><span>JavaScript</span><span>Responsive Design</span><span>GitHub Pages</span><span>Canva Design</span><span>Portfolio Websites</span>
  </div>

  <h2 id="projects">My Projects</h2>

  <div class="card">
    <h3>🌸 Letters and Blooms</h3>
    <span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span>
    <p>A beautiful, aesthetic website for letters & blooms - with soft colors, elegant fonts and a romantic, floral feel. Perfect for small gift / letter businesses.</p>
    <br>
    <a href="https://hamna-hmnx.github.io/letters-and-blooms/" target="_blank">🔗 Live Demo →</a>
  </div>

  <div class="card">
    <h3>☕ Cafe / Restaurant Website</h3>
    <span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">Menu Design</span>
    <p>A modern website for a cafe with menu, prices, location and order button. Great for local businesses in D.G Khan.</p>
    <br>
    <a href="#" target="_blank">🔗 Live Demo Coming Soon</a>
  </div>

  <div class="card">
    <h3>🛍️ Small Business / Shop Website</h3>
    <span class="tag">E-commerce Style</span><span class="tag">Responsive</span>
    <p>Clean product showcase website for boutiques, gift shops and online stores with WhatsApp order button.</p>
    <br>
    <a href="#" target="_blank">🔗 Live Demo Coming Soon</a>
  </div>

  <h2>What I Will Do For You</h2>
  <div class="card">
    <p>✅ 1-Page Business Website<br>
    ✅ Portfolio / Personal Website<br>
    ✅ Landing Page for Product / Shop<br>
    ✅ Mobile Friendly + Fast Loading<br>
    ✅ WhatsApp Button + Google Map<br>
    ✅ Delivery in 2-3 Days</p>
  </div>

  <h2>My Packages</h2>
  <div class="price-box">
    <div class="price"><h3>Basic</h3><b>$10</b><p>1 Page Website<br>Mobile Friendly<br>Delivery 3 Days</p></div>
    <div class="price" style="border-color:#ff6b9d"><h3>Standard ⭐</h3><b>$25</b><p>Up to 3 Pages<br>WhatsApp Button<br>Delivery 2 Days</p></div>
    <div class="price"><h3>Premium</h3><b>$50</b><p>Up to 5 Pages<br>Full Design + SEO<br>Delivery 2 Days</p></div>
  </div>

  <h2 id="contact">Contact Me</h2>
  <div class="card">
    <p>📧 Email: <b>hamna@example.com</b> — <i>(yahan apni real email likh dena)</i></p>
    <p>💬 WhatsApp: <b>+92 3XX XXXXXXX</b> — <i>(yahan apna number likh dena)</i></p>
    <p>📍 Dera Ghazi Khan, Pakistan</p>
    <p>🔗 GitHub: hamna-hmnx</p>
    <br>
    <a href="https://hamna-hmnx.github.io/letters-and-blooms/" class="btn" style="background:#ff6b9d;color:white">See My Work</a>
  </div>
</div>

<footer>
  <p>© 2026 Hamna Manzoor | Made with ❤️ in Pakistan</p>
</footer>

</body>
</html>
