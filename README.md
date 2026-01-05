tour-travel-website/
│
├── index.html        (Home page)
├── booking.html      (Booking page)
├── style.css         (Styles)
└── script.js         (Optional JS)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Travel With Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Navbar -->
  <header>
    <div class="logo">TravelWithUs</div>
    <nav>
      <a href="index.html">Home</a>
      <a href="booking.html">Book Now</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h1>Explore the World</h1>
    <p>Best tours & travel packages for you</p>
    <a href="booking.html" class="btn">Book Your Trip</a>
  </section>

  <!-- Destinations -->
  <section class="destinations">
    <h2>Popular Destinations</h2>
    <div class="cards">
      <div class="card">Paris</div>
      <div class="card">Dubai</div>
      <div class="card">Bali</div>
    </div>
  </section>

  <footer>
    <p>© 2026 TravelWithUs</p>
  </footer>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Your Trip</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <div class="logo">TravelWithUs</div>
    <nav>
      <a href="index.html">Home</a>
    </nav>
  </header>

  <section class="booking">
    <h2>Book Your Tour</h2>

    <form>
      <input type="text" placeholder="Full Name" required>
      <input type="email" placeholder="Email" required>
      <input type="date" required>
      
      <select required>
        <option value="">Select Destination</option>
        <option>Paris</option>
        <option>Dubai</option>
        <option>Bali</option>
      </select>

      <button type="submit">Confirm Booking</button>
    </form>
  </section>

</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

/* Navbar */
header {
  display: flex;
  justify-content: space-between;
  padding: 15px 30px;
  background: #0a5cff;
  color: white;
}

nav a {
  color: white;
  margin-left: 15px;
  text-decoration: none;
}

/* Hero */
.hero {
  height: 70vh;
  background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e') center/cover;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.btn {
  background: orange;
  padding: 10px 20px;
  color: white;
  text-decoration: none;
  margin-top: 15px;
}

/* Destinations */
.destinations {
  padding: 40px;
  text-align: center;
}

.cards {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 20px;
}

.card {
  background: #eee;
  padding: 30px;
  width: 150px;
}

/* Booking Form */
.booking {
  padding: 40px;
  text-align: center;
}

form {
  max-width: 400px;
  margin: auto;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input, select, button {
  padding: 10px;
}

/* Responsive Design */
@media (max-width: 768px) {
  .cards {
    flex-direction: column;
    align-items: center;
  }

  header {
    flex-direction: column;
    text-align: center;
  }
}
