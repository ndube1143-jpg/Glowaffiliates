<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>GlowAffiliates — Beauty You’ll Love</title>
  <style>
    /* RESET & BASE */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { height: 100%; }
    body {
      font-family: "Helvetica Neue", Arial, sans-serif;
      line-height: 1.6;
      color: #333;
      background-color: #fff;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }
    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }

    /* HEADER */
    header {
      text-align: center;
      padding: 2rem 1rem;
      background-color: #fce4ec;
    }
    header h1 { font-size: 2.5rem; color: #e91e63; }
    header p { margin-top: 0.5rem; font-size: 1.05rem; color: #555; }

    /* HERO */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: 3rem 1rem;
      background-color: #fff0f5;
    }
    .hero img {
      width: 80%;
      max-width: 420px;
      border-radius: 20px;
      margin-bottom: 1.25rem;
      opacity: 0;
      transform: translateY(20px);
      animation: fadeInUp 1s ease forwards;
    }
    .hero h2 { font-size: 2rem; color: #e91e63; margin: 0.5rem 0; }
    .hero p { font-size: 1.05rem; color: #666; margin-bottom: 0.75rem; }
    .shop-button {
      display: inline-block;
      background-color: #e91e63;
      color: white;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 30px;
      cursor: pointer;
      font-size: 1rem;
      transition: background-color 0.25s ease, transform 0.2s ease;
    }
    .shop-button:hover { background-color: #c2185b; transform: scale(1.04); }

    /* PRODUCTS GRID */
    .products { padding: 2rem 1rem; text-align: center; }
    .products h2 { color: #e91e63; margin-bottom: 1rem; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.5rem;
      max-width: 1000px;
      margin: 0 auto;
      padding: 0 1rem;
    }
    .product-card {
      background-color: #fff;
      border-radius: 15px;
      box-shadow: 0 6px 18px rgba(0,0,0,0.06);
      padding: 1rem;
      text-align: left;
      opacity: 0;
      transform: translateY(20px);
      animation: fadeInUp 0.8s ease forwards;
    }
    .product-card:nth-child(1) { animation-delay: 0.18s; }
    .product-card:nth-child(2) { animation-delay: 0.34s; }
    .product-card:nth-child(3) { animation-delay: 0.50s; }
    .product-card img { border-radius: 10px; width: 100%; height: auto; display: block; }
    .product-info { padding: 0.6rem 0 0 0; }
    .product-info h3 { margin: 0 0 0.4rem 0; font-size: 1.05rem; color: #222; }
    .product-info p { margin: 0 0 0.8rem 0; color: #666; font-size: 0.95rem; }

    /* SECTIONS */
    section { padding: 2rem 1rem; }
    section h2 { color: #e91e63; margin-bottom: 1rem; text-align: center; }
    .about p { max-width: 720px; margin: 0 auto; color: #555; }
    form { display: flex; flex-direction: column; align-items: center; gap: 0.9rem; }
    input, textarea {
      width: 100%; max-width: 420px;
      padding: 0.85rem; border-radius: 10px; border: 1px solid #dcdcdc; font-size: 1rem;
    }
    button[type="submit"] {
      background-color: #e91e63; color: white; border: none;
      padding: 0.8rem 1.4rem; border-radius: 30px; cursor: pointer;
      transition: background-color 0.25s ease, transform 0.2s ease;
    }
    button[type="submit"]:hover { background-color: #c2185b; transform: scale(1.03); }

    /* DISCLOSURE + FOOTER */
    .disclosure {
      background-color: #fff0f5;
      padding: 1rem;
      text-align: center;
      font-size: 0.9rem;
      color: #555;
    }
    footer {
      background-color: #f8bbd0;
      text-align: center;
      padding: 1.25rem;
      font-size: 0.95rem;
      color: #444;
    }
    footer nav { margin-top: 0.6rem; }
    footer nav a { color: #e91e63; margin: 0 8px; }

    /* RESPONSIVE */
    @media (min-width: 768px) {
      header h1 { font-size: 3rem; }
      .hero { padding: 4rem 1rem; }
      .hero img { max-width: 520px; }
    }

    /* KEYFRAMES */
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform:
