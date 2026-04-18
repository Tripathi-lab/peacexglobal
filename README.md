<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PeacexGlobal</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
* {
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins', sans-serif;
}

body {
    background:#0a0f1c;
    color:white;
}

/* NAVBAR */
nav {
    display:flex;
    justify-content:space-between;
    padding:20px 50px;
    background:#0a0f1c;
    position:sticky;
    top:0;
}

nav h1 {
    color:#00d4ff;
}

nav a {
    color:white;
    margin-left:20px;
    text-decoration:none;
}

/* HERO */
.hero {
    height:90vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background: linear-gradient(135deg,#0a2a66,#000000);
}

.hero h1 {
    font-size:50px;
}

.hero p {
    margin-top:15px;
    font-size:18px;
    color:#ccc;
}

.btn {
    margin-top:20px;
    padding:12px 25px;
    background:#00d4ff;
    color:black;
    border:none;
    border-radius:25px;
    cursor:pointer;
}

/* SECTION */
section {
    padding:60px 30px;
    max-width:1100px;
    margin:auto;
}

h2 {
    color:#00d4ff;
    margin-bottom:20px;
}

/* CARDS */
.grid {
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card {
    background:#11182d;
    padding:20px;
    border-radius:10px;
    transition:0.3s;
}

.card:hover {
    transform:translateY(-5px);
}

/* FOOTER */
footer {
    text-align:center;
    padding:20px;
    background:#05070f;
    margin-top:30px;
}
</style>

</head>

<body>

<!-- NAVBAR -->
<nav>
<h1>PeacexGlobal</h1>
<div>
<a href="#about">About</a>
<a href="#services">Services</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</div>
</nav>

<!-- HERO -->
<div class="hero">
<div>
<h1>PeacexGlobal</h1>
<p>Geospatial Intelligence | AI | AgriTech | Remote Sensing</p>
<button class="btn" onclick="document.getElementById('services').scrollIntoView()">Explore Services</button>
</div>
</div>

<!-- ABOUT -->
<section id="about">
<h2>About Us</h2>
<p>
PeacexGlobal is a geospatial technology startup focused on agriculture, environment, and land intelligence.
We use satellite data, GIS, and AI to deliver smart and data-driven solutions.
</p>
</section>

<!-- SERVICES -->
<section id="services">
<h2>Our Services</h2>

<div class="grid">

<div class="card">
<h3>🌾 AgriTech</h3>
<p>Crop monitoring, soil analysis, and precision farming solutions.</p>
</div>

<div class="card">
<h3>🛰 GIS & Remote Sensing</h3>
<p>LULC mapping, satellite analysis, and spatial intelligence.</p>
</div>

<div class="card">
<h3>🚁 Drone Mapping</h3>
<p>Land survey, aerial mapping, and data collection.</p>
</div>

<div class="card">
<h3>🌱 Environmental Solutions</h3>
<p>Forest monitoring and climate analysis.</p>
</div>

</div>
</section>

<!-- PROJECTS -->
<section id="projects">
<h2>Projects</h2>

<div class="grid">

<div class="card">
<h3>Uttarkashi LULC</h3>
<p>Satellite-based land use change analysis over 30 years.</p>
</div>

<div class="card">
<h3>Forest Analysis</h3>
<p>Species diversity and high-altitude field study.</p>
</div>

<div class="card">
<h3>Drone Training</h3>
<p>Drone data collection and mapping at IIT Mandi.</p>
</div>

</div>

</section>

<!-- CONTACT -->
<section id="contact">
<h2>Contact</h2>
<p>Email: shubhamtripathi1203@gmail.com</p>
<p>Phone: +91-7018594889</p>
<p>Location: Himachal Pradesh, India</p>
</section>

<footer>
<p>© 2026 PeacexGlobal | All Rights Reserved</p>
</footer>

</body>
</html>
