# Ex.05 Complex Problem: Restaurant Website
## Date:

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
Publish the website in Localhost.

## PROGRAM:
```<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Santhosh's Kitchen</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #222;
      background: #fffaf3;
    }

    header {
      background: #7a2e1d;
      color: #fff;
      text-align: center;
      padding: 18px 10px 0;
    }

    header h1 { font-size: 28px; }

    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      padding: 12px 0;
    }

    nav a { color: #fff; text-decoration: none; }
    nav a:hover { text-decoration: underline; }

    section {
      max-width: 800px;
      margin: 0 auto;
      padding: 30px 20px;
      text-align: center;
    }

    section h2 {
      margin-bottom: 10px;
      color: #7a2e1d;
    }

    .btn {
      display: inline-block;
      margin-top: 12px;
      padding: 10px 22px;
      background: #d9822b;
      color: #fff;
      text-decoration: none;
      border-radius: 4px;
    }

    .menu-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 16px;
      margin-top: 16px;
    }

    .item {
      width: 220px;
      padding: 14px;
      background: #fff;
      border: 1px solid #ddd;
      border-radius: 4px;
    }

    .item h3 { font-size: 18px; }
    .item p { font-size: 14px; color: #555; }
    .item strong { color: #7a2e1d; }

    footer {
      background: #7a2e1d;
      color: #fff;
      text-align: center;
      padding: 14px 10px;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Santhosh's Kitchen</h1>
    <nav>
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#menu">Menu</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section id="home">
    <h2>Welcome</h2>
    <p>Fresh south Indian food, cooked every day.</p>
    <a href="#menu" class="btn">View Menu</a>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>We cook simple home-style meals with fresh ingredients. Come in for breakfast, lunch or dinner.</p>
  </section>

  <section id="menu">
    <h2>Our Menu</h2>
    <div class="menu-list">
      <div class="item">
        <h3>Masala Dosa</h3>
        <p>Crispy dosa with potato filling, chutney and sambar.</p>
        <strong>₹80</strong>
      </div>
      <div class="item">
        <h3>Idli Sambar</h3>
        <p>Four soft idlis with sambar and coconut chutney.</p>
        <strong>₹50</strong>
      </div>
      <div class="item">
        <h3>Veg Meals</h3>
        <p>Rice, sambar, rasam, two curries, curd and papad.</p>
        <strong>₹120</strong>
      </div>
      <div class="item">
        <h3>Chicken Biryani</h3>
        <p>Spiced basmati rice with chicken and raita.</p>
        <strong>₹180</strong>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: contact@santhoshskitchen.com</p>
    <p>Phone: +91 98765 43210</p>
    <p>Open daily, 8 AM to 10 PM</p>
  </section>

  <footer>
    <p>Developed by N.M.Santhosh (Reg. No: 26006601)</p>
  </footer>

</body>
</html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Santhosh's Kitchen</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #222;
      background: #fffaf3;
    }

    header {
      background: #7a2e1d;
      color: #fff;
      text-align: center;
      padding: 18px 10px 0;
    }

    header h1 { font-size: 28px; }

    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      padding: 12px 0;
    }

    nav a { color: #fff; text-decoration: none; }
    nav a:hover { text-decoration: underline; }

    section {
      max-width: 800px;
      margin: 0 auto;
      padding: 30px 20px;
      text-align: center;
    }

    section h2 {
      margin-bottom: 10px;
      color: #7a2e1d;
    }

    .btn {
      display: inline-block;
      margin-top: 12px;
      padding: 10px 22px;
      background: #d9822b;
      color: #fff;
      text-decoration: none;
      border-radius: 4px;
    }

    .menu-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 16px;
      margin-top: 16px;
    }

    .item {
      width: 220px;
      padding: 14px;
      background: #fff;
      border: 1px solid #ddd;
      border-radius: 4px;
    }

    .item h3 { font-size: 18px; }
    .item p { font-size: 14px; color: #555; }
    .item strong { color: #7a2e1d; }

    footer {
      background: #7a2e1d;
      color: #fff;
      text-align: center;
      padding: 14px 10px;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Santhosh's Kitchen</h1>
    <nav>
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#menu">Menu</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <section id="home">
    <h2>Welcome</h2>
    <p>Fresh south Indian food, cooked every day.</p>
    <a href="#menu" class="btn">View Menu</a>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>We cook simple home-style meals with fresh ingredients. Come in for breakfast, lunch or dinner.</p>
  </section>

  <section id="menu">
    <h2>Our Menu</h2>
    <div class="menu-list">
      <div class="item">
        <h3>Masala Dosa</h3>
        <p>Crispy dosa with potato filling, chutney and sambar.</p>
        <strong>₹80</strong>
      </div>
      <div class="item">
        <h3>Idli Sambar</h3>
        <p>Four soft idlis with sambar and coconut chutney.</p>
        <strong>₹50</strong>
      </div>
      <div class="item">
        <h3>Veg Meals</h3>
        <p>Rice, sambar, rasam, two curries, curd and papad.</p>
        <strong>₹120</strong>
      </div>
      <div class="item">
        <h3>Chicken Biryani</h3>
        <p>Spiced basmati rice with chicken and raita.</p>
        <strong>₹180</strong>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: contact@santhoshskitchen.com</p>
    <p>Phone: +91 98765 43210</p>
    <p>Open daily, 8 AM to 10 PM</p>
  </section>

  <footer>
    <p>Developed by N.M.Santhosh (Reg. No: 26006601)</p>
  </footer>

</body>
</html>

```

## OUTPUT:

<img width="1917" height="973" alt="image" src="https://github.com/user-attachments/assets/b36d76d5-aeca-4e6d-a4bb-043ef1b9a662" />
<img width="1417" height="901" alt="image" src="https://github.com/user-attachments/assets/b8fc8f16-65b6-427b-9ea1-4ed8cac5db9a" />
<img width="1407" height="933" alt="image" src="https://github.com/user-attachments/assets/a2551566-a8aa-4ea1-9c46-d6cbb8ab76a8" />
<img width="1405" height="777" alt="image" src="https://github.com/user-attachments/assets/6e763761-6151-45be-9aa0-b897fe7fbc1b" />




## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
