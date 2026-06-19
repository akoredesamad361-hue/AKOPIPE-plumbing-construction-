<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AKOPIPE Plumbing Construction</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#0f0f0f;
    color:#fff;
    line-height:1.6;
}

header{
    background:#111;
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
    box-shadow:0 2px 10px rgba(0,0,0,.4);
}

.navbar{
    max-width:1200px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 20px;
}

.logo{
    display:flex;
    align-items:center;
    gap:12px;
}

.logo.png{
    width:60px;
    height:60px;
    border-radius:50%;
}

.logo h2{
    color:#d4af37;
}

nav ul{
    list-style:none;
    display:flex;
    gap:25px;
}

nav a{
    text-decoration:none;
    color:white;
    transition:.3s;
}

nav a:hover{
    color:#d4af37;
}

.hero{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:100px 20px;
    background:linear-gradient(rgba(0,0,0,.8),rgba(0,0,0,.8)),
    url('https://images.unsplash.com/photo-1504307651254-35680f356dfd');
    background-size:cover;
    background-position:center;
}

.hero-content img{
    width:180px;
    margin-bottom:20px;
}

.hero h1{
    font-size:3rem;
    color:#d4af37;
}

.hero p{
    margin:20px 0;
    font-size:1.2rem;
}

.btn{
    display:inline-block;
    padding:14px 30px;
    background:#d4af37;
    color:#000;
    text-decoration:none;
    border-radius:5px;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    transform:translateY(-3px);
}

section{
    padding:80px 20px;
}

.container{
    max-width:1200px;
    margin:auto;
}

.section-title{
    text-align:center;
    margin-bottom:50px;
}

.section-title h2{
    color:#d4af37;
    font-size:2.5rem;
}

.about{
    text-align:center;
}

.services-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.service-card{
    background:#1a1a1a;
    padding:30px;
    border-radius:10px;
    transition:.3s;
    border:1px solid #333;
}

.service-card:hover{
    transform:translateY(-10px);
    border-color:#d4af37;
}

.service-card h3{
    color:#d4af37;
    margin-bottom:15px;
}

.why-us{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.feature{
    background:#1a1a1a;
    padding:20px;
    border-radius:10px;
    text-align:center;
}

.contact-box{
    background:#1a1a1a;
    padding:40px;
    border-radius:10px;
    text-align:center;
}

.contact-box p{
    margin:15px 0;
}

footer{
    background:#000;
    text-align:center;
    padding:25px;
    border-top:1px solid #222;
}

.whatsapp{
    position:fixed;
    bottom:20px;
    right:20px;
    background:#25D366;
    color:white;
    width:60px;
    height:60px;
    border-radius:50%;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:30px;
    text-decoration:none;
}

@media(max-width:768px){

nav ul{
    gap:12px;
    font-size:14px;
}

.hero h1{
    font-size:2rem;
}

}

</style>
</head>
<body>

<header>
<div class="navbar">

<div class="logo">
<img src="logo.png" alt="AKOPIPE Logo">
<h2>AKOPIPE</h2>
</div>

<nav>
<ul>
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

</div>
</header>

<section class="hero" id="home">
<div class="hero-content">

<img src="logo.png" alt="AKOPIPE Logo">

<h1>AKOPIPE Plumbing Construction</h1>

<p>Premium Plumbing, Conduit & Construction Services</p>

<p><strong>Water Is Life, Talent Is Our Work</strong></p>

<a href="#contact" class="btn">Get Free Quote</a>

</div>
</section>

<section id="about">
<div class="container">

<div class="section-title">
<h2>About Us</h2>
</div>

<div class="about">
<p>
AKOPIPE Plumbing Construction is a trusted plumbing and construction company
serving residential, commercial and industrial clients. We provide quality
installation, maintenance, repairs and construction support services with
professional workmanship and customer satisfaction.
</p>
</div>

</div>
</section>

<section id="services">
<div class="container">

<div class="section-title">
<h2>Our Services</h2>
</div>

<div class="services-grid">

<div class="service-card">
<h3>Plumbing Installation</h3>
<p>Professional water supply and drainage system installation.</p>
</div>

<div class="service-card">
<h3>Pipe Repairs</h3>
<p>Fast repair of leaking, broken and damaged pipes.</p>
</div>

<div class="service-card">
<h3>Commercial Plumbing</h3>
<p>Reliable plumbing solutions for offices, schools and hotels.</p>
</div>

<div class="service-card">
<h3>Water Systems</h3>
<p>Water tanks, pumping systems and borehole connections.</p>
</div>

<div class="service-card">
<h3>Renovation</h3>
<p>Upgrade and modernization of plumbing systems.</p>
</div>

<div class="service-card">
<h3>Construction Support</h3>
<p>Professional plumbing support for construction projects.</p>
</div>

</div>

</div>
</section>

<section>
<div class="container">

<div class="section-title">
<h2>Why Choose Us</h2>
</div>

<div class="why-us">

<div class="feature">✔ Experienced Professionals</div>
<div class="feature">✔ Luxury Quality Standards</div>
<div class="feature">✔ Timely Project Delivery</div>
<div class="feature">✔ Affordable Pricing</div>
<div class="feature">✔ Reliable Service</div>
<div class="feature">✔ Customer Satisfaction</div>

</div>

</div>
</section>

<section id="contact">
<div class="container">

<div class="section-title">
<h2>Contact Us</h2>
</div>

<div class="contact-box">

<p><strong>Phone:</strong> 07049819962</p>

<p><strong>Email:</strong> akoredesamad361@gmail.com</p>

<p><strong>Address:</strong><br>
New Felele Aba Ode,<br>
Soka, Ibadan,<br>
Oyo State, Nigeria
</p>

<a href="tel:07049819962" class="btn">Call Now</a>

</div>

</div>
</section>

<footer>
<p>© 2025 AKOPIPE Plumbing Construction. All Rights Reserved.</p>
</footer>

<a class="whatsapp" href="https://wa.me/2347049819962">💬</a>

</body>
</html>
