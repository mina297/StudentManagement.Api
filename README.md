<div align="center">

<p><img src="docs/banner.svg" alt="Student Management API: a request for student 1 passes through the controller, service and EF Core to SQL Server, then returns to fill in a student card." width="100%"></p>

![.NET 10](https://img.shields.io/badge/.NET-10-12382b?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core 10](https://img.shields.io/badge/EF_Core-10-2b6a53?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-Express-b5432e?style=for-the-badge)
![Swagger UI](https://img.shields.io/badge/Swagger-UI-f4b740?style=for-the-badge&logo=swagger&logoColor=white)

**[Try it](#try-it)** &nbsp;·&nbsp; **[Run it](#run-it-locally)** &nbsp;·&nbsp; **[Endpoints](#endpoints)** &nbsp;·&nbsp; **[Rules](#the-rules-it-enforces)** &nbsp;·&nbsp; **[Architecture](#how-it-is-built)** &nbsp;·&nbsp; **[Day by day](#built-day-by-day)**

</div>

A REST API for managing students and the departments they belong to, with search, validation and per-department statistics. I built it during my Software Developer internship at **MCV** (IT Department, Obour branch), starting from basic controllers and growing it into a layered application backed by SQL Server.

## Try it

Add a student with only a department **id**:

```http
POST /api/students
Content-Type: application/json

{ "name": "Sara Ahmed", "age": 21, "departmentId": 1 }
```

The response has the department **name** already filled in:

```json
{ "id": 1, "name": "Sara Ahmed", "age": 21, "departmentName": "Computer Science" }
```

Send something that breaks a rule, and the API answers `400` with the reason:

| You send | You get back |
|:--|:--|
| `"age": 17` | `Age must be between 18 and 60.` |
| `"departmentId": 99` | `Department does not exist.` |
| a second department called `"computer science"` | `Department name already exists.` |

<details>
<summary><b>See the department statistics response</b></summary>

<br>

`GET /api/departments/statistics`

```json
[
  {
    "departmentName": "Computer Science",
    "studentsCount": 2,
    "averageAge": 20,
    "oldestAge": 21,
    "youngestAge": 19
  },
  {
    "departmentName": "Engineering",
    "studentsCount": 1,
    "averageAge": 24,
    "oldestAge": 24,
    "youngestAge": 24
  },
  {
    "departmentName": "Business",
    "studentsCount": 0,
    "averageAge": 0,
    "oldestAge": 0,
    "youngestAge": 0
  }
]
```

</details>

## Run it locally

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and [SQL Server Express](https://www.microsoft.com/sql-server/sql-server-downloads).

```bash
# 1. Get the code
git clone https://github.com/mina297/StudentManagement.Api.git
cd StudentManagement.Api

# 2. Create the database from the migrations
dotnet tool install --global dotnet-ef
dotnet ef database update --project StudentManagement.Api

# 3. Start the API
dotnet run --project StudentManagement.Api
```

Open **http://localhost:5215/swagger** and try every endpoint from the browser. The database starts empty, so create a department before your first student.

> [!TIP]
> The app connects to `localhost\SQLEXPRESS` with Windows authentication. If your SQL Server is somewhere else, change `DefaultConnection` in [`appsettings.json`](StudentManagement.Api/appsettings.json) before step 2.

## Endpoints

### Students

| Method | Route | What it does |
|:--|:--|:--|
| `GET` | `/api/students` | List every student |
| `GET` | `/api/students/{id}` | Get one student |
| `GET` | `/api/students/search?text=` | Search by student name or department name |
| `GET` | `/api/students/filter-by-age` | List students aged 18 to 22, youngest first |
| `POST` | `/api/students` | Add a student |
| `PUT` | `/api/students/{id}` | Update a student |
| `DELETE` | `/api/students/{id}` | Remove a student |
| `GET` | `/api/students/welcome` | Return a welcome message |

### Departments

| Method | Route | What it does |
|:--|:--|:--|
| `GET` | `/api/departments` | List every department |
| `GET` | `/api/departments/{id}` | Get one department |
| `GET` | `/api/departments/statistics` | Student count and average, oldest and youngest age for each department |
| `GET` | `/api/departments/highest-lowest` | The departments with the most and the fewest students, ties included |
| `POST` | `/api/departments` | Add a department |
| `PUT` | `/api/departments/{id}` | Rename a department |
| `DELETE` | `/api/departments/{id}` | Remove a department **and its students** |

> [!WARNING]
> Deleting a department also deletes every student in it, because the foreign key uses cascade delete.

## The rules it enforces

| | On create and update |
|:--|:--|
| **Student name** | Required, and cannot be blank |
| **Student age** | Between 18 and 60 |
| **Student department** | Must already exist |
| **Department name** | Required, and unique regardless of upper or lower case |

A broken rule returns `400 Bad Request`. Reading or deleting an id that does not exist returns `404 Not Found`, while updating one returns `400` with a message such as `Student not found.`

## How it is built

Each layer has one job. Controllers handle HTTP, services hold the rules, and EF Core talks to the database. Controllers depend on interfaces (`IStudentService`, `IDepartmentService`), and ASP.NET Core injects the implementations.

Here is what happens when a student is added:

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant C as StudentsController
    participant S as StudentService
    participant DB as EF Core + SQL Server

    Client->>C: POST /api/students
    C->>S: Add(CreateStudentDto)
    S->>S: Check name and age
    S->>DB: Does the department exist?
    DB-->>S: Yes or no

    alt A rule is broken
        S-->>C: error message
        C-->>Client: 400 Bad Request
    else Everything is valid
        S->>DB: Save the student
        DB-->>S: Student with new id
        S-->>C: StudentDetailsDto
        C-->>Client: 200 OK
    end
```

The database has two tables. Each student belongs to one department:

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : "has"
    DEPARTMENTS {
        int Id PK
        nvarchar Name
    }
    STUDENTS {
        int Id PK
        nvarchar Name
        int Age
        int DepartmentId FK
    }
```

<details>
<summary><b>Browse the project structure</b></summary>

<br>

```text
StudentManagement.Api/
├── Controllers/     HTTP routes and status codes
├── Services/        Business rules, behind interfaces
├── Dtos/            The shapes the API accepts and returns
├── Models/          Student and Department entities
├── Data/            ApplicationDbContext
├── Migrations/      Database schema history
├── Program.cs       Dependency injection and app setup
└── appsettings.json Connection string and logging
```

</details>

## Built day by day

| Day | Focus | What changed |
|:-:|:--|:--|
| **1** | Web API basics | Controllers, CRUD endpoints, route parameters, query strings, request bodies and HTTP responses |
| **2** | Clean structure | Models, DTOs and services split into layers and connected with dependency injection |
| **3** | A real database | EF Core and SQL Server, migrations, a student-to-department relationship, full CRUD and validation |

## About me

I'm **Mina Elkomos**, a Computer Science student at Misr International University (MIU) and an aspiring software engineer.

[![GitHub](https://img.shields.io/badge/GitHub-mina297-12382b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mina297)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mina_Samaan_Zakaria-2b6a53?style=for-the-badge)](https://linkedin.com/in/mina-samaan-zakaria-75a3a6321)
