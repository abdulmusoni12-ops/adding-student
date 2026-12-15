# StudentMvcApp

ASP.NET Core MVC project with:
- EF Core
- SQLite database
- CRUD for students
- Data validation
- Bootstrap UI

## Run in VS Code

1. Open this folder in VS Code
2. Open Terminal
3. Run:

```bash
dotnet restore
dotnet run
```

The database file `students.db` will be created automatically on first run.

## Pages

- `/Students` - list all students
- `/Students/Create` - add student
- `/Students/Edit/{id}` - edit student
- `/Students/Delete/{id}` - delete student
- `/Students/Details/{id}` - view student details
