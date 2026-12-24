# Online-Shopping
E-Commerce Website
------------------------------------------------------------------------------

Project: Grocery & Daily Needs E-Commerce Website

Act as a senior full-stack developer, UI/UX designer, and software architect. Build a complete, modern, responsive, and production-ready grocery e-commerce website where customers can browse groceries, purchase daily essentials, make online payments, and track their orders.

The website should have a professional design, smooth user experience, and fully functional frontend and backend.

1. Technology Stack

Frontend:

React.js with Vite
Tailwind CSS
React Router DOM for navigation
Axios for API requests
Context API or Redux Toolkit for state management
Lucide React for icons

Backend:

Node.js
Express.js
REST API architecture
MongoDB with Mongoose

Authentication:

JWT authentication
Secure password hashing with bcrypt
Customer registration and login
Role-based authentication for customers and administrators

Payment Integration:

Razorpay for Indian online payments
Support UPI, debit cards, credit cards, and net banking where enabled by the payment provider
Cash on Delivery option
Secure payment verification on the backend
Payment status and transaction history

Additional:

Cloudinary for product image storage
Environment variables for API keys and secrets
Backend validation and error handling
2. Website Design and Theme

Create a premium grocery shopping experience with a clean and modern interface.

Design guidelines:

Primary color: Fresh green (#16A34A)
Secondary color: Dark green (#14532D)
Background: White and light gray
Accent color: Orange for offers and discounts
Rounded product cards
Modern typography
Smooth hover effects and transitions
Consistent spacing and alignment
Responsive design for mobile, tablet, and desktop

The overall design should feel fresh, trustworthy, fast, and easy to navigate.

3. Customer Website Pages
A. Homepage

Create an attractive homepage containing:

Top announcement bar for special offers.
Header with logo and location selector.
Search bar with product suggestions.
Login and registration buttons.
Wishlist icon.
Shopping cart icon with item count.
Navigation menu with grocery categories.
Hero banner with promotional offers.
Shop by category section.
Best-selling products.
Fresh vegetables and fruits section.
Dairy and bakery products.
Snacks and beverages.
Household essentials.
Today's deals section.
Recommended products.
Recently viewed products.
Customer testimonials.
Newsletter subscription.
Footer with useful links, contact details, and social media icons.
B. Product Listing Page

Display products in a responsive grid.

Each product card must contain:

Product image.
Product name.
Brand.
Weight or quantity (500g, 1kg, 1L, etc.).
Original price.
Discounted price.
Discount percentage.
Rating.
Stock availability.
Add to Cart button.
Wishlist button.

Add functionality for:

Search products.
Filter by category.
Filter by brand.
Filter by price range.
Sort by price.
Sort by popularity.
Sort by customer rating.
Pagination or load more.
C. Product Details Page

Display detailed product information:

Multiple product images.
Product name and brand.
Product description.
Price and discounts.
Available sizes and quantities.
Product specifications.
Stock status.
Customer ratings and reviews.
Quantity selector.
Add to Cart.
Buy Now.
Related products.
Frequently bought together.
D. Shopping Cart Page

Build a fully functional shopping cart.

Features:

Add products to cart.
Increase or decrease quantity.
Remove products.
Display product images.
Display individual prices.
Calculate subtotal automatically.
Apply discount coupons.
Calculate delivery charges.
Display final order total.
Show minimum order requirements if configured.
Continue Shopping button.
Proceed to Checkout button.

Persist cart information for logged-in customers and guests.

E. Checkout Page

Create a simple multi-step checkout process.

Step 1: Delivery Address

Customer name.
Phone number.
House or flat number.
Street and area.
City.
State.
PIN code.
Save address functionality.

Step 2: Delivery Slot

Select available delivery date.
Select available delivery time slot.
Display unavailable slots as disabled.

Step 3: Order Summary

List purchased products.
Product quantities.
Subtotal.
Discount.
Delivery fee.
Taxes where applicable.
Final payable amount.

Step 4: Payment

Razorpay online payment.
Cash on Delivery.
Order confirmation.
F. Customer Authentication

Create:

Registration page.
Login page.
Forgot password page.
Reset password page.
Email or phone verification.
Logout functionality.

Allow customers to manage their accounts securely.

G. Customer Dashboard

Create a customer dashboard with:

Profile information.
Edit profile.
Saved delivery addresses.
My orders.
Order history.
Order details.
Track current orders.
Cancel eligible orders.
Wishlist.
Change password.
Logout.
H. Order Tracking Page

Display order progress using a visual timeline:

Order placed.
Payment confirmed.
Order processing.
Packed.
Out for delivery.
Delivered.

Show order ID, delivery address, estimated delivery information when available, and payment status.

I. Wishlist Page

Allow customers to:

Add products to wishlist.
Remove products.
Move products to cart.
View saved products.
4. Product Categories

Create the following grocery categories:

Fruits & Vegetables
Dairy & Bakery
Rice, Atta & Dal
Oil & Ghee
Snacks & Biscuits
Beverages
Personal Care
Cleaning & Household
Baby Care
Frozen Foods
Spices & Masalas
Meat & Seafood (if enabled by the store)

Use attractive category images and relevant sample products.

5. Admin Dashboard

Create a separate and secure admin panel.

Admin dashboard should contain:

Dashboard Overview
Total revenue.
Total orders.
Total customers.
Total products.
Pending orders.
Delivered orders.
Sales charts.
Recent orders.
Product Management
Add products.
Edit products.
Delete products.
Upload product images.
Set product prices.
Set discount prices.
Manage categories.
Manage product stock.
Mark products as featured.
Enable or disable products.
Order Management
View all orders.
View order details.
Update order status.
Confirm orders.
Process orders.
Update delivery status.
Cancel orders.
Manage refunds where supported.
View payment information.
Customer Management
View customers.
View customer details.
View order history.
Manage customer accounts.
Coupon Management
Create discount coupons.
Set coupon codes.
Percentage discounts.
Fixed discounts.
Minimum order amount.
Expiry dates.
Usage limits.
Enable or disable coupons.
Inventory Management
Monitor available stock.
Update inventory.
Low-stock alerts.
Out-of-stock alerts.
Automatically decrease inventory after successful order placement.
Restore inventory after eligible cancellations or failed order workflows.
Delivery Management
Manage delivery areas by PIN code.
Configure delivery charges.
Configure minimum order amount.
Manage delivery time slots.
Enable or disable Cash on Delivery.
6. Backend and Database Architecture

Create a clean and scalable backend with separate models and controllers.

Create these MongoDB collections:

Users
Products
Categories
Cart
Orders
Payments
Reviews
Wishlists
Coupons
Addresses
Inventory
DeliverySlots

Create REST APIs for:

Authentication:

POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/forgot-password
POST /api/auth/reset-password

Products:

GET /api/products
GET /api/products/:id
POST /api/products
PUT /api/products/:id
DELETE /api/products/:id

Categories:

GET /api/categories
POST /api/categories
PUT /api/categories/:id
DELETE /api/categories/:id

Cart:

GET /api/cart
POST /api/cart
PUT /api/cart/:productId
DELETE /api/cart/:productId

Orders:

POST /api/orders
GET /api/orders/my-orders
GET /api/orders/:id
PUT /api/orders/:id/cancel

Payments:

POST /api/payments/create-order
POST /api/payments/verify
POST /api/payments/webhook

Admin:

GET /api/admin/dashboard
GET /api/admin/orders
GET /api/admin/customers
GET /api/admin/products

Implement validation, authorization, error handling, and pagination for relevant APIs.

7. Payment Gateway Integration

Integrate Razorpay.

Payment workflow:

Customer adds products to cart.
Customer proceeds to checkout.
Backend validates product prices, stock, and delivery eligibility.
Backend calculates the final order amount.
Backend creates a Razorpay order.
Frontend opens Razorpay Checkout.
Customer completes payment.
Backend verifies payment signature.
Backend updates payment and order status.
Customer receives an order confirmation.

Important security requirements:

Never expose Razorpay secret keys in frontend code.
Never trust the amount sent by the frontend.
Verify payments on the backend.
Validate Razorpay webhook signatures.
Prevent duplicate order processing.
Handle failed, pending, and successful payments.
Use database transactions or equivalent safe inventory reservation and order-processing logic.
8. Additional Functional Features
Real-time cart updates.
Product search with suggestions.
Coupon and discount system.
Delivery PIN code validation.
Order confirmation notifications.
Email notifications for order updates.
Mobile-friendly navigation.
Loading skeletons.
Toast notifications.
Empty cart state.
Empty wishlist state.
Error pages.
404 page.
SEO-friendly page titles and metadata.
Lazy loading of product images.
Basic accessibility support.
9. Security Requirements
Secure authentication and authorization.
Password hashing.
Input validation and sanitization.
Rate limiting for authentication endpoints.
Secure cookie or token handling.
CORS configuration.
Helmet security headers.
Protection against common web vulnerabilities.
Admin-only route protection.
Payment verification.
Server-side price calculations.
Secrets stored in environment variables.
Never trust client-side order totals or inventory information.
10. Project Folder Structure

Organize the project into two main directories:

Frontend:

src/components
src/pages
src/layouts
src/context
src/hooks
src/services
src/utils
src/assets
src/routes

Backend:

config
controllers
models
routes
middleware
services
utils
validators

Include:

package.json
.env.example
README.md
API documentation
Database seed scripts
11. Sample Data

Create at least 30 realistic sample grocery products with:

Product names.
Product descriptions.
Product images.
Categories.
Brands.
Weight or volume.
Original prices in INR.
Discount prices in INR.
Stock quantities.
Ratings.

Use realistic Indian grocery products such as:

Aashirvaad Atta.
India Gate Basmati Rice.
Amul Milk.
Mother Dairy Curd.
Fresh Bananas.
Fresh Tomatoes.
Tata Salt.
Fortune Sunflower Oil.
Parle-G Biscuits.
Maggi Noodles.

Use INR (₹) for all prices.

12. Deployment Requirements

Prepare the application for deployment.

Frontend:

Vercel or Netlify.

Backend:

Render, Railway, or another Node.js hosting provider.

Database:

MongoDB Atlas.

Image storage:

Cloudinary.

Configure production environment variables and provide deployment instructions.

13. Final Development Instructions

Build the entire application step by step.

Development priorities:

Set up the project and folder structure.
Create the responsive frontend design.
Build reusable UI components.
Implement backend APIs.
Connect MongoDB.
Implement customer authentication.
Implement product and category management.
Implement cart and checkout.
Integrate Razorpay.
Implement order management.
Build the admin dashboard.
Test all major workflows.
Prepare the application for deployment.

IMPORTANT:

Do not create a static website or a frontend-only prototype.
All important buttons must work.
Connect frontend pages to real backend APIs.
Use real database persistence.
Use secure payment processing.
Make the admin dashboard functional.
Avoid unnecessary complexity.
Do not leave major features as dummy buttons or unfinished placeholders.
Provide complete, working code rather than just explanations.
Run the application and fix errors before considering the project complete.

The final result should be a professional, production-oriented grocery e-commerce platform with a smooth shopping experience, reliable backend, secure payments, and a fully functional admin panel.
