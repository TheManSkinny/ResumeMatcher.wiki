# Configuration

appsettings.json
- ConnectionStrings:DefaultConnection
- Logging (optional)
- AllowedHosts: "*"

Environment variables (override)
- ConnectionStrings__DefaultConnection
- ASPNETCORE_ENVIRONMENT (Development/Production)

Secrets (local)
- dotnet user-secrets init
- dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<value>"