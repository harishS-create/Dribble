# Case Study: Dribble Clone

## Date:02 DECEMBER 2026

## AIM:
To create a simplified clone of the Dribbble landing page using HTML and Bootstrap 5.

PROCEDURE

Step 1: Create a GitHub Repository

Create a new repository on GitHub with the name Dribbble-Clone.

Step 2: Create HTML File

Create an index.html file to develop the structure of the Dribbble landing page.

Step 3: Add Bootstrap CDN

Add the Bootstrap 5 CSS and JavaScript CDN links inside the HTML document to use Bootstrap components.

Step 4: Create Navigation Bar

Use the Bootstrap Navbar component to create a responsive navigation bar with links such as Explore, Discover, and About.

Step 5: Design Hero Section

Create a hero section with a heading, description, and search bar to attract users.

Step 6: Add Category Buttons

Use Bootstrap buttons to display different design categories such as Web Design, UI/UX, Illustration, Branding, and Animation.

Step 7: Create Design Cards

Use Bootstrap Card components to display creative designs with images, titles, descriptions, and category badges.

Step 8: Implement Responsive Grid

Use the Bootstrap Grid System with responsive column classes to arrange the design cards on desktop, tablet, and mobile devices.

Step 9: Add About Section

Create an About section to provide information about the creative design community.

Step 10: Create Footer

Add a footer containing the website name, description, copyright information, and creator name Harish S.

Step 11: Run the Website

Open the index.html file in a web browser to view the landing page.

Step 12: Test Responsiveness

Test the webpage on different screen sizes to ensure that all sections display properly.

TECHNOLOGIES USED

HTML5

Bootstrap 5

Bootstrap Grid System

Bootstrap Components

FEATURES

Responsive navigation bar

Attractive hero section

Search bar

Design category buttons

Creative design cards

Responsive grid layout

About section

Footer with creator name

Mobile-friendly design

PROJECT STRUCTURE

Dribbble-Clone/
│
├── index.html
└── README.md

## PROGRAM :

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dribbble Clone</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-light bg-white shadow">
    <div class="container">
        <a class="navbar-brand text-danger fw-bold fs-3" href="#">
            Dribbble
        </a>

        <button class="navbar-toggler" type="button"
            data-bs-toggle="collapse" data-bs-target="#navbarMenu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarMenu">
            <ul class="navbar-nav me-auto ms-4">
                <li class="nav-item">
                    <a class="nav-link" href="#explore">Explore</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#designs">Discover</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#about">About</a>
                </li>
            </ul>

            <a href="#designs" class="btn btn-danger rounded-pill">
                Sign Up
            </a>
        </div>
    </div>
</nav>

<!-- Hero Section -->
<section class="container text-center py-5" id="explore">
    <h1 class="display-4 fw-bold">
        Discover the World's
        <span class="text-danger">Best Designs</span>
    </h1>

    <p class="lead text-secondary">
        Explore creative work from talented designers around the world.
    </p>

    <div class="input-group input-group-lg mx-auto mt-4 w-75">
        <input type="text" class="form-control"
            placeholder="Search for designs...">
        <button class="btn btn-danger">Search</button>
    </div>
</section>

<!-- Categories -->
<section class="container text-center mb-5">
    <h3 class="fw-bold mb-4">Explore Categories</h3>

    <div class="d-flex flex-wrap justify-content-center gap-2">
        <button class="btn btn-danger rounded-pill">All</button>
        <button class="btn btn-outline-secondary rounded-pill">Web Design</button>
        <button class="btn btn-outline-secondary rounded-pill">UI/UX</button>
        <button class="btn btn-outline-secondary rounded-pill">Illustration</button>
        <button class="btn btn-outline-secondary rounded-pill">Branding</button>
    </div>
</section>

<!-- Design Cards -->
<section class="container py-4" id="designs">
    <h2 class="fw-bold mb-4">Popular Designs</h2>

    <div class="row g-4">

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card border-0 shadow-sm h-100">
                <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f"
                    class="card-img-top" alt="Website Design">
                <div class="card-body">
                    <h5 class="card-title">Website Design</h5>
                    <p class="card-text text-secondary">
                        Modern and creative website interface.
                    </p>
                    <span class="badge bg-danger">Web Design</span>
                </div>
            </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card border-0 shadow-sm h-100">
                <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb"
                    class="card-img-top" alt="Graphic Design">
                <div class="card-body">
                    <h5 class="card-title">Creative Graphics</h5>
                    <p class="card-text text-secondary">
                        Beautiful graphic and visual designs.
                    </p>
                    <span class="badge bg-primary">Graphics</span>
                </div>
            </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            <div class="card border-0 shadow-sm h-100">
                <img src="https://images.unsplash.com/photo-1559028012-481c04fa702d"
                    class="card-img-top" alt="Mobile App Design">
                <div class="card-body">
                    <h5 class="card-title">Mobile App Design</h5>
                    <p class="card-text text-secondary">
                        Simple and attractive mobile application UI.
                    </p>
                    <span class="badge bg-success">UI/UX</span>
                </div>
            </div>
        </div>

    </div>
</section>

<!-- About Section -->
<section class="container text-center py-5" id="about">
    <h2 class="fw-bold">Showcase Your Creativity</h2>
    <p class="text-secondary">
        Get inspired, share your work, and connect with creative designers.
    </p>
    <a href="#designs" class="btn btn-danger rounded-pill">
        Explore Designs
    </a>
</section>

<!-- Footer -->
<footer class="bg-dark text-white text-center py-4">
    <h4 class="fw-bold">Dribbble</h4>
    <p>Creative designs for creative people.</p>
    <p>Created by Harish S</p>
    <small>© 2026 Dribbble Clone. All Rights Reserved.</small>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>


## OUTPUT:
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/d45fbfab-e927-4e44-903d-15ebd20dcc19" />


## RESULT:
The project for responsive web design in creating a clone of dribble.com is completed successfully.
