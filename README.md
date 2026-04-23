🍽️ Food Delivery Web Application

A full-stack Java-based web application that allows users to browse restaurants, explore menus, manage a cart, and place orders — inspired by platforms like Swiggy and Zomato.

---

🚀 Project Overview

This application is built using Java Servlets and JSP for backend processing, HTML/CSS for frontend UI, and MySQL for database management. It demonstrates end-to-end functionality of an e-commerce-style food ordering system with real-time data handling and session management.

---

✨ Features

- Dynamic restaurant listing from database
- Menu display based on selected restaurant
- Add to cart with quantity management
- Session-based cart handling
- Order placement with database transaction support
- Order confirmation with Order ID and total amount
- Clean and simple user interface

---

🛠️ Tech Stack

- Frontend: HTML, CSS
- Backend: Java (Servlets, JSP)
- Database: MySQL
- Server: Apache Tomcat
- Build Tool: Maven
- Version Control: Git & GitHub
- CI/CD: GitHub Actions

---

⚙️ CI/CD Pipeline

This project includes a CI/CD pipeline using GitHub Actions.

Pipeline Workflow:

- Triggered automatically on code push to "main" branch
- Builds project using Maven
- Runs test cases
- Packages application into deployable artifact

👉 This ensures automated build and consistent release process

---

📁 Project Structure

src/
 ├── servlet/
 │    ├── HomeServlet.java
 │    ├── MenuServlet.java
 │    ├── CartServlet.java
 │    ├── PlaceOrderServlet.java
 │
 ├── dao/
 │    ├── RestaurantDaoImpl.java
 │    ├── MenuItemDaoImpl.java
 │    ├── OrderDaoImpl.java
 │    ├── OrderItemDaoImpl.java
 │
 ├── model/
 │    ├── Restaurant.java
 │    ├── MenuItem.java
 │    ├── CartItem.java
 │    ├── Order.java
 │    ├── OrderItem.java

WebContent/
 ├── index.jsp
 ├── home.jsp
 ├── menu.jsp
 ├── cart.jsp
 └── orderConfirmation.jsp

---

💡 How It Works

1. Home Page: Displays restaurants from database
2. Menu Page: Shows menu items using "MenuServlet"
3. Cart Page: Manages items using session tracking
4. Order Placement: Stores order and items in database
5. Confirmation Page: Displays order details

---

🧠 Learning Outcomes

- Implemented MVC architecture using Servlets and JSP
- Integrated frontend and backend components
- Performed database operations using JDBC
- Managed sessions for cart functionality
- Built and automated application using CI/CD pipeline

---

📷 Demo

🎥 Demo Video:
https://drive.google.com/file/d/1LPYwRGPlKwSD4T0c5458ea89zLA6ANHj/view

💻 GitHub Repository:
https://github.com/Prashanth415/CI-CD-Pipeline-for-Food-Delivery-Backend-System

---

📌 Author

Prashanth A
GitHub: https://github.com/Prashanth415

---

🏷️ Tags

"Java" "Servlets" "JSP" "MySQL" "Web Development" "CI/CD" "GitHub Actions" "Food Delivery App"
