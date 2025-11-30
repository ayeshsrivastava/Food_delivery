# Foodie — Food Delivery Static Demo

Foodie is a static front-end HTML prototype for a food delivery app UI. It demonstrates a modern, responsive UI for featured dishes, restaurant listings, categories, testimonials, and a contact form.

Author: Ayesh Srivastava

## Project Files
- `index.html` — simple redirect to `food_delivery.html` (used as entry point)
- `food_delivery.html` — main static page with all UI sections
- `netlify.toml` — Netlify configuration (publishes the repository root)

## Notable Features
- Responsive hero and search
- Featured dish cards with badges and add-to-cart buttons
- Restaurants list and featured restaurants
- Customer testimonials and contact form
- App download promotional section

## Build & Deploy (no build step needed)
This project is a static site that requires no build step. You can deploy it to Netlify in two ways:

### Auto-deploy from GitHub (recommended)
1. Go to https://app.netlify.com and sign in with GitHub.
2. Click **New site from Git** → pick **GitHub** and authorize Netlify.
3. Select `ayeshsrivastava/Food_delivery` repository.
4. For *Build command*, leave blank. For *Publish directory*, enter `/` or leave blank.
5. Click **Deploy site**. Your site will be published under a Netlify subdomain.

### Manual deploy (drag & drop)
1. Create a ZIP with `index.html` and `food_delivery.html` (or upload the full repository folder) and drag it into the Netlify dashboard `Sites` → `Add new site` → `Deploy manually`.

### Optional: serve `food_delivery.html` directly at root
If you prefer to serve the main page directly at the root URL (no redirect), rename `food_delivery.html` to `index.html`. Update any links or paths if you choose this option.

## Netlify Settings & Extras
- Custom Domain: add in Site settings → Domain management, then update your DNS provider records.
- HTTPS: Netlify provides automatic HTTPS with Let's Encrypt.
- Redirects & routing: add a `_redirects` file or `netlify.toml` for custom rules.
- Forms: Netlify supports form handling via data-netlify attributes if you want to capture contact submissions without a server.

## Local Preview
Open `food_delivery.html` directly in your browser or run a simple static server locally:
```powershell
python -m http.server 8000
# then open http://localhost:8000/food_delivery.html in your browser
```

## Next steps I can do for you (pick any)
- Rename `food_delivery.html` to `index.html` so the site root shows the page directly.
- Integrate a Netlify form (capture submissions and store in Netlify UI).
- Add a simple CI/CD netlify.toml or GitHub Actions for more advanced flows.
- Improve mobile nav and accessibility features.

If you want me to perform any of those tasks, tell me which and I'll implement it and push to the repo.

---
Made with ❤️ by Ayesh
<<<<<<< HEAD
Foodie - Food Delivery Platform
A modern, responsive food delivery web application that connects hungry customers with their favorite restaurants. Order delicious meals online and get them delivered fast, fresh, and hot to your doorstep.

Author: Ayesh Srivastava
Degree: BTech CSE - Data Science

🎯 Overview
Foodie is a comprehensive food delivery platform designed to provide users with a seamless ordering experience. The platform showcases featured dishes, restaurant partners, and customer testimonials, making it easy for users to browse, select, and order food from their favorite restaurants.

The application emphasizes user-friendly design and fast, reliable delivery service, with a focus on maintaining food quality and ensuring customer satisfaction.

✨ Features
For Customers
Browse Featured Dishes - Explore popular and highly-rated dishes from top restaurants

Restaurant Discovery - Search and filter restaurants by cuisine type and ratings

Category Filtering - Find exactly what you're craving with organized food categories

Special Promotions - Access exclusive offers like "FIRST30" discount code

Ratings & Reviews - View customer reviews and restaurant ratings

Mobile-Friendly - Fully responsive design for ordering on the go

App Integration - Download the mobile app for exclusive deals

Platform Capabilities
Multi-Cuisine Support - Italian, Japanese, American, Indian, and more

Real-Time Ratings - Live restaurant ratings from verified customers

Featured Content - Handpicked restaurants and trending dishes

Customer Testimonials - Build trust through authentic user reviews

Contact System - Easy communication channels for customer inquiries

📁 Project Structure
text
food_delivery.html
├── Navigation & Header
├── Hero Section (Main CTA)
├── Featured Dishes Section
├── Browse by Category
├── Partner Restaurants
├── Featured Restaurants (with ratings)
├── Customer Testimonials
├── Call-to-Action Section
├── Download App Section
└── Footer & Contact
🔑 Key Sections
1. Featured Dishes
Displays six popular dishes with descriptions:

Gourmet Burger

Margherita Pizza

Spicy Ramen

Garden Salad

Chocolate Cake

Sushi Platter

2. Restaurant Partners
Six featured partner restaurants:

Gourmet Haven

Burger Hub

Noodle Express

Spice Route

Pizza Paradise

Healthy Bites

3. Featured Restaurants
Premium restaurant listings with ratings:

Pizza Palace - Italian • Pizza • ⭐ 4.8

Burger Hub - Fast Food • Burgers • ⭐ 4.6

Sushi World - Japanese • Sushi • ⭐ 4.7

4. Customer Reviews
Real testimonials highlighting:

Fast and reliable delivery

Wide restaurant selection

User-friendly interface

Excellent customer support

💻 Technologies Used
Frontend
HTML5 - Semantic markup and structure

CSS3 - Styling and responsive design

JavaScript - Interactive functionality and user interactions

Design Principles
Responsive Web Design

Mobile-First Approach

User Experience (UX) Optimization

Accessibility Standards

Platforms
Web Application

Mobile Application (separate download)

🚀 Getting Started
Prerequisites
Modern web browser (Chrome, Firefox, Safari, Edge)

Internet connection

Mobile device or desktop computer

Installation
Save the HTML file to your local system

Open in a web browser - Simply double-click the food_delivery.html file or open it through your browser

No additional setup required - The application is a standalone HTML file

Running Locally
bash
# Option 1: Direct file opening
# Double-click food_delivery.html

# Option 2: Using Python HTTP Server
python -m http.server 8000

# Option 3: Using Live Server (VS Code Extension)
# Install Live Server extension and run with Alt+L, Alt+O
📱 Usage
As a Customer
Browse Dishes - Start by exploring featured dishes in the "Featured Dishes" section

Search Restaurants - Use the "Browse by Category" section to filter by cuisine type

Check Ratings - Review restaurant ratings and customer testimonials before ordering

Apply Promo Code - Use code "FIRST30" at checkout for discounts

Place Order - Select items and proceed to checkout

Track Delivery - Use the mobile app for real-time delivery tracking

As a Restaurant Partner
Register - Join the Foodie partner network

List Menu Items - Add your dishes with photos and descriptions

Manage Orders - Receive and fulfill customer orders through the platform

Monitor Performance - Track ratings and customer reviews

🏪 Restaurant Partners
Foodie partners with a diverse range of restaurants:

Restaurant	Cuisine	Rating
Pizza Palace	Italian	⭐ 4.8
Burger Hub	Fast Food	⭐ 4.6
Sushi World	Japanese	⭐ 4.7
Gourmet Haven	Fine Dining	-
Noodle Express	Asian	-
Spice Route	Indian	-
🎉 Special Offers
Current Promotions
FIRST30 - Get exclusive discount on your first order

How to Redeem
Add items to your cart

Enter promo code: FIRST30

Discount applied automatically at checkout

👥 User Experience
Key Highlights
Fast Ordering - Quick and intuitive checkout process

Hot Delivery - Optimized delivery routes ensure food arrives hot and fresh

Wide Selection - Hundreds of dishes from partner restaurants

Quality Assurance - Verified ratings from real customers

24/7 Support - Customer support team available round the clock

Secure Payments - Multiple payment options with secure transactions

Customer Testimonials
"Foodie makes ordering food so easy and quick! The delivery is always on time and the food is hot."

"Great selection of restaurants and amazing offers. Highly recommend to all food lovers!"

"The app is super user-friendly and the customer support is fantastic. Love Foodie!"

📞 Contact & Support
Get in Touch
Contact Form - Available on the platform for inquiries

Customer Support - Dedicated support team for order assistance

Feedback - Share your suggestions and experiences


Channels
Email: [contact@foodie.app]

Phone: [Support hotline]

In-app Chat: Available 24/7
=======
# Foodie — Static HTML Demo

This repository contains a single-page static HTML prototype for a food delivery UI (`food_delivery.html`). Below are quick instructions for deploying to Netlify.

## Recommended repo structure
- index.html — redirects to `food_delivery.html` (already included)
- food_delivery.html — main app page (already included)
- netlify.toml — Netlify configuration (root publish)

## Deploy to Netlify (GitHub + Netlify continuous deploy)
1. Go to https://app.netlify.com and sign in with GitHub.
2. Click **New site from Git** and authorize Netlify to access your GitHub account if prompted.
3. Select the `ayeshsrivastava/Food_delivery` repository.
4. Configure build settings:
   - Build command: (leave blank)
   - Publish directory: `/` or leave blank (root)
5. Click **Deploy site**. Netlify will build (no build for static assets) and publish the site.

Once published, your site will be available under a default Netlify subdomain and site URL.

## Quick deploy (drag & drop)
1. Alternatively, open the Netlify dashboard and click **Sites** → **Add new site** → **Deploy manually**
2. Drag and drop a ZIP containing `index.html` and `food_delivery.html`, or the project folder.

## Custom domain & HTTPS
1. In the Netlify site settings, add a custom domain and update DNS settings for that domain.
2. Netlify automatically provisions an SSL certificate (Let's Encrypt) for your site.

## Notes
- If you prefer `food_delivery.html` to be served at the root (no redirect), rename it to `index.html`.
- If you have a real build (React/Vite/Next.js), set the build command and output folder in the Netlify UI or `netlify.toml`.

If you want, I can:
- Rename `food_delivery.html` to `index.html` for a root page, or embed content directly under the root.
- Add a simple contact form handler (Netlify Forms) or other enhancements.
>>>>>>> 733a5b7 (chore: add index redirect, netlify config, README with deploy steps)
