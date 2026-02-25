<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flower Shop</title>
  <style>
    body{
      margin:0;
      font-family:Arial, sans-serif;
      background:#fffafc;
    }
    header{
      background:#ff6f91;
      color:white;
      padding:15px 40px;
      display:flex;
      justify-content:space-between;
      align-items:center;
    }
    header a{
      color:white;
      text-decoration:none;
      margin-left:20px;
      font-weight:bold;
    }
    .hero{
      height:70vh;
      background:url(https://njoopebrudlozqqjjgjr.supabase.co) center/cover no-repeat;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      color:gray;
    }
    .hero h1{font-size:48px;}
    .section{padding:50px; text-align:center;}
    .products{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:30px;
    }
    .card{
      background:white;
      border-radius:10px;
      box-shadow:0 5px 15px rgba(0,0,0,0.1);
      overflow:hidden;
    }
    .card img{width:100%; height:220px; object-fit:cover;}
    .card div{padding:15px;}
    footer{
      background:#ff6f91;
      color:white;
      text-align:center;
      padding:15px;
    }
  </style>
</head>
<body>

<header>
  <h2>Bloom & Bliss</h2>
  <nav>
    <a href="#">Home</a>
    <a href="#flowers">Flowers</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <div>
    <h1>Fresh Flowers for Every Occasion</h1>
    <p>Beautiful flowers delivered with love 🌸</p>
  </div>
</section>

<section class="section" id="flowers">
  <h2>Our Flowers</h2>
  <div class="products">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1490750967868-88aa4486c946">
      <div>
        <h3>Rose Bouquet</h3>
        <p>Price: ₹899</p>
      </div>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93">
      <div>
        <h3>Tulips</h3>
        <p>Price: ₹699</p>
      </div>
    </div>
    <div class="card">
      <img src="https://images.unsplash.com/photo-1519682337058-a94d519337bc">
      <div>
        <h3>Mixed Bouquet</h3>
        <p>Price: ₹999</p>
      </div>
    </div>
  </div>
</section>

<section class="section" id="about">
  <h2>About Us</h2>
  <p>We provide fresh and beautiful flowers for birthdays, weddings, and special moments.</p>
</section>

<footer id="contact">
  <p>© 2026 Bloom & Bliss Flower Shop</p>
</footer>

</body>
</html>
