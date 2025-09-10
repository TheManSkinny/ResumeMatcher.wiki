# Getting Started

Prerequisites
- .NET SDK 9
- SQL Server (LocalDB/Express works)
- PowerShell (Windows) or a terminal

Setup
1) Copy appsettings.json and set ConnectionStrings:DefaultConnection.
2) Restore, migrate, and run:
   dotnet restore
   dotnet tool install --global dotnet-ef
   dotnet ef database update
   dotnet run
3) Open http://localhost:5000 (or the shown URL).

Useful commands
- Build: dotnet build
- Run: dotnet run
- New migration: dotnet ef migrations add <Name>
- Update DB: dotnet ef database update