<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Old Money Boutique | Curated Excellence</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital@0;1&family=Inter:wght@300;400&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; margin: 0; background-color: #f9f8f6; color: #1a1a1a; }
        header { text-align: center; padding: 60px 20px; background-color: white; border-bottom: 1px solid #e0dcd5; }
        .logo { font-family: 'Playfair Display', serif; font-size: 2.8rem; text-transform: uppercase; margin: 0; letter-spacing: 4px; }
        nav { margin-top: 25px; }
        nav a { margin: 0 20px; text-decoration: none; color: #888; text-transform: uppercase; font-size: 0.75rem; letter-spacing: 2px; }
        .hero { max-width: 800px; margin: 80px auto; text-align: center; padding: 0 20px; }
        .hero h2 { font-family: 'Playfair Display', serif; font-style: italic; font-size: 2rem; color: #444; }
        .hero p { line-height: 1.8; color: #666; font-size: 1.1rem; }
        .container { max-width: 1200px; margin: 50px auto; padding: 0 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 40px; }
        .product-card { background: white; padding: 20px; text-align: center; border: 1px solid #eee; }
        .brand-name { text-transform: uppercase; font-size: 0.65rem; letter-spacing: 3px; color: #999; margin-bottom: 10px; }
        .product-image { width: 100%; height: 400px; background-color: #f0f0f0; background-size: cover; background-position: center; margin-bottom: 20px; }
        .product-title { font-family: 'Playfair Display', serif; font-size: 1.3rem; margin: 10px 0; }
        .price { color: #1a1a1a; font-weight: 400; margin-bottom: 20px; }
        .btn-buy { display: inline-block; padding: 12px 30px; background-color: #1a1a1a; color: white; text-decoration: none; font-size: 0.75rem; text-transform: uppercase; letter-spacing: 2px; }
        footer { text-align: center; padding: 60px; font-size: 0.7rem; color: #bbb; letter-spacing: 2px; border-top: 1px solid #eee; margin-top: 100px; }
    </style>
</head>
<body>

<header>
    <h1 class="logo">Old Money Boutique</h1>
    <nav>
        <a href="#">The Collection</a>
        <a href="#">Our Heritage</a>
        <a href="#">Contact</a>
    </nav>
</header>

<section class="hero">
    <h2>Excellence in Silence.</h2>
    <p>We curate the world’s most prestigious heritage brands. A private gallery of timeless style for those who value tradition over trends.</p>
</section>

<div class="container">
    <div class="grid">
        <div class="product-card">
            <p class="brand-name">Loro Piana</p>
            <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1594938298603-c8148c4dae35?auto=format&fit=crop&w=500&q=80');"></div>
            <h3 class="product-title">Cashmere Summer Walk</h3>
            <p class="price">€850.00</p>
            <a href="#" class="btn-buy">Shop Now</a>
        </div>

        <div class="product-card">
            <p class="brand-name">Barbour</p>
            <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1614252235316-8c857d38b5f4?auto=format&fit=crop&w=500&q=80');"></div>
            <h3 class="product-title">Classic Waxed Jacket</h3>
            <p class="price">€390.00</p>
            <a href="#" class="btn-buy">Shop Now</a>
        </div>

        <div class="product-card">
            <p class="brand-name">Ralph Lauren</p>
            <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1624378439575-d8705ad7ae80?auto=format&fit=crop&w=500&q=80');"></div>
            <h3 class="product-title">Oxford Cotton Shirt</h3>
            <p class="price">€120.00</p>
            <a href="#" class="btn-buy">Shop Now</a>
        </div>
    </div>
</div>

<footer>
    &copy; 2026 OLD MONEY BOUTIQUE - CURATED HERITAGE.
</footer>

</body>
</html>
