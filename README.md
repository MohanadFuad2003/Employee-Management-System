<h1 align="center">🏢 Employee Management System</h1>

<p align="center">
  A layered <b>ASP.NET Core</b> solution with a secured <b>REST API</b>, an <b>HR portal</b> and an <b>employee self-service portal</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-Web%20API%20%2B%20MVC-512BD4?style=for-the-badge" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Stored%20Procedures-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

---

## 💡 The idea

A company needs one place for the data of its employees. The HR team adds employees, updates their salary and department, searches for them and deletes them. The employee has a separate portal to create an account, sign in and see their own profile only.

The first page asks the visitor which portal they want: **HR** or **Employee**. Both portals use the same REST API, and the API decides what each one is allowed to do.

## 🔄 How a request works

```mermaid
sequenceDiagram
    participant U as User
    participant W as MVC web app
    participant A as REST API
    participant D as SQL Server
    U->>W: Sign in
    W->>A: Login request
    A->>D: Stored procedure
    D-->>A: User and role
    A-->>W: JWT token
    W->>A: Next requests with the token
    A->>A: Check the role
    A-->>W: Data, or access denied
```

## 👥 Roles

| Role | What they can do |
|---|---|
| 🧑‍💼 HR | Create, view, update, delete and search employees |
| 🙋 Employee | Register, sign in and view their own profile |

## 🧱 Architecture

```mermaid
flowchart LR
    A[WEB-MCV<br/>HR and Employee portals] -->|HTTP + JWT| B[HRSYS.API<br/>Controllers]
    B --> C[HRSYS.Application<br/>Services]
    C --> D[HRSYS.Domain<br/>Entities, DTOs, Interfaces]
    C --> E[HRSYS.Infrastructure<br/>Repositories, SqlHelper]
    E --> F[(SQL Server<br/>Stored procedures)]
```

| Project | Responsibility |
|---|---|
| `HRSYS.Domain` | Entities, DTOs and repository interfaces shared by all layers |
| `HRSYS.Application` | Business services (`EmployeeService`, `UserService`) |
| `HRSYS.Infrastructure` | Data access with ADO.NET and SQL Server stored procedures |
| `HRSYS.API` | REST API, JWT token generation, role-based authorization, Swagger |
| `WEB-MCV` | MVC web app with the HR portal and the employee portal |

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
3. In `HRSYS/HRSYS/appsettings.json`, set the connection string and write your own JWT key.
4. Set the API base URL in `HRSYS/WEB-MCV/appsettings.json`.
5. Run **HRSYS.API** first, then **WEB-MCV**. Swagger opens at `/swagger`.

---

<p align="center">Built by <a href="https://github.com/MohanadFuad2003">Muhannad Al-Oshaibe</a></p>
