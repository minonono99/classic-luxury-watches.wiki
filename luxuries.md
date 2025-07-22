<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Admin Dashboard | Classic Luxury Watches</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f9f9f9;
      color: #333;
    }
    header {
      background-color: #111;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    .sidebar {
      width: 220px;
      background-color: #222;
      color: white;
      height: 100vh;
      padding-top: 30px;
      position: fixed;
    }
    .sidebar a {
      display: block;
      color: white;
      padding: 15px 20px;
      text-decoration: none;
      transition: background 0.3s;
    }
    .sidebar a:hover {
      background-color: #444;
    }
    .main {
      margin-left: 220px;
      padding: 30px;
    }
    .main h2 {
      font-size: 28px;
      margin-bottom: 20px;
    }
    .dashboard-cards {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }
    .card {
      flex: 1 1 300px;
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      padding: 20px;
      transition: transform 0.2s ease;
    }
    .card:hover {
      transform: scale(1.02);
    }
    .card h3 {
      margin: 0 0 10px;
      font-size: 22px;
    }
    .card p {
      font-size: 16px;
      color: #666;
    }
    footer {
      margin-left: 220px;
      padding: 20px;
      text-align: center;
      background-color: #eee;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Admin Dashboard - Classic Luxury Watches</h1>
  </header>

  <div class="sidebar">
    <a href="#">Dashboard</a>
    <a href="#">Manage Products</a>
    <a href="#">Orders</a>
    <a href="#">Users</a>
    <a href="#">Reports</a>
    <a href="#">Settings</a>
    <a href="#">Logout</a>
  </div>

  <div class="main">
    <h2>Welcome, Admin</h2>
    <div class="dashboard-cards">
      <div class="card">
        <h3>Total Products</h3>
        <p>128 Watches Listed</p>
      </div>
      <div class="card">
        <h3>Pending Orders</h3>
        <p>23 Orders Awaiting Fulfillment</p>
      </div>
      <div class="card">
        <h3>Registered Users</h3>
        <p>1,542 Customers</p>
      </div>
      <div class="card">
        <h3>Revenue This Month</h3>
        <p>$82,450</p>
      </div>
    </div>
  </div>

  <footer>
    &copy; 2025 Classic Luxury Watches Admin Panel
  </footer>

</body>
</html>