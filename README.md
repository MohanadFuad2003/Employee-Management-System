<h1 align="center">🏢 Employee Management System</h1>

<p align="center">
  A layered <b>ASP.NET Core</b> solution with a secured <b>REST API</b>, an <b>HR dashboard</b> and an <b>employee self-service portal</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-Web%20API%20%2B%20MVC-512BD4?style=for-the-badge" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Stored%20Procedures-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

---

## ✨ Features

- 🔐 **JWT authentication** with two roles: **HR** and **Employee**
- 👥 **Employee management** for HR: create, view, update, delete and search employees
- 🙋 **Employee portal**: employees register, sign in and view their own profile
- 🔒 **Role-based endpoints**: HR-only and Employee-only actions are protected on the API
- 🌐 **MVC web apps** that talk to the API over HTTP (`HttpClient`) and keep the token in the session
- 📄 **Swagger UI** for exploring and testing the API

## 🧱 Architecture

```mermaid
flowchart LR
    A[MVC Web App<br/>HR dashboard + Employee portal] -->|HTTP + JWT| B[HRSYS.API<br/>Controllers]
    B --> C[HRSYS.Application<br/>Services]
    C --> D[HRSYS.Domain<br/>Entities, DTOs, Interfaces]
    C --> E[HRSYS.Infrastructure<br/>Repositories, SqlHelper]
    E --> F[(SQL Server<br/>Stored Procedures)]
```

| Project | Responsibility |
|---|---|
| `HRSYS.Domain` | Entities, DTOs and repository interfaces shared by all layers |
| `HRSYS.Application` | Business services (`EmployeeService`, `UserService`) |
| `HRSYS.Infrastructure` | Data access with ADO.NET and SQL Server stored procedures |
| `HRSYS.API` | REST API, JWT token generation, role-based authorization, Swagger |
| `WEB-MCV` | MVC web app: HR employee management and the employee portal |
| `HRSYS.WEB` | MVC web app: HR sign-in and dashboard |

## 🔌 API endpoints

| Method | Endpoint | Access |
|---|---|---|
| `POST` | `/api/Auth/register` | Public (HR users) |
| `POST` | `/api/Auth/login` | Public (HR users) |
| `GET` | `/api/Employee/GetAllEmployees` | Signed in |
| `GET` | `/api/Employee/getEmployeeById/{id}` | HR |
| `POST` | `/api/Employee/CreateEmployee` | HR |
| `PUT` | `/api/Employee/updateEmployee/{id}` | HR |
| `DELETE` | `/api/Employee/DeleteEmployeeByID/{id}` | HR |
| `POST` | `/api/Employee/register` | Public (employees) |
| `POST` | `/api/Employee/login` | Public (employees) |
| `GET` | `/api/Employee/profile` | Employee |

## 🛠️ Tech stack

- **Back-end:** ASP.NET Core 8 Web API, C#
- **Front-end:** ASP.NET Core MVC, Razor views, Bootstrap
- **Database:** SQL Server with stored procedures, ADO.NET (`Microsoft.Data.SqlClient`)
- **Security:** JWT Bearer authentication, role-based authorization
- **Tools:** Visual Studio, Swagger (Swashbuckle)

## ▶️ Getting started

1. Clone the repository.
2. Create the SQL Server database and its stored procedures.
3. Update the connection string and JWT settings in `HRSYS/appsettings.json`.
4. Set the API base URL in the MVC project's `appsettings.json`.
5. Run **HRSYS.API** first, then the MVC web app. Swagger opens at `/swagger`.

---

<p align="center">Built by <a href="https://github.com/MohanadFuad2003">Muhannad Al-Oshaibe</a></p>
