# Build-Website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website </title>
  <style>
    /* Base (Desktop styles) */
    body {
      font-family: Arial, sans-serif;
      font-size: 18px;
      margin: 0;
      padding: 0;
    }

    header {
      background: #333;
      color: #fff;
      padding: 15px;
      text-align: center;
    }

    nav ul {
      display: flex;
      justify-content: center;
      list-style: none;
      margin: 0;
      padding: 0;
      gap: 20px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
    }

    .container {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      width: 80%;
      margin: 20px auto;
    }

    .content {
      flex: 2;
    }

    .sidebar {
      flex: 1;
      background: #f4f4f4;
      padding: 15px;
    }

    img {
      max-width: 100%;
      height: auto;
      display: block;
    }

    footer {
      background: #333;
      color: #fff;
      text-align: center;
      padding: 10px;
      margin-top: 20px;
    }

    /* Tablet view (≤ 768px) */
    @media (max-width: 768px) {
      body {
        font-size: 16px;
      }

      .container {
        flex-direction: column;
        width: 95%;
      }

      nav ul {
        flex-direction: column;
        gap: 10px;
      }
    }

    /* Mobile view (≤ 480px) */
    @media (max-width: 480px) {
      body {
        font-size: 14px;
      }

      header {
        font-size: 16px;
        padding: 10px;
      }

      .container {
        padding: 10px;
        width: 100%;
      }

      nav ul {
        flex-direction: column;
        gap: 5px;
        padding: 0;
      }

      .sidebar {
        margin-top: 15px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>My Responsive Website</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <div class="container">
    <div class="content">
      <h2>Welcome</h2>
      <p>This is a sample website layout that is mobile-friendly using CSS media queries. Resize your browser window or check with Chrome DevTools to see the responsive behavior.</p>
      <img src="https://via.placeholder.com/600x300" alt="Sample Image">
    </div>
    <aside class="sidebar">
      <h3>Sidebar</h3>
      <p>Additional content goes here.</p>
    </aside>
  </div>

  <footer>
    <p>&copy;2025 Responsive Website. All rights reserved.</p>
  </footer>

</body>
</html>

