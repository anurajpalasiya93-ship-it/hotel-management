<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grand Heritage | Hotel Management</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
</head>
<body>

    <header>
        <nav class="navbar">
            <div class="logo">Grand Heritage</div>
            <ul class="nav-links">
                <li><a href="#">Home</a></li>
                <li><a href="#rooms">Rooms</a></li>
                <li><a href="#booking">Book Now</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
        <div class="hero">
            <h1>Experience Luxury & Comfort</h1>
            <p>Your perfect stay is just a click away.</p>
            <a href="#booking" class="btn">Check Availability</a>
        </div>
    </header>

    <section id="rooms" class="rooms-section">
        <h2>Our Premium Rooms</h2>
        <div class="room-container">
            <div class="room-card">
                <div class="room-info">
                    <h3>Deluxe Room</h3>
                    <p>₹3,999 / night</p>
                    <ul>
                        <li>Free Wi-Fi</li>
                        <li>Sea View</li>
                    </ul>
                </div>
            </div>
            <div class="room-card">
                <div class="room-info">
                    <h3>Luxury Suite</h3>
                    <p>₹7,499 / night</p>
                    <ul>
                        <li>Private Pool</li>
                        <li>King Size Bed</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="booking" class="booking-section">
        <div class="booking-card">
            <h2>Reserve Your Room</h2>
            <form id="hotelForm">
                <input type="text" placeholder="Full Name" required>
                <input type="email" placeholder="Email Address" required>
                <div class="date-group">
                    <label>Check-in:</label>
                    <input type="date" required>
                </div>
                <select>
                    <option value="deluxe">Deluxe Room</option>
                    <option value="suite">Luxury Suite</option>
                    <option value="standard">Standard Room</option>
                </select>
                <button type="submit" class="btn-submit">Confirm Booking</button>
            </form>
            <p id="msg"></p>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Grand Heritage Hotel. All Rights Reserved.</p>
    </footer>

    <script>
        document.getElementById('hotelForm').addEventListener('submit', function(e) {
            e.preventDefault();
            document.getElementById('msg').innerText = "Processing your request... Success!";
            document.getElementById('msg').style.color = "green";
        });
    </script>
</body>
</html>
