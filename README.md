# Examination System

Atos final project: an online examination system. ASP.NET Core 8 Web API with EF Core and SQL Server, JWT authentication and role-based access (Admin and Student).

## Features

- **Accounts:** register, login, check email or username availability, email confirmation, forgot and reset password. Emails are sent with SendGrid.
- **Subjects:** list and view subjects; admins add, edit and delete them and see exam history per subject.
- **Questions:** questions with multiple choices, filtered by subject; add, edit and delete.
- **Exams:** paged exam list, exams by subject, questions per exam; admins add, edit and delete exams.
- **Students:** get random questions for an exam, submit answers, view exam history.
- **Admin dashboard data:** counts of students, completed, passed and failed exams, a paged student list, and activating or deactivating users.
- **Real-time notifications:** a SignalR hub (`/adminhub`) that pushes notifications to admins.
- Swagger UI in development, CORS enabled for an Angular client on `http://localhost:4200`.

## Structure

```
ExaminationSystem-API/
  Domain/          entities (Subject, Question, Choice, Exam, StudentExam, ...) and interfaces
  Application/     DTOs and email templates
  Infrastructure/  EF Core DbContext, migrations, JWT config, SendGrid email service
  WebUI/           controllers, SignalR hub, Program.cs, configuration
ExaminationSystem-Sql/   Script.sql, backup (.bak) and .bacpac of the database
```

## API overview

| Controller | Endpoints |
| --- | --- |
| `api/Account` | Login, Register, CheckUserAvailability, ForgotPassword, ResetPassword, HandleEmailConfirmation |
| `api/Subject` | AllSubjects, {id}, Examhistory/{subjectId}, AddSubject, EditSubject, DeleteSubject |
| `api/Question` | AllQuestions, {id}, GetQuestionsBySubject, AddQuestion, update, delete |
| `api/Exam` | AllExams, GetExamById, GetQuestionsByExam, ExamsBySubject, AddExam, EditExam, DeleteExam |
| `api/Student` | GetRandomQuestions/{examId}, GetExamHistory/{studentId}, SubmitExamAnswers |
| `api/Admin` | AllStudentsNumbers, CompletedExamsNumbers, PassedExamsNumbers, FailedExamsNumbers, AllStudents, {id}/status |

## Run it

Requires the .NET 8 SDK and SQL Server.

1. Run `ExaminationSystem-Sql/Script.sql` in SQL Server (it creates the `ExaminationSystem` database), or restore the `.bak`.
2. Set the connection string (`ConnectionStrings:Connection`), the JWT secret (`JwtConfig:Secret`) and the SendGrid settings with user secrets or environment variables. Do not commit real values.
3. Run the API from `ExaminationSystem-API/WebUI` with `dotnet run`.

## License

MIT. See [LICENSE](LICENSE).
