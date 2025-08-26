# 🛒 Talabat E-Commerce Web API  
[![.NET Core](https://img.shields.io/badge/.NET%20Core-8.0-blueviolet)](https://dotnet.microsoft.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmedsaleh%20347-blue?logo=linkedin)](https://www.linkedin.com/in/ahmedsaleh374/)
## 📌 Overview  
This project is a **.NET Web API** built with a clean architecture approach (**Onion Architecture**).  
It implements core backend features required for an e-commerce platform, including authentication, product management, payments, and caching.  

---
## 🏗️ Project Structure

### 🔹 Talabat.Core
Contains the **core business logic**, entities, interfaces, and specifications.
- `BaseEntity.cs`
- `BasketItem.cs`
- `CustomerBasket.cs`
- `Product.cs`
- `ProductBrand.cs`
- `ProductType.cs`
- `UnitOfWork.cs`

**Dependencies**
- Identity  
- OrderAggregation  
- Repositories  
- Services  
- Specifications  

---

### 🔹 Talabat.Repository
Handles **data access** and repository implementations.
- `BasketRepository.cs`
- `GenericRepository.cs`
- `SpecificationEvaluator.cs`
- `UnitOfWork.cs`

**Dependencies**
- Data  
- Identity  

---

### 🔹 Talabat.Services
Contains **business logic and service implementations**.
- `OrderService.cs`
- `PaymentService.cs`
- `TokenService.cs`

---

### 🔹 Talabat.Apis
The **API layer** that exposes RESTful endpoints for the application.
- **Controllers** → API endpoints for products, baskets, orders, and payments  
- **DTOs** → Data transfer objects  
- **Errors** → Centralized error handling  
- **Extensions** → Dependency injection helpers  
- **Middlewares** → Exception handling & logging  

Files:
- `Program.cs`  
- `appsettings.json`  
- `appsettings.Development.json`  
- `Talabat_Apis.http`

---

## ⚡ Core Features & Patterns  
- ✅ **Unit of Work & Generic Repository Pattern**  
- ✅ **Specification Pattern** for flexible queries  
- ✅ **Onion Architecture** for separation of concerns  

---

## 🔐 Authentication & Authorization  
- 🔑 **JWT Authentication** for secure access  
- 👥 **ASP.NET Core Identity** for user management and roles  

---

## 🛠 Development Features  
- 🌐 **RESTful API** with **Swagger Documentation**  
- 📄 **Pagination** for large dataset handling  
- 🚫 **Global Exception Handling** & **Not Found Endpoints**  
- 🗄 **SQL Server** as development database  
- 💳 **Stripe Payment Integration** for checkout  
- ⚡ **Redis Caching** for performance optimization  

---

## 🚀 Tech Stack  
- **.NET 8 / ASP.NET Core Web API**  
- **Entity Framework Core**  
- **SQL Server**  
- **Redis**  
- **Stripe API**  

---

## 📖 API Documentation  
Swagger UI  

---
💳 Payment Integration (Stripe)

Stripe is used for handling secure payments.
Configure your Stripe API Keys inside appsettings.json.
---
📌 Future Improvements

🛍 Shopping Cart & Order Management
📦 Inventory Management
📧 Email Notifications
