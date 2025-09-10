# Architecture

Overview
- ASP.NET Core Razor Pages (.NET 9)
- Entity Framework Core (SQL Server)
- Bootstrap 5 + Font Awesome

Folders
- Pages: Razor Pages (AddJob, Applications, AdminDashboard, Login, Register)
- Data: DbContext and entity configurations
- Controllers: Web API (e.g., JobApiController)
- Migrations: EF Core schema history
- wwwroot: static assets (css, js)

Request flow
Browser -> Razor Pages/Controllers -> Services/DbContext -> SQL Server -> Response

AuthN/AuthZ
- Cookie auth with roles (JobSeeker, Admin).