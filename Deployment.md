# Deployment

General
- Build and run: dotnet publish -c Release
- Apply migrations on startup or via CI/CD step: dotnet ef database update

Azure App Service
- Publish from VS Code or GitHub Actions
- Configure ConnectionStrings > DefaultConnection in App Settings

Container (optional)
- Build: docker build -t resumematcher .
- Run: docker run -p 8080:8080 -e ConnectionStrings__DefaultConnection="..." resumematcher

Website (examples)
- https://resumematcher.azurewebsites.net (once deployed)