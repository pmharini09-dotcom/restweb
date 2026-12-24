# Ex.07 Restaurant Website
## Date:09/12/2026
## Name: SASIKALA D
## Ref.no: 26018114

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Garden | Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="brand">
        <span class="brand-icon">✦</span>
        <div>
            <h1>SPICE GARDEN</h1>
            <p>THE ART OF TASTE</p>
        </div>
    </div>
</header>

<nav class="navbar">
    <a href="#" onclick="showPage('home'); return false;">Home</a>
    <a href="#" onclick="showPage('menu'); return false;">Our Menu</a>
    <a href="#" onclick="showPage('admin'); return false;">Our Team</a>
    <a href="#" onclick="showPage('contact'); return false;">Contact</a>
</nav>

<!-- HOME PAGE -->
<main>
<section id="home" class="page active">

    <div class="hero">
        <div class="hero-content">
            <p class="small-heading">WELCOME TO SPICE GARDEN</p>
            <h2>Good Food.<br>Great Memories.</h2>
            <p>
                Discover the perfect blend of traditional flavours
                and modern cooking. Every meal tells a story.
            </p>
            <button onclick="showPage('menu')">EXPLORE OUR MENU</button>
        </div>
    </div>

    <div class="intro">
        <p class="small-heading">A LITTLE ABOUT US</p>
        <h2>Made With Love, Served With Passion</h2>
        <p>
            At Spice Garden, we believe that food brings people
            together. Our chefs prepare every dish using fresh
            ingredients, authentic spices and lots of love.
        </p>
    </div>

    <div class="features">
        <div class="feature">
            <span>🍲</span>
            <h3>Fresh Ingredients</h3>
            <p>Quality ingredients in every dish.</p>
        </div>
        <div class="feature">
            <span>👨‍🍳</span>
            <h3>Expert Chefs</h3>
            <p>Prepared by our talented kitchen team.</p>
        </div>
        <div class="feature">
            <span>❤️</span>
            <h3>Warm Hospitality</h3>
            <p>A welcoming experience for everyone.</p>
        </div>
    </div>

    <div class="hours">
        <h2>Visit Us Today</h2>
        <p>Monday - Friday: 10:00 AM - 10:00 PM</p>
        <p>Saturday - Sunday: 10:00 AM - 11:00 PM</p>
        <button onclick="showPage('contact')">BOOK A TABLE</button>
    </div>

</section>

<!-- MENU PAGE -->
<section id="menu" class="page">
    <div class="section-heading">
        <p class="small-heading">FRESH FROM OUR KITCHEN</p>
        <h2>Explore Our Menu</h2>
        <p>Delicious flavours for every food lover.</p>
    </div>

    <div class="menu-grid">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600" alt="Biryani">
            <div class="food-info">
                <h3>Royal Veg Biryani</h3>
                <p>Fragrant rice with aromatic Indian spices.</p>
                <strong>₹220</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=600" alt="Curry">
            <div class="food-info">
                <h3>Paneer Butter Masala</h3>
                <p>Soft paneer in rich creamy tomato gravy.</p>
                <strong>₹250</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=600" alt="Pizza">
            <div class="food-info">
                <h3>Garden Special Pizza</h3>
                <p>Cheesy pizza with fresh vegetable toppings.</p>
                <strong>₹280</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600" alt="Burger">
            <div class="food-info">
                <h3>Classic Veg Burger</h3>
                <p>Crispy patty with fresh lettuce and sauce.</p>
                <strong>₹160</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=600" alt="Pasta">
            <div class="food-info">
                <h3>Italian Pasta</h3>
                <p>Delicious pasta with herbs and creamy sauce.</p>
                <strong>₹210</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=600" alt="Noodles">
            <div class="food-info">
                <h3>Hakka Noodles</h3>
                <p>Stir-fried noodles with crunchy vegetables.</p>
                <strong>₹170</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=600" alt="Salad">
            <div class="food-info">
                <h3>Healthy Garden Salad</h3>
                <p>A fresh and colourful vegetable salad.</p>
                <strong>₹130</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1547592180-85f173990554?w=600" alt="Soup">
            <div class="food-info">
                <h3>Vegetable Soup</h3>
                <p>Warm homemade soup with fresh vegetables.</p>
                <strong>₹110</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=600" alt="Grilled dish">
            <div class="food-info">
                <h3>Grilled Special</h3>
                <p>Grilled vegetables with special seasoning.</p>
                <strong>₹240</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=600" alt="Ice cream">
            <div class="food-info">
                <h3>Vanilla Ice Cream</h3>
                <p>Classic creamy dessert for sweet lovers.</p>
                <strong>₹90</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=600" alt="Chocolate cake">
            <div class="food-info">
                <h3>Chocolate Brownie</h3>
                <p>Rich chocolate dessert with a soft centre.</p>
                <strong>₹120</strong>
            </div>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=600" alt="Cookies">
            <div class="food-info">
                <h3>Fresh Cookies</h3>
                <p>Crunchy freshly baked chocolate cookies.</p>
                <strong>₹80</strong>
            </div>
        </div>

    </div>
</section>

<!-- ADMINISTRATION PAGE -->
<section id="admin" class="page">
    <div class="section-heading">
        <p class="small-heading">THE PEOPLE BEHIND THE EXPERIENCE</p>
        <h2>Meet Our Team</h2>
        <p>Six dedicated professionals working together.</p>
    </div>

    <div class="team-grid">

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=12" alt="Team member">
            <h3>Arjun Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=47" alt="Team member">
            <h3>Priya Sharma</h3>
            <p>Head Chef</p>
        </div>

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=13" alt="Team member">
            <h3>Rahul Das</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=44" alt="Team member">
            <h3>Ananya Roy</h3>
            <p>Accountant</p>
        </div>

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=14" alt="Team member">
            <h3>Vikram Singh</h3>
            <p>Floor Supervisor</p>
        </div>

        <div class="member">
            <img src="https://i.pravatar.cc/300?img=45" alt="Team member">
            <h3>Meera Nair</h3>
            <p>Customer Relations Officer</p>
        </div>

    </div>
</section>

<!-- CONTACT PAGE -->
<section id="contact" class="page">
    <div class="section-heading">
        <p class="small-heading">WE WOULD LOVE TO HEAR FROM YOU</p>
        <h2>Get In Touch</h2>
    </div>

    <div class="contact-layout">

        <div class="details">
            <h2>Spice Garden</h2>
            <p>📍 Address: 25 Anna Salai, Chennai, Tamil Nadu, India</p>
            <p>📞 Phone: +91 98765 43210</p>
            <p>✉ Email: spicegarden@gmail.com</p>
            <p>🕒 Opening Hours: 10 AM - 10 PM</p>
        </div>

        <div class="form-box">
            <h2>Send a Message</h2>

            <form onsubmit="sendMessage(event)">
                <input type="text" placeholder="Enter your name" required>
                <input type="email" placeholder="Enter your email" required>
                <input type="tel" placeholder="Enter your phone number">
                <textarea rows="5" placeholder="Write your message" required></textarea>
                <button type="submit">SEND MESSAGE</button>
            </form>
        </div>

    </div>
</section>
</main>

<!-- FOOTER -->
<footer>
    <h2>✦ SPICE GARDEN</h2>
    <p>The Art of Taste</p>
    <p>Designed by: Sasikala</p>
    <p>© 2026 Spice Garden. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>
</body>
</html>

## OUTPUT:
```
![Uploading output.png.png…]()
<img width="1920" height="1080" alt="output2 png" src="https://github.com/user-attachments/assets/106682d9-74fd-457b-90ae-dd00ad16b11a" />

```
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
