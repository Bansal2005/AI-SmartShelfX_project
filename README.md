# SmartShelfX – AI-Powered Inventory Management System

## 📌 Project Overview
SmartShelfX is a smart inventory management system designed to automate stock monitoring and decision-making using AI-assisted insights. The platform helps organizations reduce stock shortages and overstocking by providing real-time inventory tracking, role-based access, and intelligent restocking support. It is built using a modern backend architecture with secure authentication and scalable design.

---

## 🎯 Problem Statement
Traditional inventory systems rely on manual tracking and fixed reorder rules, which often lead to stockouts, excess inventory, and inefficient warehouse operations.

---

## 🛠️ Implementation
SmartShelfX implements a role-based, secure backend system with real-time inventory tracking and AI-assisted demand analysis to automate inventory decisions and improve operational efficiency.

---

## 🧩 System Analysis (Module-Wise)

### **Module 1: User & Role Management**
Handles secure user authentication and authorization with defined roles such as Admin, Warehouse Manager, and Vendor.

### **Module 2: Inventory Management**
Manages product details, stock levels, reorder thresholds, and vendor assignments.

### **Module 3: Stock Transactions**
Records stock-in and stock-out operations with timestamps for accurate inventory tracking.

### **Module 4: AI-Based Demand Forecasting**
Analyzes historical inventory data to identify low-stock risks and demand trends.

### **Module 5: Auto-Restocking & Purchase Orders**
Generates restocking suggestions and purchase orders when stock reaches critical levels.

### **Module 6: Alerts & Notifications**
Triggers alerts for low stock, reorder requirements, and inventory updates.

### **Module 7: Analytics & Dashboard**
Provides insights into inventory trends, usage patterns, and system performance.

---

## 🗄️ Database Design

- **Users Table**  
  Stores user credentials, role information, and authentication details.

- **Roles Table**  
  Defines system roles and permissions.

- **Products Table**  
  Maintains product details including stock quantity and reorder limits.

- **Stock Transactions Table**  
  Logs inventory movement such as stock-in and stock-out events.

- **Purchase Orders Table**  
  Tracks order status, quantities, and vendor information.

---

## ⚙️ Technology Stack

- **Backend:** Java, Spring Boot  
- **Security:** Spring Security, JWT Authentication  
- **Database:** MySQL  
- **ORM:** Hibernate / JPA  
- **API Testing:** Postman  
- **Build Tool:** Maven  
- **Version Control:** Git & GitHub  

---

## 🚀 How to Run the Project

### Prerequisites
- Java 17+
- Maven
- MySQL
- Postman (for API testing)



## 📊 Project Presentation
The project presentation is available
- `SmartShelfX_Finalppt.pptx`
