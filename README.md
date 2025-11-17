## Project Responsive Web Design using Bootstrap
### Date:17/11/2025
## AIM:
To create a simplified clone of Dribbble (https://dribbble.com/) landing page.

## DESIGN STEPS:
Step 1:
Clone the repository from GitHub.

Step 2:
Create Django Admin project.

Step 3:
Create a New App under the Django Admin project.

Step 4:
Insert the necessary CSS and JavaScript files as external in order to use Bootstrap.

Step 5:
Create a HTML file and include the needed Bootstrap components.

Step 6:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Web Design Project</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <style>
    body { font-family: Arial, sans-serif; }
    .hero {
      background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1498050108023-c5249f4df085');
      background-size: cover;
      background-position: center;
      height: 90vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      text-align: center;
    }
    .service-card { transition: 0.3s; }
    .service-card:hover { transform: translateY(-10px); box-shadow: 0 10px 20px rgba(0,0,0,0.2); }
    footer { background: #111; color: #bbb; padding: 30px 0; text-align: center; }
  </style>
</head>
<body>
  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">MyProject</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#services">Services</a></li>
          <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="container">
      <h1 class="display-4 fw-bold">Responsive Web Design Using Bootstrap</h1>
      <p class="lead">A fully responsive modern website built with Bootstrap 5.</p>
      <a href="#services" class="btn btn-primary btn-lg mt-3">Explore Services</a>
    </div>
  </section>

  <!-- Services Section -->
  <section class="py-5" id="services">
    <div class="container">
      <h2 class="text-center mb-4">Our Services</h2>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="card service-card p-3 text-center">
            <i class="bi bi-phone display-4"></i>
            <h4 class="mt-3">Responsive Layout</h4>
            <p>Device-friendly layout using Bootstrap's grid system.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card service-card p-3 text-center">
            <i class="bi bi-laptop display-4"></i>
            <h4 class="mt-3">Modern UI</h4>
            <p>Clean and elegant user interface for all users.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card service-card p-3 text-center">
            <i class="bi bi-rocket display-4"></i>
            <h4 class="mt-3">Optimized Performance</h4>
            <p>Fast loading and optimized web performance.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section class="py-5 bg-light" id="about">
    <div class="container">
      <h2 class="text-center mb-4">About Us</h2>
      <div class="row align-items-center">
        <div class="col-md-6">
          <img src="https://images.unsplash.com/photo-1521737604893-d14cc237f11d" class="img-fluid rounded" />
        </div>
        <div class="col-md-6">
          <h3>We Create Modern Websites</h3>
          <p>Using Bootstrap, we ensure that our design adapts to all devices. Our goal is to deliver intuitive, modern, and responsive layouts.</p>
          <p>We focus on clean design, smooth animations, and professional aesthetics.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section class="py-5" id="contact">
    <div class="container">
      <h2 class="text-center mb-4">Contact Us</h2>
      <div class="row justify-content-center">
        <div class="col-md-6">
          <form class="shadow p-4 rounded bg-white">
            <div class="mb-3">
              <label class="form-label">Name</label>
              <input type="text" class="form-control" />
            </div>
            <div class="mb-3">
              <label class="form-label">Email</label>
              <input type="email" class="form-control" />
            </div>
            <div class="mb-3">
              <label class="form-label">Message</label>
              <textarea class="form-control" rows="4"></textarea>
            </div>
            <button class="btn btn-primary w-100">Submit</button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2025 Responsive Web Project. Built with Bootstrap.</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css" />
</body>
</html>
```
## OUTPUT:
<img width="1913" height="1092" alt="image" src="https://github.com/user-attachments/assets/7c73c19b-96ef-4291-97f2-860881ea692d" />
<img width="1918" height="1033" alt="image" src="https://github.com/user-attachments/assets/30d79317-553c-407b-974c-19bdd11b9ce8" />
<img width="1897" height="1086" alt="image" src="https://github.com/user-attachments/assets/ae6f0fd2-d7de-48e4-9f7c-f0d66aa55202" />

## RESULT:
The Project for responsive web design using Bootstrap is completed successfully.
