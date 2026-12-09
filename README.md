# handcraft
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Shop thoughtfully handcrafted footwear made by skilled artisans." />
  <title>SOLE & SOUL — Handcrafted Footwear</title>

  <style>
    :root {
      --ink: #29251f;
      --muted: #71695e;
      --cream: #f8f5ef;
      --paper: #fffdf9;
      --rust: #a64f32;
      --rust-dark: #843d27;
      --line: #e9e2d8;
      --green: #52624b;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      color: var(--ink);
      background: var(--paper);
      font-family: Arial, Helvetica, sans-serif;
    }

    button,
    a {
      font: inherit;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button {
      cursor: pointer;
    }

    .announcement {
      padding: 10px 20px;
      color: white;
      background: var(--green);
      text-align: center;
      font-size: 0.78rem;
      letter-spacing: 0.08em;
    }

    .site-header {
      position: sticky;
      top: 0;
      z-index: 5;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 7%;
      background: rgba(255, 253, 249, 0.96);
      border-bottom: 1px solid var(--line);
      backdrop-filter: blur(10px);
    }

    .logo {
      font-family: Georgia, "Times New Roman", serif;
      font-size: 1.55rem;
      font-weight: 700;
      letter-spacing: 0.04em;
    }

    .logo span {
      color: var(--rust);
    }

    .nav-links {
      display: flex;
      gap: 30px;
      color: var(--muted);
      font-size: 0.9rem;
    }

    .nav-links a:hover {
      color: var(--rust);
    }

    .cart-button {
      padding: 10px 15px;
      color: var(--ink);
      background: transparent;
      border: 1px solid var(--line);
      border-radius: 999px;
    }

    .cart-button span {
      display: inline-grid;
      width: 21px;
      height: 21px;
      margin-left: 6px;
      place-items: center;
      color: white;
      background: var(--rust);
      border-radius: 50%;
      font-size: 0.75rem;
    }

    .hero {
      min-height: 570px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--cream);
    }

    .hero-copy {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
      padding: 70px 10% 70px 14%;
    }

    .eyebrow {
      margin: 0 0 18px;
      color: var(--rust);
      font-size: 0.76rem;
      font-weight: 700;
      letter-spacing: 0.17em;
      text-transform: uppercase;
    }

    h1,
    h2,
    h3 {
      font-family: Georgia, "Times New Roman", serif;
      font-weight: 500;
    }

    h1 {
      max-width: 560px;
      margin: 0;
      font-size: clamp(3rem, 5.5vw, 5.6rem);
      line-height: 0.98;
      letter-spacing: -0.04em;
    }

    .hero-copy > p:not(.eyebrow) {
      max-width: 410px;
      margin: 24px 0 30px;
      color: var(--muted);
      line-height: 1.8;
    }

    .button {
      display: inline-block;
      padding: 14px 23px;
      color: white;
      background: var(--rust);
      border: 0;
      border-radius: 3px;
      font-size: 0.88rem;
      transition: background 0.2s, transform 0.2s;
    }

    .button:hover {
      background: var(--rust-dark);
      transform: translateY(-2px);
    }

    .hero-image {
      min-height: 420px;
      background:
        linear-gradient(90deg, rgba(30, 24, 18, 0.08), transparent 40%),
        url("https://images.unsplash.com/photo-1543163521-1bf539c55dd2?auto=format&fit=crop&w=1400&q=85")
        center 55% / cover;
    }

    .section {
      padding: 85px 7%;
    }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 20px;
      margin-bottom: 34px;
    }

    .section-heading h2 {
      margin: 0;
      font-size: clamp(2.2rem, 4vw, 3.2rem);
    }

    .section-heading p {
      max-width: 390px;
      margin: 0;
      color: var(--muted);
      line-height: 1.7;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 22px;
    }

    .product-card {
      overflow: hidden;
      background: white;
      border: 1px solid var(--line);
    }

    .product-image {
      position: relative;
      height: 290px;
      overflow: hidden;
      background: var(--cream);
    }

    .product-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.45s;
    }

    .product-card*
