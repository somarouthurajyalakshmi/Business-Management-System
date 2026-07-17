# Business Management System

A full-stack **Business Management Web Application** built using **Spring Boot**, **Thymeleaf**, and **MySQL**.

This application helps businesses efficiently manage customers, inventory, and orders with secure authentication and role-based access control.

---

## 🚀 Features

- **Customer Management** – Add, update, and delete customer records
- **Inventory Management** – Track stock levels and product pricing
- **Order Management** – Create and manage customer orders
- **User Authentication** – Secure login for Admin and Staff
- **Role-Based Access Control** – Different permissions for Admin and Users
- **Dynamic UI** – Built with Thymeleaf templates
- **MySQL Database Integration**

---

## 🛠️ Technologies Used

| Technology       | Purpose                          |
|------------------|----------------------------------|
| Spring Boot      | Backend Framework                |
| Thymeleaf        | Server-side Template Engine      |
| MySQL            | Database                         |
| Spring Data JPA  | Database Operations              |
| Maven            | Build Tool                       |
| HTML, CSS        | Frontend Styling                 |

---

## 📸 Project Screenshots

### Home Page
![Home Page](images/home.png)

### Login Page
![Login Page](images/login.png)

### Admin Panel
![Admin Panel](images/admin-panel.png)

### User Panel
![User Panel](images/user-panel.png)

### Products / Inventory
![Products](images/products.png)

> **Note:** Replace the image paths with your actual screenshots later.

---

## ⚙️ How to Run the Project

1. **Clone the repository**
```bash
git clone https://github.com/somarouthurajyalakshmi/Business-Management-System.git

2. **VS Code**
Open the project in your IDE (VS Code / Eclipse / IntelliJ) as a Maven Project.
Configure the database in
src/main/resources/application.properties:

propertiesspring.datasource.url=jdbc:mysql://localhost:3306/business_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
server.port=2330

3. Create a MySQL database named business_db.
4. Run the main class:
BusinessProjectApplication.java
5. Open your browser and go to:
http://localhost:2330/home

📁 Project Structure
Business-Management-System
 ├── src/main/java/com/business
 │    ├── controller
 │    ├── model
 │    ├── repository
 │    └── service
 ├── src/main/resources
 │    ├── templates
 │    └── application.properties
 └── pom.xml

 👩‍💻 Author
Somarouthu Rajyalakshmi

GitHub: somarouthurajyalakshmi
LinkedIn: somarouthurajyalakshmi