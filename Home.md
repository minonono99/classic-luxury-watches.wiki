Welcome to the classic-luxury-watches wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Classic Luxury Watches</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f4f4f4;
      color: #333;
    }
    header {
      background-color: #000;
      color: #fff;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 {
      margin: 0;
      font-size: 28px;
      font-weight: bold;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      margin-left: 20px;
      font-weight: 500;
    }
    .hero {
      background: url('https://images.unsplash.com/photo-1507238691726-5fe492a1cf7d?auto=format&fit=crop&w=1350&q=80') no-repeat center center/cover;
      height: 90vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: white;
    }
    .hero h2 {
      font-size: 48px;
      background: rgba(0, 0, 0, 0.5);
      padding: 20px;
      border-radius: 10px;
    }
    .featured {
      padding: 60px 40px;
      background-color: white;
      text-align: center;
    }
    .featured h3 {
      font-size: 32px;
      margin-bottom: 40px;
    }
    .products {
      display: flex;
      justify-content: space-around;
      flex-wrap: wrap;
    }
    .product {
      background: #fafafa;
      padding: 20px;
      margin: 15px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      width: 300px;
      transition: transform 0.3s;
    }
    .product:hover {
      transform: scale(1.03);
    }
    .product img {
      max-width: 100%;
      border-radius: 5px;
    }
    .product h4 {
      margin: 10px 0;
    }
    footer {
      text-align: center;
      padding: 20px;
      background-color: #000;
      color: #fff;
    }
  </style>
</head>
<body>

  <header>
    <h1>Classic Luxury Watches</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#">Collections</a>
      <a href="#">About</a>
      <a href="#">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Timeless Elegance, Redefined</h2>
  </section>

  <section class="featured">
    <h3>Featured Watches</h3>
    <div class="products">
      <div class="product">
        <img src="https://images.unsplash.com/photo-1546884887-8b2c6c2a5a67?auto=format&fit=crop&w=500&q=60" alt="Watch 1">
        <h4>Classic Chronograph</h4>
        <p>$2,495</p>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=500&q=60" alt="Watch 2">
        <h4>Elegant Leather</h4>
        <p>$1,850</p>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=500&q=60" alt="Watch 3">
        <h4>Modern Minimalist</h4>
        <p>$3,200</p>
      </div>
    </div>
  </section>

  <footer>
    &copy; 2025 Classic Luxury Watches. All rights reserved.
  </footer>

</body>
</html>
