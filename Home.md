<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mehedi Hasan - Portfolio</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --bg-color-dark: black;
      --bg-color-light: #f9f9f9;
      --text-dark: white;
      --text-light: #121212;
      --accent-color: #ff4b5c;
      --skill-bg: #ff4b5c;
      --fb-color: #1877f2;
      --gmail-color: #d44638;
      --wa-color: #25d366;
    }
    body {
      font-family: 'Arial', sans-serif;
      margin: 0;
      padding: 0;
      background: var(--bg-color-dark);
      color: var(--text-dark);
      transition: background 0.5s, color 0.5s;
    }
    body.light-mode {
      background: var(--bg-color-light);
      color: var(--text-light);
    }
    .container {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      text-align: center;
      padding: 50px 20px;
    }
    img.profile {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      margin-bottom: 20px;
      border: 3px solid var(--accent-color);
      animation: float 4s ease-in-out infinite;
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    h1 {
      font-size: 3em;
      background: linear-gradient(90deg, #ff4b5c, #f9cb28, #1db954);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.2em;
      animation: floatText 6s ease-in-out infinite;
    }
    @keyframes floatText {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    .typing {
      border-right: 2px solid var(--accent-color);
      white-space: nowrap;
      overflow: hidden;
      width: 22ch;
      animation: typing 4s steps(22), blink 0.5s step-end infinite alternate;
      margin-bottom: 20px;
      font-size: 1.2em;
    }
    @keyframes typing { from { width: 0 } to { width: 22ch } }
    @keyframes blink { 50% { border-color: transparent } }
    .skills {
      margin-top: 1em;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
    }
    .skills span {
      display: inline-block;
      background: var(--skill-bg);
      color: #fff;
      padding: 5px 12px;
      margin: 5px;
      border-radius: 20px;
      font-size: 0.9em;
      transition: transform 0.3s;
    }
    .skills span:hover { transform: scale(1.2); }
    .social-icons {
      margin-top: 30px;
    }
    .social-icons a {
      color: var(--text-dark);
      font-size: 2em;
      margin: 0 15px;
      transition: transform 0.3s, color 0.3s;
    }
    .social-icons a:hover { transform: scale(1.3) translateY(-5px); }
    body.light-mode .social-icons a { color: var(--text-light); }
    .facebook:hover { color: var(--fb-color); }
    .gmail:hover { color: var(--gmail-color); }
    .whatsapp:hover { color: var(--wa-color); }
    .mode-switch {
      position: fixed;
      top: 20px;
      right: 20px;
      background: var(--accent-color);
      color: #fff;
      border: none;
      padding: 10px 15px;
      border-radius: 25px;
      cursor: pointer;
      font-weight: bold;
      z-index: 100;
      transition: background 0.3s;
    }
    .mode-switch:hover { background: #ff2e3d; }
    /* About Section */
    .about {
      padding: 50px 20px;
      max-width: 800px;
      margin: auto;
      line-height: 1.6;
    }
    .about h2 {
      font-size: 2em;
      margin-bottom: 20px;
      color: var(--accent-color);
    }
    @media screen and (max-width: 600px) {
      h1 { font-size: 2.2em; }
      .typing { width: 18ch; font-size: 1em; }
      img.profile { width: 120px; height: 120px; }
      .social-icons a { font-size: 1.5em; margin: 0 10px; }
    }
  </style>
</head>
<body>
  <button class="mode-switch">Toggle Mode</button>
  <div class="container">
    <img src="https://drive.google.com/uc?export=download&id=10FGA5rWOKtv9fihfNcTKjRMfFU3V20nN" alt="Mehedi Hasan" class="profile">
    <h1>Mehedi Hasan</h1>
    <div class="typing">Programmer | Tech Enthusiast</div>
    <div class="skills">
      <span>Python</span>
      <span>HTML</span>
      <span>CSS</span>
      <span>JavaScript</span>
    </div>
    <div class="social-icons">
      <a href="https://www.facebook.com/t.mehedi2025" target="_blank" class="facebook"><i class="fab fa-facebook"></i></a>
      <a href="mailto:mahimsarkar790@gmail.com" class="gmail"><i class="fas fa-envelope"></i></a>
      <a href="https://wa.me/8801576512104" target="_blank" class="whatsapp"><i class="fab fa-whatsapp"></i></a>
    </div>
  </div>
  
  <!-- About Section -->
  <section class="about">
    <h2>About Me</h2>
    <p>
      Hi, I'm <b>Mehedi Hasan</b> 👋<br>
      I am a passionate programmer and tech enthusiast from Bangladesh.  
      I love working with web technologies, creating unique projects, and learning new things every day.  
      My focus is on <b>Python, Web Development, and Creative Coding</b>.  
    </p>
    <p>
      When I'm not coding, I enjoy exploring new tech trends, sharing knowledge, and helping others grow in the world of programming. 🚀
    </p>
  </section>

  <script>
    // Dark/Light Mode Toggle
    document.querySelector(".mode-switch").addEventListener("click", () => {
      document.body.classList.toggle("light-mode");
    });
  </script>
</body>
</html>