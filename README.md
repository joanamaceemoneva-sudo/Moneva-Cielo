<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guardian Burger</title>
    <link rel="stylesheet" href="style.css">
</head>

    <body>
        
    <header>    
        <h1>Guardian Burger</h1>
        <h3>Protect. Bite. Repeat.</h4>
    </header>
    
    <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="menu.html">Menu</a>
    <a href="promotions.html">Promotions</a>
    <a href="contact.html">Contact</a>
    </nav>

    <section id="Home"></section>
    <section id="About"></section>
    <section id="Menu"></section>
    <section id="Promotions"></section>
    <section id="Contact"></section>



    <div class="banner">
        <h2>Welcome to Guardian Burger</h2>
        <p>Enjoy tasty snacks and refreshing drinks any time you want!</p>
    </div>

   

    <footer>
        <p>© 2026 Guardian Burger</p>
    </footer>

    </body>

</html>

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guardian Burger</title>
    <link rel="stylesheet" href="style.css">
</head>

<header>
    <h1>GUARDIAN BURGER</h1>
    <p>PROTECT. BITE. REPEAT.</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="menu.html">Menu</a>
    <a href="promotions.html">Promotions</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="story">
        <p>GET TO KNOW US</p>
        <h2>Our Story</h2>
        <p>Guardian was first created on August 5, 2026. <br> 
            With the help of 7 students to create a plan. <br>
            Today, it's official website is being made.</p>
    </div>

    <div class="food">
        <h3>Our Food</h3>
        <p>We aim to serve delicious and affordable food that everyone can enjoy.<br>
        Classic food and drinks that will be able to full your stomach <br>
        and satisfy your cravings<p>
    </div>

<footer>
    <h3>GUARDIAN BURGER</h3>
    <p>© 2026 Guardian Burger. All Rights Reserved.</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guardian Burger</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>GUARDIAN BURGER</h1>
    <p>PROTECT. BITE. REPEAT.</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="menu.html">Menu</a>
    <a href="promotions.html">Promotions</a>
    <a href="contact.html">Contact</a>
</nav>

<div class="page-heading">
        <p class="subtitle">WE'D LOVE TO HEAR FROM YOU</p>
        <h2>CONTACT US</h2>
        <p>Have questions? Get in touch with us!</p>
    </div>

    <div class="contact-container">

        <div class="contact-card" id="Location">
            <h3>OUR LOCATION</h3>
            <p>Brgy. Langgam, San Pedro City, Laguna</p>
        </div>

        <div class="contact-card" id="StoreHours">
            <h3>STORE HOURS</h3>
            <p>Store hours to be announced.</p>
        </div>

        <div class="contact-card" id="SocialMedia">
            <h3>SOCIAL MEDIA</h3>
            <p>guardianburger@gmail.com</p>
            <p>0912-345-6789</p>
        </div>

    </div>
</main>

<footer>
    <h3>GUARDIAN BURGER</h3>
    <p>© 2026 Guardian Burger. All Rights Reserved.</p>
</footer>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guardian Burger</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>GUARDIAN BURGER</h1>
    <p>PROTECT. BITE. REPEAT.</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="menu.html">Menu</a>
    <a href="promotions.html">Promotions</a>
    <a href="contact.html">Contact</a>
</nav>

    
<section class="products">

    <div class="card">
        <img src="imgs/Cheeseburger.jpg">
        <h3>Cheese Burger (B1T1)</h3>
        <p>₱50.00</p>
        <button type="button" onclick="addOrder('Cheese Burger', 50)">Add to Order</button>
    </div>

    <div class="card">
        <img src="imgs/frenchfries.jpg" alt="frenchfries">
        <h3>French Fries</h3>
        <p>₱35.00</p>
        <button type="button" onclick="addOrder('French Fries', 35)">Add to Order</button>
    </div>

    <div class="card">
        <img src="imgs/CokeFloat.jpg">
        <h3>Coke Float</h3>
        <p>₱60.00</p>
        <button type="button" onclick="addOrder('Coke Float', 60)">Add to Order</button>
    </div>

    <div class="card">
        <img src="imgs/Footlong.jpg">
        <h3>Footlong</h3>
        <p>₱45.00</p>
        <button type="button" onclick="addOrder('Footlong', 45)">Add to Order</button>
    </div>

</section>

<div class="order">

    <h2>Your Order</h2>

    <input type="text" id="name" placeholder="Your name">

    <div id="orderList">
        <p>No items ordered yet.</p>
    </div>

    <h3 id="total">Total: ₱0.00</h3>

    <button type="button" onclick="submitOrder()">Submit Order</button>

    

    <p id="result"></p>

</div>
<script src="script.js"></script>
</body>

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guardian Burger</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>GUARDIAN BURGER</h1>
    <p>PROTECT. BITE. REPEAT.</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="menu.html">Menu</a>
    <a href="promotions.html">Promotions</a>
    <a href="contact.html">Contact</a>
</nav>

  <div class="promotions">
        <p>MORE REASONS TO ENJOY</p>
        <h2>PROMOTIONS</h2>
        <p>A little happiness in every bite just for you.</p>
    </div>

    <div class="promotion-card" id="Discounts">
        <h3>Special Discounts</h3>
        <p>30% off on your birthday!</p>
    </div>
</main>

<footer>
    <h3>GUARDIAN BURGER</h3>
    <p>© 2026 Guardian Burger. All Rights Reserved.</p>
</footer>

</body>
</html>
