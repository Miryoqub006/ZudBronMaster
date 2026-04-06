# 🚀 ZudBron — Online Sport Field Booking System

**ZudBron** is a high-performance, mobile-oriented backend system designed for real-time sports facility reservations. The system is built with a focus on scalability, security, and low-latency data processing.

---

## 🛠 Tech Stack & Key Features

* **Architecture:** Developed using **Clean Architecture** principles, ensuring a strict separation of concerns between *Domain, Application, Infrastructure*, and *Presentation* layers.
* **Security:** Implemented robust **Role-Based Access Control (RBAC)** using **ASP.NET Core Identity** and **JWT Authentication** for secure endpoint communication.
* **Performance Optimization:** * Integrated **Redis Cache** to optimize read operations and significantly reduce database overhead during peak booking hours.
    * **Hybrid ORM Approach:** Leveraged **Entity Framework Core** for complex data tracking and **Dapper** for high-performance raw SQL queries.
* **Real-time Capabilities:** Engineered for real-time availability checking and instant booking confirmations.

---

## 🏗 System Architecture

The project follows the **Onion/Clean Architecture** pattern to maintain a highly testable and maintainable codebase:

1.  **Core (Domain & Application):** Contains business logic, entities, and use-case abstractions.
2.  **Infrastructure:** Handles external concerns like Database (EF Core/Dapper), Redis caching, and Identity services.
3.  **API (Presentation):** RESTful endpoints providing data to mobile and web clients.

---

## 🚀 Getting Started

### 1. Prerequisites
* [.NET 8 SDK](https://dotnet.microsoft.com/download)
* [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
* [Redis](https://redis.io/download) (or Docker Desktop to run Redis)

### 2. Installation
```bash
# Clone the repository
git clone [https://github.com/yourusername/ZudBron.git](https://github.com/yourusername/ZudBron.git)

# Navigate to the project folder
cd ZudBron

# Restore dependencies
dotnet restore
