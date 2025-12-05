# Personal Portfolio Website Lab Session
## Complete Guide for Students

---

## Lab Overview
**Duration:** 3-4 hours (divided into 4 sessions)  
**Level:** Beginner to Intermediate  
**Prerequisites:** Basic understanding of HTML and CSS syntax

### Learning Objectives
By the end of this lab, students will be able to:
- Create semantic HTML5 structure
- Implement CSS Grid and Flexbox layouts
- Make responsive designs using media queries
- Integrate Bootstrap framework for rapid development

---

## LAB SESSION 1: HTML5 Structure (45 minutes)

### Objective
Learn to create a semantic HTML5 structure for a personal portfolio website.

### What is Semantic HTML5?
Semantic HTML uses meaningful tags that describe the content they contain:
- `<header>` - Top section of page/site
- `<nav>` - Navigation menu
- `<main>` - Main content area
- `<section>` - Thematic grouping of content
- `<article>` - Self-contained content
- `<footer>` - Bottom section of page/site

### Step 1: Set Up Your Project Structure
Create a folder structure:
```
portfolio-project/
├── index.html
├── css/
│   └── style.css
├── images/
└── js/
```

### Step 2: Create the Basic HTML Template

Create `index.html` with the following structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Personal Portfolio of [Your Name]">
    <title>My Portfolio - [Your Name]</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <!-- Content will go here -->
</body>
</html>
```

**Explanation:**
- `<!DOCTYPE html>` - Declares this is an HTML5 document
- `<meta name="viewport">` - Essential for responsive design
- `<meta name="description">` - SEO description

### Step 3: Build the Header Section

Add this inside the `<body>` tag:

```html
<header class="header">
    <nav class="navbar">
        <div class="logo">
            <h2>My Portfolio</h2>
        </div>
        <ul class="nav-menu">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>
```

### Step 4: Create the Hero Section

```html
<main>
    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Hello, I'm <span class="highlight">[Your Name]</span></h1>
            <p class="subtitle">Web Developer | Designer | Creator</p>
            <p class="description">
                I create beautiful and functional websites that make a difference.
            </p>
            <a href="#contact" class="btn btn-primary">Get In Touch</a>
        </div>
    </section>
</main>
```

### Step 5: Add the About Section

```html
<!-- About Section -->
<section id="about" class="about">
    <div class="container">
        <h2 class="section-title">About Me</h2>
        <div class="about-content">
            <div class="about-image">
                <img src="images/profile.jpg" alt="Profile Picture">
            </div>
            <div class="about-text">
                <h3>Who Am I?</h3>
                <p>
                    I'm a passionate web developer with experience in creating 
                    responsive and user-friendly websites. I love turning ideas 
                    into reality through code.
                </p>
                <p>
                    When I'm not coding, you can find me exploring new technologies, 
                    reading tech blogs, or working on personal projects.
                </p>
            </div>
        </div>
    </div>
</section>
```

### Step 6: Create the Projects Section

```html
<!-- Projects Section -->
<section id="projects" class="projects">
    <div class="container">
        <h2 class="section-title">My Projects</h2>
        <div class="projects-grid">
            <!-- Project Card 1 -->
            <article class="project-card">
                <img src="images/project1.jpg" alt="Project 1">
                <div class="project-info">
                    <h3>E-Commerce Website</h3>
                    <p>A fully responsive online shopping platform built with HTML, CSS, and JavaScript.</p>
                    <div class="project-links">
                        <a href="#" class="btn btn-small">View Demo</a>
                        <a href="#" class="btn btn-small">GitHub</a>
                    </div>
                </div>
            </article>

            <!-- Project Card 2 -->
            <article class="project-card">
                <img src="images/project2.jpg" alt="Project 2">
                <div class="project-info">
                    <h3>Weather App</h3>
                    <p>Real-time weather application using API integration and modern design.</p>
                    <div class="project-links">
                        <a href="#" class="btn btn-small">View Demo</a>
                        <a href="#" class="btn btn-small">GitHub</a>
                    </div>
                </div>
            </article>

            <!-- Project Card 3 -->
            <article class="project-card">
                <img src="images/project3.jpg" alt="Project 3">
                <div class="project-info">
                    <h3>Task Manager</h3>
                    <p>A productivity app to manage daily tasks with local storage support.</p>
                    <div class="project-links">
                        <a href="#" class="btn btn-small">View Demo</a>
                        <a href="#" class="btn btn-small">GitHub</a>
                    </div>
                </div>
            </article>
        </div>
    </div>
</section>
```

### Step 7: Add the Skills Section

```html
<!-- Skills Section -->
<section id="skills" class="skills">
    <div class="container">
        <h2 class="section-title">My Skills</h2>
        <div class="skills-grid">
            <div class="skill-item">
                <h3>HTML5</h3>
                <div class="skill-bar">
                    <div class="skill-progress" style="width: 90%"></div>
                </div>
            </div>
            <div class="skill-item">
                <h3>CSS3</h3>
                <div class="skill-bar">
                    <div class="skill-progress" style="width: 85%"></div>
                </div>
            </div>
            <div class="skill-item">
                <h3>JavaScript</h3>
                <div class="skill-bar">
                    <div class="skill-progress" style="width: 80%"></div>
                </div>
            </div>
            <div class="skill-item">
                <h3>React</h3>
                <div class="skill-bar">
                    <div class="skill-progress" style="width: 75%"></div>
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 8: Create the Contact Section

```html
<!-- Contact Section -->
<section id="contact" class="contact">
    <div class="container">
        <h2 class="section-title">Get In Touch</h2>
        <form class="contact-form">
            <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" name="name" required>
            </div>
            <div class="form-group">
                <label for="email">Email</label>
                <input type="email" id="email" name="email" required>
            </div>
            <div class="form-group">
                <label for="message">Message</label>
                <textarea id="message" name="message" rows="5" required></textarea>
            </div>
            <button type="submit" class="btn btn-primary">Send Message</button>
        </form>
    </div>
</section>
```

### Step 9: Add the Footer

```html
<footer class="footer">
    <div class="container">
        <div class="footer-content">
            <p>&copy; 2024 [Your Name]. All rights reserved.</p>
            <div class="social-links">
                <a href="#">LinkedIn</a>
                <a href="#">GitHub</a>
                <a href="#">Twitter</a>
            </div>
        </div>
    </div>
</footer>
```

### Session 1 Checkpoint
✅ Students should now have a complete HTML structure  
✅ All semantic elements are in place  
✅ Content is organized logically  

**Exercise:** Ask students to customize the content with their own information.

---

## LAB SESSION 2: CSS Grid & Flexbox (60 minutes)

### Objective
Style the portfolio using CSS Grid and Flexbox for modern, flexible layouts.

### Step 1: Reset and Base Styles

Create `css/style.css`:

```css
/* CSS Reset and Base Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    /* Color Variables */
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --text-color: #1f2937;
    --light-bg: #f9fafb;
    --white: #ffffff;
    --gray: #6b7280;
    --dark: #111827;
    
    /* Spacing */
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 2rem;
    --spacing-xl: 4rem;
}

body {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    color: var(--text-color);
}

/* Container */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 var(--spacing-md);
}
```

**Explanation:**
- `box-sizing: border-box` - Makes width/height calculations easier
- CSS Variables (`:root`) - Reusable values throughout the stylesheet
- Container class - Centers content and provides consistent width

### Step 2: Navigation with Flexbox

```css
/* Header and Navigation */
.header {
    background-color: var(--white);
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    position: sticky;
    top: 0;
    z-index: 1000;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: var(--spacing-md) var(--spacing-lg);
    max-width: 1200px;
    margin: 0 auto;
}

.logo h2 {
    color: var(--primary-color);
    font-size: 1.5rem;
}

.nav-menu {
    display: flex;
    list-style: none;
    gap: var(--spacing-lg);
}

.nav-menu a {
    text-decoration: none;
    color: var(--text-color);
    font-weight: 500;
    transition: color 0.3s ease;
}

.nav-menu a:hover {
    color: var(--primary-color);
}
```

**Flexbox Concepts Used:**
- `display: flex` - Creates a flex container
- `justify-content: space-between` - Distributes space between items
- `align-items: center` - Vertically centers items
- `gap` - Adds space between flex items

### Step 3: Hero Section Styling

```css
/* Hero Section */
.hero {
    background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
    color: var(--white);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: var(--spacing-xl) var(--spacing-md);
}

.hero-content {
    max-width: 800px;
}

.hero h1 {
    font-size: 3rem;
    margin-bottom: var(--spacing-md);
}

.highlight {
    color: #fbbf24;
}

.subtitle {
    font-size: 1.5rem;
    margin-bottom: var(--spacing-md);
}

.description {
    font-size: 1.125rem;
    margin-bottom: var(--spacing-lg);
    opacity: 0.9;
}
```

### Step 4: Button Styles

```css
/* Buttons */
.btn {
    display: inline-block;
    padding: 0.75rem 2rem;
    text-decoration: none;
    border-radius: 5px;
    font-weight: 600;
    transition: all 0.3s ease;
    border: none;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--white);
    color: var(--primary-color);
}

.btn-primary:hover {
    background-color: var(--light-bg);
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.btn-small {
    padding: 0.5rem 1rem;
    font-size: 0.875rem;
    background-color: var(--primary-color);
    color: var(--white);
}

.btn-small:hover {
    background-color: var(--secondary-color);
}
```

### Step 5: About Section with Flexbox

```css
/* About Section */
.about {
    padding: var(--spacing-xl) 0;
    background-color: var(--light-bg);
}

.section-title {
    text-align: center;
    font-size: 2.5rem;
    margin-bottom: var(--spacing-xl);
    color: var(--text-color);
}

.about-content {
    display: flex;
    gap: var(--spacing-xl);
    align-items: center;
}

.about-image {
    flex: 1;
}

.about-image img {
    width: 100%;
    max-width: 400px;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.about-text {
    flex: 1;
}

.about-text h3 {
    font-size: 1.75rem;
    margin-bottom: var(--spacing-md);
    color: var(--primary-color);
}

.about-text p {
    margin-bottom: var(--spacing-md);
    color: var(--gray);
    font-size: 1.125rem;
}
```

**Flexbox Layout:**
- `flex: 1` - Both items take equal space
- `gap` - Spacing between image and text
- `align-items: center` - Vertical alignment

### Step 6: Projects Grid with CSS Grid

```css
/* Projects Section */
.projects {
    padding: var(--spacing-xl) 0;
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: var(--spacing-lg);
}

.project-card {
    background: var(--white);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0,0,0,0.15);
}

.project-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.project-info {
    padding: var(--spacing-lg);
}

.project-info h3 {
    margin-bottom: var(--spacing-sm);
    color: var(--text-color);
}

.project-info p {
    color: var(--gray);
    margin-bottom: var(--spacing-md);
}

.project-links {
    display: flex;
    gap: var(--spacing-md);
}
```

**CSS Grid Concepts:**
- `display: grid` - Creates grid container
- `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` - Responsive grid that automatically adjusts columns
- `gap` - Space between grid items

### Step 7: Skills Section

```css
/* Skills Section */
.skills {
    padding: var(--spacing-xl) 0;
    background-color: var(--light-bg);
}

.skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: var(--spacing-lg);
}

.skill-item h3 {
    margin-bottom: var(--spacing-md);
    color: var(--text-color);
}

.skill-bar {
    background-color: #e5e7eb;
    border-radius: 10px;
    height: 10px;
    overflow: hidden;
}

.skill-progress {
    background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
    height: 100%;
    border-radius: 10px;
    transition: width 1s ease;
}
```

### Step 8: Contact Form Styling

```css
/* Contact Section */
.contact {
    padding: var(--spacing-xl) 0;
}

.contact-form {
    max-width: 600px;
    margin: 0 auto;
}

.form-group {
    margin-bottom: var(--spacing-lg);
}

.form-group label {
    display: block;
    margin-bottom: var(--spacing-sm);
    font-weight: 600;
    color: var(--text-color);
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: 0.75rem;
    border: 2px solid #e5e7eb;
    border-radius: 5px;
    font-size: 1rem;
    transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary-color);
}

.contact-form button {
    width: 100%;
}
```

### Step 9: Footer Styling

```css
/* Footer */
.footer {
    background-color: var(--dark);
    color: var(--white);
    padding: var(--spacing-lg) 0;
    text-align: center;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: var(--spacing-md);
}

.social-links {
    display: flex;
    gap: var(--spacing-md);
}

.social-links a {
    color: var(--white);
    text-decoration: none;
    transition: color 0.3s ease;
}

.social-links a:hover {
    color: var(--primary-color);
}
```

### Session 2 Checkpoint
✅ Complete styling applied  
✅ Flexbox used for navigation and about section  
✅ CSS Grid used for projects and skills  
✅ Responsive foundations in place  

**Exercise:** Ask students to change colors using CSS variables and experiment with grid columns.

---

## LAB SESSION 3: Media Queries & Responsive Design (45 minutes)

### Objective
Make the portfolio fully responsive across different screen sizes using media queries.

### Understanding Breakpoints

Common breakpoints:
- **Mobile:** < 768px
- **Tablet:** 768px - 1024px
- **Desktop:** > 1024px

### Step 1: Mobile-First Approach

Add these media queries at the end of your CSS file:

```css
/* ================================
   RESPONSIVE DESIGN - MEDIA QUERIES
   ================================ */

/* Tablet and Below (max-width: 1024px) */
@media screen and (max-width: 1024px) {
    .hero h1 {
        font-size: 2.5rem;
    }
    
    .subtitle {
        font-size: 1.25rem;
    }
    
    .about-content {
        flex-direction: column;
    }
    
    .about-image {
        text-align: center;
    }
}
```

**Explanation:**
- `@media screen and (max-width: 1024px)` - Styles apply when screen is 1024px or smaller
- `flex-direction: column` - Stacks flex items vertically

### Step 2: Tablet Breakpoint

```css
/* Tablet (max-width: 768px) */
@media screen and (max-width: 768px) {
    /* Navigation */
    .navbar {
        flex-direction: column;
        gap: var(--spacing-md);
    }
    
    .nav-menu {
        flex-direction: column;
        text-align: center;
        gap: var(--spacing-sm);
    }
    
    /* Hero */
    .hero h1 {
        font-size: 2rem;
    }
    
    .hero {
        min-height: 80vh;
        padding: var(--spacing-lg) var(--spacing-md);
    }
    
    /* Section Titles */
    .section-title {
        font-size: 2rem;
    }
    
    /* Projects Grid */
    .projects-grid {
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    }
    
    /* Footer */
    .footer-content {
        flex-direction: column;
        text-align: center;
    }
}
```

### Step 3: Mobile Breakpoint

```css
/* Mobile (max-width: 480px) */
@media screen and (max-width: 480px) {
    /* Hero */
    .hero h1 {
        font-size: 1.75rem;
    }
    
    .subtitle {
        font-size: 1rem;
    }
    
    .description {
        font-size: 0.95rem;
    }
    
    /* Buttons */
    .btn {
        padding: 0.6rem 1.5rem;
        font-size: 0.9rem;
    }
    
    /* Projects */
    .projects-grid {
        grid-template-columns: 1fr;
    }
    
    /* Skills */
    .skills-grid {
        grid-template-columns: 1fr;
    }
    
    /* Spacing Adjustments */
    :root {
        --spacing-xl: 2rem;
        --spacing-lg: 1.5rem;
    }
    
    /* About Text */
    .about-text h3 {
        font-size: 1.5rem;
    }
    
    .about-text p {
        font-size: 1rem;
    }
    
    /* Project Links */
    .project-links {
        flex-direction: column;
    }
}
```

### Step 4: Hamburger Menu for Mobile

Add to HTML (in the navbar):

```html
<div class="hamburger">
    <span></span>
    <span></span>
    <span></span>
</div>
```

Add to CSS:

```css
/* Hamburger Menu (Hidden by default) */
.hamburger {
    display: none;
    flex-direction: column;
    cursor: pointer;
    gap: 4px;
}

.hamburger span {
    width: 25px;
    height: 3px;
    background-color: var(--text-color);
    transition: all 0.3s ease;
}

/* Show hamburger on mobile */
@media screen and (max-width: 768px) {
    .hamburger {
        display: flex;
    }
    
    .nav-menu {
        display: none;
        width: 100%;
    }
    
    .nav-menu.active {
        display: flex;
    }
}
```

### Step 5: Testing Responsive Design

**Testing Checklist for Students:**
1. Open browser DevTools (F12)
2. Click "Toggle Device Toolbar" (Ctrl+Shift+M)
3. Test these sizes:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1920px)
4. Check for:
   - Text readability
   - Image scaling
   - Button sizes
   - Navigation usability

### Session 3 Checkpoint
✅ Fully responsive design  
✅ Three breakpoints implemented  
✅ Mobile navigation considered  
✅ Tested across devices  

**Exercise:** Ask students to add their own custom breakpoint for a specific device.

---

## LAB SESSION 4: Bootstrap Integration (45 minutes)

### Objective
Rebuild sections using Bootstrap framework for rapid development.

### Step 1: Include Bootstrap

Replace the `<link>` in HTML head with:

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio - Bootstrap</title>
    
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Custom CSS -->
    <link rel="stylesheet" href="css/style.css">
</head>
```

Add before closing `</body>`:

```html
    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
```

### Step 2: Bootstrap Navigation

Create a new file `index-bootstrap.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio - Bootstrap Version</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        :root {
            --primary-color: #2563eb;
        }
        .navbar-brand {
            font-weight: bold;
            color: var(--primary-color) !important;
        }
    </style>
</head>
<body>

<!-- Bootstrap Navbar -->
<nav class="navbar navbar-expand-lg navbar-light bg-light sticky-top shadow-sm">
    <div class="container">
        <a class="navbar-brand" href="#">My Portfolio</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link" href="#home">Home</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#about">About</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#projects">Projects</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#skills">Skills</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#contact">Contact</a>
                </li>
            </ul>
        </div>
    </div>
</nav>

</body>
</html>
```

**Bootstrap Classes Explained:**
- `navbar-expand-lg` - Responsive navbar that collapses on small screens
- `navbar-toggler` - Hamburger menu button
- `collapse` - Collapsible content
- `ms-auto` - Margin start auto (pushes nav to right)

### Step 3: Bootstrap Hero Section

```html
<!-- Hero Section with Bootstrap -->
<section id="home" class="bg-primary text-white text-center py-5" style="min-height: 100vh; display: flex; align-items: center;">
    <div class="container">
        <div class="row">
            <div class="col-lg-8 mx-auto">
                <h1 class="display-3 fw-bold mb-3">Hello, I'm <span class="text-warning">[Your Name]</span></h1>
                <p class="lead fs-4 mb-3">Web Developer | Designer | Creator</p>
                <p class="fs-5 mb-4">I create beautiful and functional websites that make a difference.</p>
                <a href="#contact" class="btn btn-light btn-lg">Get In Touch</a>
            </div>
        </div>
    </div>
</section>
```

**Bootstrap Utility Classes:**
- `bg-primary` - Background color
- `text-white` - Text color
- `py-5` - Padding top and bottom (5 units)
- `display-3` - Large display heading
- `lead` - Makes text stand out
- `btn-lg` - Large button

### Step 4: Bootstrap Grid for About Section

```html
<!-- About Section -->
<section id="about" class="py-5 bg-light">
    <div class="container">
        <h2 class="text-center mb-5 display-5">About Me</h2>
        <div class="row align-items-center">
            <div class="col-md-6 mb-4 mb-md-0">
                <img src="https://via.placeholder.com/400" class="img-fluid rounded shadow" alt="Profile">
            </div>
            <div class="col-md-6">
                <h3 class="text-primary mb-3">Who Am I?</h3>
                <p class="text-muted fs-5">
                    I'm a passionate web developer with experience in creating 
                    responsive and user-friendly websites. I love turning ideas 
                    into reality through code.
                </p>
                <p class="text-muted fs-5">
                    When I'm not coding, you can find me exploring new technologies, 
                    reading tech blogs, or working on personal projects.
                </p>
            </div>
        </div>
    </div>
</section>
```

**Bootstrap Grid System:**
- `row` - Creates a row
- `col-md-6` - 6 columns wide on medium screens and up (12-column grid)
- `align-items-center` - Vertically center items
- `img-fluid` - Responsive image
- `mb-4` - Margin bottom 4 units

### Step 5: Bootstrap Cards for Projects

```html
<!-- Projects Section -->
<section id="projects" class="py-5">
    <div class="container">
        <h2 class="text-center mb-5 display-5">My Projects</h2>
        <div class="row g-4">
            <!-- Project 1 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm">
                    <img src="https://via.placeholder.com/400x200" class="card-img-top" alt="Project 1">
                    <div class="card-body">
                        <h5 class="card-title">E-Commerce Website</h5>
                        <p class="card-text">A fully responsive online shopping platform built with HTML, CSS, and JavaScript.</p>
                        <div class="d-flex gap-2">
                            <a href="#" class="btn btn-primary btn-sm">View Demo</a>
                            <a href="#" class="btn btn-outline-primary btn-sm">GitHub</a>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Project 2 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm">
                    <img src="https://via.placeholder.com/400x200" class="card-img-top" alt="Project 2">
                    <div class="card-body">
                        <h5 class="card-title">Weather App</h5>
                        <p class="card-text">Real-time weather application using API integration and modern design.</p>
                        <div class="d-flex gap-2">
                            <a href="#" class="btn btn-primary btn-sm">View Demo</a>
                            <a href="#" class="btn btn-outline-primary btn-sm">GitHub</a>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Project 3 -->
            <div class="col-md-6 col-lg-4">
                <div class="card h-100 shadow-sm">
                    <img src="https://via.placeholder.com/400x200" class="card-img-top" alt="Project 3">
                    <div class="card-body">
                        <h5 class="card-title">Task Manager</h5>
                        <p class="card-text">A productivity app to manage daily tasks with local storage support.</p>
                        <div class="d-flex gap-2">
                            <a href="#" class="btn btn-primary btn-sm">View Demo</a>
                            <a href="#" class="btn btn-outline-primary btn-sm">GitHub</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

**Bootstrap Card Component:**
- `card` - Card container
- `card-img-top` - Image at top of card
- `card-body` - Card content area
- `card-title` - Card heading
- `h-100` - Height 100% (equal height cards)
- `g-4` - Gutter spacing between columns

### Step 6: Bootstrap Progress Bars for Skills

```html
<!-- Skills Section -->
<section id="skills" class="py-5 bg-light">
    <div class="container">
        <h2 class="text-center mb-5 display-5">My Skills</h2>
        <div class="row">
            <div class="col-lg-8 mx-auto">
                <!-- HTML5 -->
                <div class="mb-4">
                    <div class="d-flex justify-content-between mb-2">
                        <span class="fw-bold">HTML5</span>
                        <span class="text-muted">90%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" role="progressbar" style="width: 90%"></div>
                    </div>
                </div>
                
                <!-- CSS3 -->
                <div class="mb-4">
                    <div class="d-flex justify-content-between mb-2">
                        <span class="fw-bold">CSS3</span>
                        <span class="text-muted">85%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" role="progressbar" style="width: 85%"></div>
                    </div>
                </div>
                
                <!-- JavaScript -->
                <div class="mb-4">
                    <div class="d-flex justify-content-between mb-2">
                        <span class="fw-bold">JavaScript</span>
                        <span class="text-muted">80%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" role="progressbar" style="width: 80%"></div>
                    </div>
                </div>
                
                <!-- React -->
                <div class="mb-4">
                    <div class="d-flex justify-content-between mb-2">
                        <span class="fw-bold">React</span>
                        <span class="text-muted">75%</span>
                    </div>
                    <div class="progress" style="height: 10px;">
                        <div class="progress-bar bg-primary" role="progressbar" style="width: 75%"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

### Step 7: Bootstrap Form for Contact

```html
<!-- Contact Section -->
<section id="contact" class="py-5">
    <div class="container">
        <h2 class="text-center mb-5 display-5">Get In Touch</h2>
        <div class="row">
            <div class="col-lg-6 mx-auto">
                <form>
                    <div class="mb-3">
                        <label for="name" class="form-label">Name</label>
                        <input type="text" class="form-control" id="name" required>
                    </div>
                    <div class="mb-3">
                        <label for="email" class="form-label">Email</label>
                        <input type="email" class="form-control" id="email" required>
                    </div>
                    <div class="mb-3">
                        <label for="message" class="form-label">Message</label>
                        <textarea class="form-control" id="message" rows="5" required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary w-100">Send Message</button>
                </form>
            </div>
        </div>
    </div>
</section>
```

**Bootstrap Form Classes:**
- `form-label` - Form label styling
- `form-control` - Input/textarea styling
- `mb-3` - Margin bottom spacing
- `w-100` - Width 100%

### Step 8: Bootstrap Footer

```html
<!-- Footer -->
<footer class="bg-dark text-white py-4">
    <div class="container">
        <div class="row align-items-center">
            <div class="col-md-6 text-center text-md-start mb-3 mb-md-0">
                <p class="mb-0">&copy; 2024 [Your Name]. All rights reserved.</p>
            </div>
            <div class="col-md-6 text-center text-md-end">
                <a href="#" class="text-white text-decoration-none me-3">LinkedIn</a>
                <a href="#" class="text-white text-decoration-none me-3">GitHub</a>
                <a href="#" class="text-white text-decoration-none">Twitter</a>
            </div>
        </div>
    </div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Step 9: Bootstrap vs Custom CSS Comparison

Create a comparison table for students:

| Feature | Custom CSS | Bootstrap |
|---------|-----------|-----------|
| Development Speed | Slower | Faster |
| File Size | Smaller | Larger |
| Customization | Full control | Limited by classes |
| Learning Curve | Steeper | Gentler |
| Consistency | Your design | Bootstrap design |
| Browser Support | You handle | Bootstrap handles |

### Session 4 Checkpoint
✅ Bootstrap integrated  
✅ Responsive components using Bootstrap  
✅ Understanding of Bootstrap grid system  
✅ Comparison with custom CSS approach  

---

## FINAL EXERCISE: Comparison Project

### Task for Students:
Create a side-by-side comparison:
1. **Left side:** Your custom CSS version
2. **Right side:** Bootstrap version
3. **Analysis document:** Write 300 words comparing both approaches

### Grading Rubric:

| Criteria | Points |
|----------|--------|
| HTML5 Semantic Structure | 20 |
| CSS Grid/Flexbox Implementation | 20 |
| Media Queries & Responsiveness | 20 |
| Bootstrap Integration | 20 |
| Code Quality & Comments | 10 |
| Design & Creativity | 10 |
| **Total** | **100** |

---

## Additional Resources

### Recommended Reading:
1. MDN Web Docs - HTML5: https://developer.mozilla.org/en-US/docs/Web/HTML
2. CSS Tricks - Complete Guide to Flexbox: https://css-tricks.com/snippets/css/a-guide-to-flexbox/
3. CSS Tricks - Complete Guide to Grid: https://css-tricks.com/snippets/css/complete-guide-grid/
4. Bootstrap Documentation: https://getbootstrap.com/docs/

### Practice Exercises:
1. Add smooth scrolling to navigation links
2. Implement a dark mode toggle
3. Add animations on scroll
4. Create a blog section
5. Add a testimonials carousel

### Troubleshooting Common Issues:

**Issue 1: Images not loading**
- Check file path (use relative paths)
- Verify image file names and extensions
- Use placeholder images during development

**Issue 2: Flexbox items not aligning**
- Check `display: flex` is on parent
- Verify `align-items` and `justify-content` properties
- Look for conflicting CSS

**Issue 3: Media queries not working**
- Ensure viewport meta tag is present
- Check if units are correct (px, em, rem)
- Order matters - place mobile styles first

**Issue 4: Bootstrap classes not applying**
- Verify CDN link is correct
- Check for typos in class names
- Ensure custom CSS isn't overriding Bootstrap

---

## Conclusion

Congratulations! You've built a complete responsive portfolio website using:
- ✅ Semantic HTML5
- ✅ CSS Grid & Flexbox
- ✅ Media Queries
- ✅ Bootstrap Framework

### Key Takeaways:
1. **Semantic HTML** improves accessibility and SEO
2. **Flexbox** is great for one-dimensional layouts
3. **CSS Grid** excels at two-dimensional layouts
4. **Media Queries** make designs responsive
5. **Bootstrap** speeds up development but adds weight
6. **Custom CSS** gives complete control but takes more time

### Next Steps:
1. Deploy your portfolio to GitHub Pages or Netlify
2. Add JavaScript interactivity
3. Implement smooth scroll animations
4. Add a blog section
5. Connect a real contact form (using FormSpree or EmailJS)
6. Learn React or Vue.js for dynamic portfolios

---

## Quiz Questions

Test your understanding:

1. What is the purpose of the `<nav>` tag?
2. What's the difference between Flexbox and CSS Grid?
3. What does `max-width: 1200px` do in a container?
4. Explain `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`
5. When should you use media queries?
6. What are the advantages of Bootstrap over custom CSS?
7. What does `justify-content: space-between` do?
8. How does the viewport meta tag help with responsiveness?
9. What is the Bootstrap grid system based on?
10. Why use CSS variables (custom properties)?

---

**End of Lab Session Guide**

*Version 1.0 | Last Updated: 2024*