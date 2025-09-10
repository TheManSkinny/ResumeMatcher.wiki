# FAQ

Q: Can I use SQLite for local dev?
A: Yes. Update the DbContext configuration and connection string.

Q: How are match scores calculated?
A: By server logic comparing CV/skills to job requirements (implementation-specific).

Q: Do I need admin role to post jobs?
A: Depends on your policy; default setup can restrict via [Authorize(Roles="Admin")].