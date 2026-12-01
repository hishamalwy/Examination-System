# Examination System

Atos final project. An online examination system with an ASP.NET Core API in `ExaminationSystem-API`. The Angular front end lives in the separate repository [ExaminationSystem-Angular](https://github.com/hishamalwy/ExaminationSystem-Angular).

## What it has

- Layered solution: `Domain`, `Application`, `Infrastructure` and the API project.
- Domain models: subjects, questions with choices, exams, exam questions, student exams and the answers students give.
- Authentication with JWT: register, login, email confirmation, forgot and reset password, and user status updates.
- DTOs for exams, exam history by subject and exam submission.

## Run it

Requires the .NET SDK and SQL Server. Configure the connection string, JWT settings and email settings for your environment (user secrets or environment variables), then run the API project from `ExaminationSystem-API`.

## License

MIT. See [LICENSE](LICENSE).
