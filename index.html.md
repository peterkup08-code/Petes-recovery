#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Pete's Off-Road Recovery</title>  
  
<style>  
body {  
  margin: 0;  
  font-family: Arial, sans-serif;  
  background: #111;  
  color: white;  
}  
  
header {  
  background: black;  
  padding: 15px;  
  display: flex;  
  align-items: center;  
  justify-content: space-between;  
}  
  
header img {  
  height: 60px;  
}  
  
nav a {  
  color: white;  
  margin: 0 15px;  
  text-decoration: none;  
  font-weight: bold;  
}  
  
.hero {  
  height: 500px;  
  background: url('truck.jpg') center/cover no-repeat;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  text-align: center;  
}  
  
.hero h1 {  
  font-size: 50px;  
  background: rgba(0,0,0,0.6);  
  padding: 20px;  
}  
  
.btn {  
  background: orange;  
  padding: 15px 25px;  
  color: black;  
  text-decoration: none;  
  display: inline-block;  
  margin-top: 20px;  
  font-weight: bold;  
  border-radius: 5px;  
}  
  
.section {  
  padding: 50px;  
  text-align: center;  
}  
  
.services {  
  display: flex;  
  flex-wrap: wrap;  
  justify-content: center;  
}  
  
.service {  
  width: 300px;  
  margin: 20px;  
  background: #222;  
  padding: 20px;  
  border-radius: 10px;  
}  
  
.gallery img {  
  width: 300px;  
  margin: 10px;  
  border-radius: 10px;  
}  
  
footer {  
  background: black;  
  text-align: center;  
  padding: 20px;  
}  
  
@media(max-width: 768px) {  
  .services {  
    flex-direction: column;  
    align-items: center;  
  }  
}  
</style>  
</head>  
  
<body>  
  
<header>  
  <img src="logo.png" alt="Pete's Off-Road Recovery Logo">  
  <nav>  
    <a href="#">Home</a>  
    <a href="#">Services</a>  
    <a href="#">Gallery</a>  
    <a href="#">Contact</a>  
  </nav>  
</header>  
  
<div class="hero">  
  <div>  
    <h1>STUCK? WE CAN HELP.</h1>  
    <a href="tel:5551234567" class="btn">CALL NOW</a>  
  </div>  
</div>  
  
<div class="section">  
  <h2>Our Services</h2>  
  <div class="services">  
    <div class="service">  
      <h3>Off-Road Recovery</h3>  
      <p>Winching and towing in all terrains.</p>  
    </div>  
    <div class="service">  
      <h3>Mud & Snow Recovery</h3>  
      <p>We get you out of the toughest spots.</p>  
    </div>  
    <div class="service">  
      <h3>Trail Assistance</h3>  
      <p>Broken down or stuck? We’ve got you.</p>  
    </div>  
  </div>  
</div>  
  
<div class="section gallery">  
  <h2>Recovery Gallery</h2>  
  <img src="img1.jpg">  
  <img src="img2.jpg">  
  <img src="img3.jpg">  
</div>  
  
<div class="section">  
  <h2>Contact Us</h2>  
  <p>Call us anytime: <strong>(555) 123-4567</strong></p>  
  <a href="tel:5551234567" class="btn">Call Now</a>  
</div>  
  
<footer>  
  © 2026 Pete’s Off-Road Recovery  
</footer>  
  
</body>  
</html>  
