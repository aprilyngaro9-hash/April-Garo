<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bread and Pastry Products</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #ffe4e1; /* Light Pink */
            color: #333;
            line-height: 1.6;
        }
        header {
            background-color: #ffb6c1; /* Light Pink Accent */
            color: #fff;
            padding: 1em 0;
            text-align: center;
        }
        nav {
            background-color: #f8bbd0; /* Slightly darker pink for contrast */
            color: #fff;
            padding: 0.5em 0;
            text-align: center;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            padding: 0 1em;
        }
        .container {
            padding: 20px;
            margin: 20px;
            background-color: #fff;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        .product-list {
            list-style-type: none;
            padding: 0;
        }
        .product-item {
            padding: 0.5em 0;
            border-bottom: 1px solid #eee;
        }
        .product-item:last-child {
            border-bottom: none;
        }
        .product-description {
            font-style: italic;
            color: #777;
        }
        footer {
            background-color: #ffb6c1; /* Light Pink Accent */
            color: #fff;
            text-align: center;
            padding: 1em 0;
            width: 100%;
            position: relative;
            bottom: 0;
        }
        .email {
            margin-top: 20px;
            font-size: 1em;
        }
        .email a {
            color: #fff;
            text-decoration: none;
        }
    </style>
</head>
<body>

    <header>
        <h1>Bread and Pastry Products</h1>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#about">About</a>
        <a href="#products">Products</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container" id="about">
        <h2>About</h2>
        <p>We offer a delightful range of freshly baked bread and pastry products. Made with love and the finest ingredients, our treats are perfect for any occasion.  We believe in quality and taste that brings joy to every bite.</p>
    </div>

    <div class="container" id="products">
        <h2>Our Products</h2>
        <ul class="product-list">
            <li class="product-item">
                <strong>Cinnamon Roll</strong>
                <p class="product-description">Warm, sweet dough swirled with cinnamon and topped with creamy frosting.</p>
            </li>
            <li class="product-item">
                <strong>Dinner Roll</strong>
                <p class="product-description">Soft and fluffy rolls, perfect for any meal.</p>
            </li>
            <li class="product-item">
                <strong>Brownies</strong>
                <p class="product-description">Rich, fudgy brownies that melt in your mouth.</p>
            </li>
            <li class="product-item">
                <strong>Bento Cake</strong>
                <p class="product-description">Adorable mini cakes, perfect for a personal treat.</p>
            </li>
            <li class="product-item">
                <strong>Petit Fours</strong>
                <p class="product-description">Delicate, bite-sized cakes with intricate decorations.</p>
            </li>
            <li class="product-item">
                <strong>Swiss Roll</strong>
                <p class="product-description">Light and airy sponge cake rolled with sweet cream filling.</p>
            </li>
        </ul>
    </div>

    <footer id="contact">
        <p>Contact us at: <span class="email"><a href="mailto:aprilyngaro9@gmail.com">aprilyngaro9@gmail.com</a></span></p>
        <p>&copy; 2024 Bread and Pastry Products</p>
    </footer>

</body>
</html>

