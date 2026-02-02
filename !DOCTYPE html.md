<!DOCTYPE html>  
<html>  
<head>  
<title>Shona 💖</title>  
<meta name="viewport" content="width=device-width, initial-scale=1">  
  
<style>  
body {  
  margin: 0;  
  font-family: Arial, sans-serif;  
  background: radial-gradient(circle at top, #ff4d6d, #1a001f);  
  overflow: hidden;  
  color: white;  
  text-align: center;  
}  
  
.container {  
  position: relative;  
  z-index: 2;  
  margin-top: 40px;  
}  
  
img {  
  width: 280px;  
  border-radius: 20px;  
  border: 4px solid rgba(255,255,255,0.8);  
  box-shadow: 0 20px 40px rgba(0,0,0,0.5);  
}  
  
h1 {  
  font-size: 28px;  
  margin-top: 15px;  
}  
  
#text {  
  font-size: 17px;  
  margin: 15px auto;  
  max-width: 320px;  
  min-height: 60px;  
}  
  
button {  
  padding: 12px 26px;  
  border-radius: 30px;  
  border: none;  
  font-size: 16px;  
  cursor: pointer;  
  margin: 10px;  
  transition: 0.2s;  
}  
  
#yesBtn {  
  background: white;  
  color: #ff1e56;  
  font-weight: bold;  
}  
  
#yesBtn:hover {  
  transform: scale(1.1);  
}  
  
#noBtn {  
  background: #ff1e56;  
  color: white;  
  position: absolute;  
}  
  
.heart {  
  position: fixed;  
  color: rgba(255,255,255,0.7);  
  font-size: 20px;  
  animation: float 6s linear infinite;  
}  
  
@keyframes float {  
  0% { transform: translateY(0) scale(1); opacity: 1; }  
  100% { transform: translateY(-800px) scale(1.8); opacity: 0; }  
}  
</style>  
</head>  
<body>  
  
<div class="container">  
  <img src="shona.jpg" alt="Shona">  
  
  <h1>Shona 💖</h1>  
  <div id="text"></div>  
  
  <h1>Will you be my Valentine? 💘</h1>  
  
  <button id="yesBtn" onclick="yes()">Yes 💖</button>  
  <button id="noBtn" onmouseover="moveNo()">No 😢</button>  
</div>  
  
<script>  
let message = "Shona, from the moment you came into my life, everything felt different 💕 You’re not just special… you’re my favorite person.";  
let i = 0;  
function type() {  
  if (i < message.length) {  
    document.getElementById("text").innerHTML += message.charAt(i);  
    i++;  
    setTimeout(type, 40);  
  }  
}  
type();  
  
function moveNo() {  
  let x = Math.random() * (window.innerWidth - 120);  
  let y = Math.random() * (window.innerHeight - 60);  
  let btn = document.getElementById("noBtn");  
  btn.style.left = x + "px";  
  btn.style.top = y + "px";  
}  
  
function yes() {  
  document.body.innerHTML = `  
  <div style="margin-top:120px;font-size:32px;color:white;">  
    💖 Shona said YES 💖<br><br>  
    <span style="font-size:20px;">You’re officially my Valentine 😍</span><br><br>  
    <span style="font-size:16px;">I promise to make you feel loved, always.</span>  
  </div>`;  
}  
  
setInterval(() => {  
  let heart = document.createElement("div");  
  heart.className = "heart";  
  heart.innerHTML = "💖";  
  heart.style.left = Math.random() * window.innerWidth + "px";  
  heart.style.bottom = "-20px";  
  document.body.appendChild(heart);  
  setTimeout(() => heart.remove(), 6000);  
}, 300);  
</script>  
  
</body>  
</html>  
