# Pharmacy Website using Bootstrap

---

## AIM:
To design and develop a **Pharmacy Website** using **HTML and Bootstrap**, showcasing product information, contact details, and a clean responsive layout suitable for modern web applications.



## DESIGN STEPS:

### Step 1:
Create the project folder and add the main HTML file `index.html`.

### Step 2:
Attach the Bootstrap CDN for fast and responsive UI design.

### Step 3:
Design the **Home Section** containing the pharmacy name and a welcome message.

### Step 4:
Create the **Products Section** using Bootstrap cards to display various pharmacy items.

### Step 5:
Add a **Contact Section** with location, email, and phone details.

### Step 6:
Style the website using a separate CSS file (`styles.css`) to maintain image sizes and card alignment.

### Step 7:
Test the website for responsiveness on desktop and mobile.



## PROGRAM:
```
Developed By : Krishna Prasad S  
Register No. : 212223230108  
```

### **index.html :**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HealthyLife Pharmacy</title>

  <!-- Bootstrap -->
  <link 
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" 
    rel="stylesheet">

  <link rel="stylesheet" href="styles.css">
</head>
<body>

<!-- NAVBAR -->
<nav class="navbar navbar-expand-lg navbar-dark bg-success">
  <div class="container">
    <a class="navbar-brand" href="#">HealthyLife Pharmacy</a>
  </div>
</nav>

<!-- HERO -->
<section class="p-5 bg-light text-center">
  <h1 class="text-success">Your Trusted Medical Partner</h1>
  <p>Safe, quality medicines for your health and well-being.</p>
</section>

<!-- PRODUCTS -->
<section id="products" class="container my-5">
  <h2 class="text-success text-center mb-4">Our Products</h2>

  <div class="row g-4">

    <div class="col-md-4">
      <div class="card">
        <img src="https://via.placeholder.com/350x200" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Pain Relief</h5>
          <p>Fast-acting tablets for body and headache relief.</p>
          <a class="btn btn-success btn-sm">Buy Now</a>
        </div>
      </div>
    </div>

    <div class="col-md-4">
      <div class="card">
        <img src="https://via.placeholder.com/350x200" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Vitamin C Booster</h5>
          <p>Strengthen immunity with daily Vitamin C supplements.</p>
          <a class="btn btn-success btn-sm">Buy Now</a>
        </div>
      </div>
    </div>

    <div class="col-md-4">
      <div class="card">
        <img src="https://via.placeholder.com/350x200" class="card-img-top">
        <div class="card-body">
          <h5 class="card-title">Cough Syrup</h5>
          <p>Effective cough relief with a sugar-free formula.</p>
          <a class="btn btn-success btn-sm">Buy Now</a>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="text-center bg-success text-white p-4">
  <h3>Contact Us</h3>
  <p>Email: support@healthylife.com</p>
  <p>Phone: +91 98765 43210</p>
</section>

<!-- FOOTER -->
<footer class="bg-dark text-white text-center p-3">
  © 2025 HealthyLife Pharmacy
</footer>
```
### **styles.css :** 
```css
body {
  font-family: Arial, sans-serif;
}

.card img {
  height: 200px;
  object-fit: cover;
}

```

## OUTPUT:
<img width="1919" height="925" alt="Screenshot 2025-11-22 204105" src="https://github.com/user-attachments/assets/c0d754d0-7881-4431-8d2f-99e904e9149a" />

## RESULT:
The Pharmacy Website using Bootstrap was successfully created, tested, and deployed, fulfilling all design requirements.
</body>
</html>
