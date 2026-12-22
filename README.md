# Human Resources Management System Built with Test-Driven Development

A Java desktop HR system for managing employees, payroll, leave requests and performance evaluations, developed test-first: each module's behaviour was specified as JUnit tests before it was implemented. Administrators and employees get separate Swing interfaces.

| | |
|---|---|
| Course | CSE338 Software Testing, Validation and Verification, Ain Shams University |
| Term | Spring 2024 |
| Stack | Java 11+, Swing (IntelliJ GUI Designer), Maven, JUnit 5 and JUnit 4 |
| Type | Team project, 5 members |

## Features

| Module | Administrator | Employee |
|---|---|---|
| Employees | Add, edit and remove employees | View own profile |
| Payroll | Set employee payroll | View own payroll |
| Leave | Review, approve or reject leave requests | Submit leave requests and track their status |
| Performance | Record evaluations | View own evaluations |

Sign-in routes each user to the admin or employee dashboard.

## Testing approach

- **Test-driven development.** For each class (`Employee`, `Payroll`, `LeaveRequest`, `LeaveManagement`, `PerformanceEvaluation`, `HRMS`), tests were written first, then the implementation was written until they passed, then the code was refactored.
- **Unit tests** cover each class on its own, using `@BeforeEach` fixtures and ordered test cases.
- **Integration tests** cover `HRMS` working together with `LeaveManagement` (submitting, approving and querying leave across modules).
- **Two JUnit generations.** The JUnit 5 suite (`org.example.JUnit5`) is the main one. A JUnit 4 suite (`org.example.JUnit4`, with a `TestSuite` runner) shows the same tests written in the older API.

The [project report](docs/project-report.pdf) explains every test case, its purpose and its result.

## Run

```sh
mvn test                    # runs the test suites
```

The GUI forms (`*.form`) were built with the IntelliJ IDEA GUI Designer. To run the application, open the project in IntelliJ IDEA and run `LoginPage`.

## Repository structure

```
src/main/java/org/example/     domain classes: Employee, Payroll, LeaveRequest, LeaveManagement, PerformanceEvaluation, HRMS
src/main/java/*.java, *.form   Swing pages: login, admin, employee, payroll, leave and evaluation screens
src/test/java/org/example/JUnit5/   unit and integration tests (JUnit 5)
src/test/java/org/example/JUnit4/   JUnit 4 versions and test suite
docs/                          project report and task specification
```

## Team

Ahmed Ehab El-Baramony, Ahmed Mohamed Mostafa, Hesham El-Afandi, Omar Tamer, Joseph Ashraf.
