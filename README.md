# freezy
Web Dawg
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FREEZY Ultra</title>

<!-- Google Login -->
<script src="https://accounts.google.com/gsi/client" async defer></script>

<style>

/* BASIC */
*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
background:#070b1a;
color:white;
font-family:Arial;
overflow-x:hidden;
}

/* NAV */
.navbar{
position:fixed;
top:0;
width:100%;
padding:20px;
background:rgba(0,0,0,0.5);
backdrop-filter:blur(10px);
z-index:999;
text-align:center;
}

.navbar a{
margin:20px;
color:white;
text-decoration:none;
font-weight:bold;
}

/* HERO */
.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
}

/* NEON */
.neon{
font-size:70px;
color:#00f7ff;
text-shadow:
0 0 5px #00f7ff,
0 0 20px #00f7ff,
0 0 40px #00f7ff;
animation: glow 2s infinite alternate;
}

@keyframes glow{
from{opacity:.7}
to{opacity:1}
}

/* PARTICLES CANVAS */
canvas{
position:fixed;
top:0;
left:0;
z-index:-1;
}

/* BUTTON */
.btn{
padding:12px 25px;
border:none;
border-radius:6px;
background:#00f7ff;
color:black;
font-weight:bold;
cursor:pointer;
margin-top:15px;
text-decoration:none;
display:inline-block;
}

section{
padding:90px 20px;
}

.container{
max-width:1100px;
margin:auto;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
gap:25px;
}

.card{
background:#10183a;
padding:25px;
border-radius:12px;
border:1px solid #1a2a7a;
text-align:center;
transition:.3s;
}

.card:hover{
transform:translateY(-6px);
box-shadow:0 0 20px #00f7ff55;
}

.section-title{
text-align:center;
margin-bottom:40px;
color:#00f7ff;
font-size:32px;
}

.footer{
text-align:center;
padding:40px;
background:black;
margin-top:60px;
}

</style>
</head>

<body>

<canvas id="particles"></canvas>

<!-- NAV -->
<div class="navbar">
<a href="#">Home</a>
<a href="#">Apps</a>
<a href="#">AI Tools</a>
<a href="#">FZTOK</a>
<a href="#">Contact</a>
</div>

<!-- HERO -->
<section class="hero">

<h1 class="neon">FREEZY</h1>
<p>Apps • AI Tools • Futuristic Designs • Digital Side Hustles</p>

<a href="#apps" class="btn">Explore Apps</a>

</section>

<!-- LOGIN -->
<section>

<div class="container">

<h2 class="section-title">Login with Google</h2>

<div id="g_id_onload"
data-client_id="YOUR_GOOGLE_CLIENT_ID"
data-context="signin"
data-ux_mode="popup">
</div>

<div class="g_id_signin"
data-type="standard">
</div>

</div>
</section>

<!-- APPS -->
<section id="apps">

<div class="container">

<h2 class="section-title">My Apps</h2>

<div class="grid">

<div class="card">
<h3>Grade 11–12</h3>
<p>Study tools for students</p>

<a href="#" class="btn">Download APK</a>
</div>

<div class="card">
<h3>FREEZY Planner</h3>
<p>Daily productivity system</p>

<a href="#" class="btn">Download APK</a>
</div>

<div class="card">
<h3>FZTOK</h3>
<p>Short video platform</p>

<a href="#" class="btn">Download APK</a>
</div>

</div>
</div>
</section>

<!-- AI TOOLS -->
<section>

<div class="container">

<h2 class="section-title">FREEZY AI Tools</h2>

<div class="grid">

<div class="card">
<h3>AI Video Editor</h3>
<p>Create videos using AI templates</p>
</div>

<div class="card">
<h3>AI Photo Generator</h3>
<p>Generate futuristic images instantly</p>
</div>

<div class="card">
<h3>AI App Builder</h3>
<p>Create apps with AI automation</p>
</div>

</div>
</div>
</section>

<!-- FZTOK SECTION -->
<section>

<div class="container">

<h2 class="section-title">FZTOK Platform</h2>

<div class="card">

<p>
FZTOK is a short-video platform built by FREEZY where creators upload,
watch and monetize videos.
</p>

<a class="btn">Open FZTOK</a>

</div>
</div>
</section>

<!-- BUILD WITH AI -->
<section>

<div class="container">

<h2 class="section-title">Build Apps & Websites With AI</h2>

<div class="grid">

<div class="card">
<h3>Website Builder</h3>
<p>Create full websites using AI prompts.</p>
</div>

<div class="card">
<h3>App Builder</h3>
<p>Convert websites into Android apps instantly.</p>
</div>

<div class="card">
<h3>Code Generator</h3>
<p>Generate HTML, CSS and JavaScript automatically.</p>
</div>

</div>
</div>
</section>

<!-- CONTACT -->
<section>

<div class="container">

<h2 class="section-title">Contact FREEZY</h2>

<div class="card">

<p>WhatsApp: 064 966 1336</p>

<a class="btn" href="https://wa.me/27649661336">Chat on WhatsApp</a>

</div>
</div>
</section>

<footer class="footer">
© FREEZY Ultra 2026
</footer>

<script>

/* FLOATING NEON PARTICLES */

const canvas = document.getElementById("particles");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let particles = [];

for(let i=0;i<80;i++){
particles.push({
x:Math.random()*canvas.width,
y:Math.random()*canvas.height,
size:Math.random()*2,
speedX:Math.random()*1-0.5,
speedY:Math.random()*1-0.5
});
}

function animate(){
ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="#00f7ff";

particles.forEach(p=>{
p.x+=p.speedX;
p.y+=p.speedY;

ctx.beginPath();
ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
ctx.fill();
});

requestAnimationFrame(animate);
}

animate();

</script>

</body>
</html>
