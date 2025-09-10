# Data Model

Entities (typical)
- User: Id, Email, PasswordHash, Role, CreatedAt
- Job: Id, Title, Description, Requirements, Salary, CreatedBy, CreatedAt
- Application: Id, JobId, UserId, Status, Notes, MatchScore, IsShortlisted, ReviewedAt
- CvFile: Id, UserId, FileName, ContentType, Blob/Path, UploadedAt

Relationships
- User 1..* Applications
- Job 1..* Applications
- User 1..1 CvFile (typical)

Migrations
- Add: dotnet ef migrations add <Name>
- Apply: dotnet ef database update