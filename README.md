# HTML & CSS Beginner's Guide
*A Progressive Learning Path with Case Studies and Exercises*

---

## Module 1: HTML Fundamentals
**Case Study: Creating a Simple Personal Profile**

### Learning Objectives
- Understand HTML structure and basic tags
- Create headings, paragraphs, and lists
- Add images and links

### Case Study Example: Personal Profile Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Virtue's Profile</title>
</head>
<body>
    <h1>John Smith</h1>
    <h2>About Me</h2>
    <p>I'm a beginner web developer learning HTML and CSS.</p>
    
    <h2>My Skills</h2>
    <ul>
        <li>HTML</li>
        <li>CSS (learning)</li>
        <li>Problem solving</li>
    </ul>
    
    <h2>Contact</h2>
    <p>Email: <a href="mailto:john@example.com">john@example.com</a></p>
    <p>Visit my <a href="https://github.com/johnsmith">GitHub profile</a></p>
    
    <img src="profile-photo.jpg" alt="John Smith's profile photo" width="200">
</body>
</html>
```

### Key Concepts Explained
- **DOCTYPE**: Tells browser this is HTML5
- **html, head, body**: Basic page structure
- **meta tags**: Page information
- **h1-h6**: Headings (h1 largest, h6 smallest)
- **p**: Paragraphs
- **ul/li**: Unordered lists
- **a**: Links (href attribute for destination)
- **img**: Images (src for source, alt for accessibility)

### Exercise 1.1: Build Your Own Profile
Create an HTML page with:
- Your name as the main heading
- A paragraph about yourself
- A list of 3 hobbies
- A link to your favorite website
- Add a placeholder image (use `https://via.placeholder.com/200x200` as src)

### Exercise 1.2: Expand the Profile
Add to your profile:
- A second-level heading "My Goals"
- An ordered list (`<ol>`) of 3 learning goals
- A link that opens in a new tab (hint: use `target="_blank"`)

---

## Module 2: Introduction to CSS
**Case Study: Styling the Personal Profile**

### Learning Objectives
- Understand CSS syntax and selectors
- Apply colors, fonts, and basic spacing
- Link CSS to HTML

### Case Study Example: Styled Personal Profile

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Virtue's Styled Profile</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 40px;
            background-color: #f4f4f4;
        }
        
        h1 {
            color: #2c3e50;
            text-align: center;
        }
        
        h2 {
            color: #3498db;
            border-bottom: 2px solid #3498db;
        }
        
        p {
            color: #555;
        }
        
        a {
            color: #e74c3c;
            text-decoration: none;
        }
        
        a:hover {
            text-decoration: underline;
        }
        
        ul {
            background-color: white;
            padding: 20px;
            border-radius: 5px;
        }
        
        img {
            display: block;
            margin: 20px auto;
            border-radius: 50%;
        }
    </style>
</head>
<body>
    <!-- Same HTML content as Module 1 -->
</body>
</html>
```

### Key Concepts Explained
- **CSS Selectors**: Target HTML elements (h1, p, a, etc.)
- **Properties**: What to change (color, font-family, margin)
- **Values**: How to change it (#2c3e50, Arial, 40px)
- **Colors**: Hex codes (#2c3e50), names (red), RGB values
- **Font properties**: font-family, color, text-align
- **Spacing**: margin (outside), padding (inside)
- **Pseudo-selectors**: :hover for interactive effects

### Exercise 2.1: Style Your Profile
Apply CSS to your profile from Exercise 1.1:
- Change the body font to a font of your choice
- Make the main heading a different color
- Add a background color to the page
- Style your links to be a different color

### Exercise 2.2: Advanced Styling
Add these styles:
- Make your image circular using `border-radius: 50%`
- Add a hover effect to your links
- Give your lists a background color and padding
- Center-align your main heading

---

## Module 3: CSS Layout Basics
**Case Study: Creating a Simple Blog Layout**

### Learning Objectives
- Understand the box model
- Use display properties
- Create basic layouts with containers

### Case Study Example: Simple Blog

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Simple Blog</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Georgia', serif;
            line-height: 1.6;
            background-color: #fff;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 2rem 0;
            margin-bottom: 2rem;
        }
        
        .blog-post {
            background-color: #f9f9f9;
            margin-bottom: 2rem;
            padding: 2rem;
            border-left: 4px solid #3498db;
        }
        
        .blog-post h2 {
            color: #2c3e50;
            margin-bottom: 1rem;
        }
        
        .date {
            color: #777;
            font-style: italic;
            margin-bottom: 1rem;
        }
        
        .read-more {
            display: inline-block;
            background-color: #3498db;
            color: white;
            padding: 8px 16px;
            text-decoration: none;
            border-radius: 4px;
            margin-top: 1rem;
        }
        
        .read-more:hover {
            background-color: #2980b9;
        }
    </style>
</head>
<body>
    <header>
        <h1>My Learning Journey</h1>
        <p>A blog about web development</p>
    </header>
    
    <div class="container">
        <article class="blog-post">
            <h2>Getting Started with HTML</h2>
            <div class="date">March 15, 2024</div>
            <p>Today I learned the basics of HTML structure. It's amazing how simple tags can create the foundation of any website...</p>
            <a href="#" class="read-more">Read More</a>
        </article>
        
        <article class="blog-post">
            <h2>My First CSS Styles</h2>
            <div class="date">March 18, 2024</div>
            <p>CSS is like magic! I can completely transform how my HTML looks with just a few lines of code...</p>
            <a href="#" class="read-more">Read More</a>
        </article>
    </div>
</body>
</html>
```

### Key Concepts Explained
- **Box Model**: content, padding, border, margin
- **box-sizing: border-box**: Makes sizing more predictable
- **Classes**: Reusable styles (.container, .blog-post)
- **Container pattern**: max-width with auto margins for centering
- **Semantic HTML**: header, article for better structure
- **Display: inline-block**: Combines inline and block properties
- **CSS Reset**: * selector to remove default styles

### Exercise 3.1: Create a Recipe Blog
Build a blog layout with:
- A header with blog title and subtitle
- A container div with max-width
- Two recipe "posts" with title, date, and description
- Style each post with background color and padding
- Add a "Try Recipe" button with hover effects

### Exercise 3.2: Enhance the Layout
Add these improvements:
- Use the universal selector (*) to reset default margins and padding
- Add border-left to each post for visual appeal
- Create a class for post metadata (date, author) with different styling
- Make the buttons change color on hover

---

## Module 4: Advanced Layouts with Flexbox
**Case Study: Building a Portfolio Website**

### Learning Objectives
- Master flexbox for modern layouts
- Create responsive navigation
- Build card-based layouts

### Case Study Example: Portfolio Website

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fred's Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Navigation */
        nav {
            background-color: #fff;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
        }
        
        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }
        
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: #3498db;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        
        .nav-links a {
            text-decoration: none;
            color: #333;
            transition: color 0.3s;
        }
        
        .nav-links a:hover {
            color: #3498db;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 5rem 0;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: #fff;
            color: #667eea;
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        /* Projects Section */
        .projects {
            padding: 4rem 0;
            background-color: #f8f9fa;
        }
        
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #2c3e50;
        }
        
        .projects-grid {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
        }
        
        .project-card {
            flex: 1;
            min-width: 300px;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }
        
        .project-image {
            height: 200px;
            background: linear-gradient(45deg, #3498db, #9b59b6);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
        }
        
        .project-content {
            padding: 1.5rem;
        }
        
        .project-content h3 {
            margin-bottom: 1rem;
            color: #2c3e50;
        }
        
        .project-content p {
            color: #666;
            margin-bottom: 1.5rem;
        }
        
        .project-link {
            color: #3498db;
            text-decoration: none;
            font-weight: bold;
        }
        
        .project-link:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <nav>
        <div class="container">
            <div class="nav-container">
                <div class="logo">Sarah Dev</div>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#projects">Projects</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section class="hero">
        <div class="container">
            <h1>Hi, I'm Sarah</h1>
            <p>A passionate web developer creating amazing digital experiences</p>
            <a href="#projects" class="btn">View My Work</a>
        </div>
    </section>

    <section class="projects">
        <div class="container">
            <h2 class="section-title">My Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <div class="project-image">E-commerce Site</div>
                    <div class="project-content">
                        <h3>Online Store</h3>
                        <p>A fully responsive e-commerce website built with modern web technologies.</p>
                        <a href="#" class="project-link">View Project →</a>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image">Weather App</div>
                    <div class="project-content">
                        <h3>Weather Dashboard</h3>
                        <p>Real-time weather application with interactive maps and forecasts.</p>
                        <a href="#" class="project-link">View Project →</a>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image">Task Manager</div>
                    <div class="project-content">
                        <h3>Productivity App</h3>
                        <p>A sleek task management application with drag-and-drop functionality.</p>
                        <a href="#" class="project-link">View Project →</a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</body>
</html>
```

### Key Concepts Explained
- **Flexbox**: Modern layout method for arranging elements
- **justify-content**: Controls horizontal alignment in flex containers
- **align-items**: Controls vertical alignment in flex containers
- **flex-wrap**: Allows items to wrap to new lines
- **gap**: Modern way to add space between flex items
- **Transitions**: Smooth animations on hover effects
- **Transform**: Move, scale, or rotate elements
- **Box-shadow**: Add depth and shadows
- **Position: sticky**: Navigation that sticks to top when scrolling

### Exercise 4.1: Create a Restaurant Menu Layout
Build a menu page with:
- A navigation bar using flexbox (logo on left, menu items on right)
- A hero section with restaurant name and description
- A menu section with food cards in a flex grid (3 columns)
- Each card should have an image placeholder, name, description, and price
- Add hover effects to the cards

### Exercise 4.2: Make it Interactive
Enhance your restaurant menu:
- Add a sticky navigation bar
- Create smooth transitions on all interactive elements
- Use transform to make cards lift slightly on hover
- Add a gradient background to the hero section
- Create a button that changes appearance on hover

---

## Module 5: Responsive Design & Media Queries
**Case Study: Mobile-First Business Website**

### Learning Objectives
- Understand responsive design principles
- Master media queries
- Create mobile-first layouts

### Case Study Example: Responsive Business Site

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechSolutions - Responsive Business Site</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1rem;
        }
        
        /* Mobile-first approach */
        .header {
            background-color: #2c3e50;
            color: white;
            padding: 1rem 0;
        }
        
        .nav-container {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            text-align: center;
        }
        
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
        }
        
        .nav-menu {
            display: flex;
            flex-direction: column;
            list-style: none;
            gap: 0.5rem;
        }
        
        .nav-menu a {
            color: white;
            text-decoration: none;
            padding: 0.5rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        
        .nav-menu a:hover {
            background-color: rgba(255,255,255,0.1);
        }
        
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 3rem 0;
        }
        
        .hero h1 {
            font-size: 2rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1rem;
            margin-bottom: 2rem;
        }
        
        .btn-primary {
            display: inline-block;
            background-color: #e74c3c;
            color: white;
            padding: 1rem 2rem;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.3s;
        }
        
        .btn-primary:hover {
            background-color: #c0392b;
            transform: translateY(-2px);
        }
        
        .services {
            padding: 3rem 0;
            background-color: #f8f9fa;
        }
        
        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 2rem;
            color: #2c3e50;
        }
        
        .services-grid {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }
        
        .service-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }
        
        .service-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, #3498db, #9b59b6);
            border-radius: 50%;
            margin: 0 auto 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2rem;
        }
        
        .service-card h3 {
            margin-bottom: 1rem;
            color: #2c3e50;
        }
        
        .about {
            padding: 3rem 0;
        }
        
        .about-content {
            display: flex;
            flex-direction: column;
            gap: 2rem;
            align-items: center;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-image {
            flex: 1;
            background: linear-gradient(45deg, #667eea, #764ba2);
            height: 250px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            width: 100%;
        }
        
        /* Tablet styles */
        @media (min-width: 768px) {
            .nav-container {
                flex-direction: row;
                justify-content: space-between;
                align-items: center;
                text-align: left;
            }
            
            .nav-menu {
                flex-direction: row;
                gap: 2rem;
            }
            
            .hero h1 {
                font-size: 3rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
            
            .services-grid {
                flex-direction: row;
                flex-wrap: wrap;
            }
            
            .service-card {
                flex: 1;
                min-width: 250px;
            }
            
            .about-content {
                flex-direction: row;
                text-align: left;
            }
            
            .about-image {
                max-width: 400px;
            }
        }
        
        /* Desktop styles */
        @media (min-width: 1024px) {
            .container {
                padding: 0 2rem;
            }
            
            .hero {
                padding: 5rem 0;
            }
            
            .hero h1 {
                font-size: 4rem;
            }
            
            .services {
                padding: 4rem 0;
            }
            
            .services-grid {
                flex-wrap: nowrap;
            }
            
            .about {
                padding: 4rem 0;
            }
        }
        
        /* Large desktop styles */
        @media (min-width: 1200px) {
            .hero h1 {
                font-size: 4.5rem;
            }
            
            .service-card {
                padding: 3rem 2rem;
            }
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="container">
            <nav class="nav-container">
                <div class="logo">TechSolutions</div>
                <ul class="nav-menu">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1>Modern Tech Solutions</h1>
            <p>We help businesses thrive in the digital age with cutting-edge technology and expert consulting.</p>
            <a href="#services" class="btn-primary">Explore Our Services</a>
        </div>
    </section>

    <section class="services">
        <div class="container">
            <h2 class="section-title">Our Services</h2>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">💻</div>
                    <h3>Web Development</h3>
                    <p>Custom websites and web applications built with modern technologies and best practices.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">📱</div>
                    <h3>Mobile Apps</h3>
                    <p>Native and cross-platform mobile applications that engage users and drive business growth.</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">☁️</div>
                    <h3>Cloud Solutions</h3>
                    <p>Scalable cloud infrastructure and migration services to optimize your business operations.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="about">
        <div class="container">
            <h2 class="section-title">About TechSolutions</h2>
            <div class="about-content">
                <div class="about-text">
                    <p>With over 10 years of experience in the technology industry, TechSolutions has been helping businesses transform their digital presence and streamline their operations.</p>
                    <p>Our team of expert developers and consultants work closely with clients to deliver innovative solutions that drive real business results.</p>
                </div>
                <div class="about-image">
                    Our Team at Work
                </div>
            </div>
        </div>
    </section>
</body>
</html>
```

### Key Concepts Explained
- **Mobile-first approach**: Start with mobile styles, then enhance for larger screens
- **Media queries**: Apply different styles based on screen size
- **Breakpoints**: Common screen sizes (768px tablet, 1024px desktop)
- **Viewport meta tag**: Essential for responsive design
- **Flexible layouts**: Using flex-direction, flex-wrap for adaptability
- **Fluid typography**: Font sizes that scale with screen size
- **Responsive navigation**: Stack vertically on mobile, horizontal on desktop

### Exercise 5.1: Create a Responsive Photography Portfolio
Build a photographer's website with:
- Mobile-first approach
- Navigation that stacks on mobile, spreads on desktop
- Hero section with different font sizes for different screen sizes
- Gallery grid: 1 column on mobile, 2 on tablet, 3 on desktop
- Use media queries for at least 3 breakpoints (mobile, tablet, desktop)

### Exercise 5.2: Add Advanced Responsive Features
Enhance your photography portfolio:
- Make images responsive (use max-width: 100%)
- Add a hamburger menu icon for mobile (you can use ☰ character)
- Create different layouts for the about section on different screen sizes
- Use different padding/margins for mobile vs desktop
- Test your site by resizing the browser window

---

## Final Project Challenge: Complete Business Website

### Project Requirements
Create a complete business website that combines all concepts learned:

1. **Structure (HTML)**
   - Semantic HTML elements (header, nav, main, section, footer)
   - Proper heading hierarchy
   - Forms for contact section
   - Multiple pages or sections

2. **Styling (CSS)**
   - External CSS file
   - CSS variables for consistent colors/fonts
   - Advanced selectors and pseudo-classes
   - Animations and transitions

3. **Layout**
   - Flexbox for navigation and card layouts
   - CSS Grid for complex layouts (bonus)
   - Mobile-first responsive design
   - At least 3 media query breakpoints

4. **Content Sections**
   - Hero section with call-to-action
   - Services/Products section with cards
   - About section with text and images
   - Contact section with form
   - Footer with social links

### Assessment Criteria
- **Code Quality**: Clean, well-commented HTML/CSS
- **Design**: Visual appeal and professional appearance
- **Responsiveness**: Works well on mobile, tablet, and desktop
- **User Experience**: Easy navigation and clear information hierarchy
- **Technical Skills**: Proper use of HTML semantics and CSS techniques

---

## Additional Resources for Continued Learning

### Essential Tools
- **Code Editors**: VS Code, Sublime Text
- **Browser DevTools**: Chrome/Firefox Developer Tools
- **Validation**: W3C HTML/CSS Validators
- **Responsive Testing**: Browser responsive mode, responsivedesignchecker.com

### Next Steps
1. Learn CSS Grid for advanced layouts
2. Explore CSS animations and keyframes
3. Study accessibility (ARIA labels, semantic HTML)
4. Learn CSS preprocessors (Sass/SCSS)
5. Practice with CSS frameworks (Bootstrap, Tailwind)
6. Begin learning JavaScript for interactivity

### Practice Websites
- Build recreation projects of existing websites
- Create themed websites (restaurant, gym, portfolio, blog)
- Participate in coding challenges
- Contribute to open source projects

---

## Quick Reference: CSS Properties Cheatsheet

### Text & Fonts
- `font-family`, `font-size`, `font-weight`, `color`
- `text-align`, `line-height`, `text-decoration`

### Box Model
- `width`, `height`, `margin`, `padding`, `border`
- `box-sizing: border-box`

### Layout
- `display: flex`, `justify-content`, `align-items`
- `flex-direction`, `flex-wrap`, `gap`
- `position: relative/absolute/fixed/sticky`

### Visual
- `background-color`, `background-image`, `border-radius`
- `box-shadow`, `opacity`, `transform`

### Responsive
- `@media (min-width: 768px) { ... }`
- `max-width`, `width: 100%`
