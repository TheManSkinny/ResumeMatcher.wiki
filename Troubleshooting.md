# Troubleshooting

DB connection fails
- Verify SQL Server is running and the connection string is correct.

Migrations issues
- Remove last migration and recreate:
  dotnet ef migrations remove
  dotnet ef migrations add Init
  dotnet ef database update

Static assets not loading
- Check _Layout.cshtml paths and that UseStaticFiles() is enabled.

Login not persisting
- Ensure cookie auth is configured and the app runs on a consistent base URL.