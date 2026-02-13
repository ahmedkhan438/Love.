<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title> Fatima ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Poppins:wght@300;500&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  height: 100vh;
  background: linear-gradient(-45deg, #ff4e50, #ff758c, #ff7eb3, #ffb199);
  background-size: 400% 400%;
  animation: gradientMove 10s ease infinite;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  font-family: 'Poppins', sans-serif;
}

@keyframes gradientMove {
  0% {background-position: 0% 50%;}
  50% {background-position: 100% 50%;}
  100% {background-position: 0% 50%;}
}

.card {
  background: rgba(255, 255, 255, 0.95);
  padding: 50px 40px;
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 20px 50px rgba(0,0,0,0.2);
  backdrop-filter: blur(10px);
  animation: fadeIn 2s ease;
}

@keyframes fadeIn {
  from {opacity: 0; transform: translateY(20px);}
  to {opacity: 1; transform: translateY(0);}
}

h1 {
  font-family: 'Dancing Script', cursive;
  font-size: 42px;
  color: #ff2e63;
  margin-bottom: 15px;
}

p {
  font-size: 18px;
  color: #555;
  margin-bottom: 25px;
}

button {
  padding: 12px 30px;
  border: none;
  border-radius: 30px;
  background: #ff2e63;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s ease;
}

button:hover {
  background: #e6004c;
  transform: scale(1.05);
}

.message {
  margin-top: 20px;
  font-size: 18px;
  color: #d6336c;
  display: none;
}

/* Floating Hearts */
.heart {
  position: absolute;
  bottom: -10px;
  color: rgba(255,255,255,0.7);
  font-size: 20px;
  animation: floatUp 8s linear infinite;
}

@keyframes floatUp {
  0% {
    transform: translateY(0);
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="card">
  <h1> Fatima ❤️</h1>
  <p>You are the most beautiful part of my world.</p>
  <button onclick="showLove()">Click for Love 💕</button>
  <div class="message" id="loveMessage">
    My heart beats only for you Fatima 🌹💖
  </div>
</div>

<script>
function showLove() {
  document.getElementById("loveMessage").style.display = "block";
}

// Generate floating hearts
function createHeart() {
  const heart = document.createElement("div");
  heart.classList.add("heart");
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (Math.random() * 20 + 10) + "px";
  heart.style.animationDuration = (Math.random() * 5 + 5) + "s";
  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 8000);
}

setInterval(createHeart, 400);
</script>

</body>
</html>
