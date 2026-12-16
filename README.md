# Student Management System

A REST API for managing students and departments, built with Spring Boot.

## Tech Stack
- Java 21
- Spring Boot, Spring Data JPA (Hibernate)
- MySQL
- Maven
- Lombok

## Features
- CRUD operations for students and departments
- Request validation using `@Valid`
- Pagination and sorting for students
- Custom exception handling with a consistent error response

## Getting Started

### Prerequisites
- JDK 21
- MySQL running on `localhost:3306`

### Setup
1. Create the database:
   ```sql
   CREATE DATABASE studentmanagementdb;
   ```
2. Set these environment variables (never commit credentials):
   - `DB_USERNAME`
   - `DB_PASSWORD`
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```
   Tables are created automatically on startup (`ddl-auto=update`).
4. The API is available at `http://localhost:8080/api`.

## Project Structure
```
controller/   REST endpoints
service/      business logic
repository/   Spring Data JPA interfaces
entity/       Student, Department (JPA entities)
dto/          request/response objects, ErrorResponse
exception/    custom exceptions + GlobalExceptionHandler
```

## Error Response Format
Every error returns the same shape:
```json
{
  "timestamp": "2026-12-16T10:30:00",
  "status": 404,
  "error": "Not Found",
  "message": "Department not found with id: 999"
}
```
Validation errors (400) also include a `fieldErrors` map.

## API Endpoints

### Departments
| Method | URL | Description | Success | Errors |
|---|---|---|---|---|
| POST | `/api/departments` | Create department | 201 | 400, 409 |
| GET | `/api/departments` | List all departments | 200 | |
| GET | `/api/departments/{id}` | Get one department | 200 | 404 |
| PUT | `/api/departments/{id}` | Update department | 200 | 400, 404, 409 |
| DELETE | `/api/departments/{id}` | Delete department | 204 | 404, 409 |

### Students
| Method | URL | Description | Success | Errors |
|---|---|---|---|---|
| POST | `/api/students` | Create student | 201 | 400, 404, 409 |
| GET | `/api/students` | List students (paged, sorted) | 200 | 400 |
| GET | `/api/students/{id}` | Get one student | 200 | 404 |
| PUT | `/api/students/{id}` | Update student | 200 | 400, 404, 409 |
| DELETE | `/api/students/{id}` | Delete student | 204 | 404 |

## API Testing (Postman)
Tested in this order, since students need an existing department.

### 1. Departments

#### Create department (201 Created)
`POST /api/departments`

Request:
```json
{ "deptName": "Computer Science" }
```
Response:
```json
{ "deptId": 1, "deptName": "Computer Science" }
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b552e91-f33a-46b9-b402-c91fa5aee205" />

#### Duplicate department (409 Conflict)
Sending the same name again is rejected.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/928a60c4-2f21-461c-a082-f4e6795c54db" />

#### Validation error (400 Bad Request)
`POST /api/departments`

Request:
```json
{ "deptName": "" }
```
Response:
```json
{
    "timestamp": "2026-12-16T11:48:36.469878",
    "status": 400,
    "error": "Bad Request",
    "message": "Validation failed",
    "fieldErrors": {
        "deptName": "Department name is required"
    }
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/30abc7fa-ed09-4294-9e4a-098d50c6c7ce" />


#### Create second department (201 Created)
`POST /api/departments`

Request:
```json
{ "deptName": "Mechanical" }
```
Response:
```json
{ "deptId": 2, "deptName": "Mechanical" }
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26401c98-2719-41a5-905e-a90fc4c7b090" />

#### Get department by id (200 OK)
`GET /api/departments/1`

Request: none

Response:
```json
{ "deptId": 1, "deptName": "Computer Science" }
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/eaab1a34-028a-4929-816d-3c7003e0df0a" />


#### Department not found (404 Not Found)
`GET /api/departments/999`

Request: none

Response:
```json
{
    "timestamp": "2026-12-16T12:08:07.9996302",
    "status": 404,
    "error": "Not Found",
    "message": "Department not found with id: 999"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/689e5dfc-164a-435c-8a13-6b2bc68821d5" />

#### Update department (200 OK)
`PUT /api/departments/1`

Request:
```json
{ "deptName": "CSE" }
```
Response:
```json
{ "deptId": 1, "deptName": "CSE" }
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/69cd3425-2d66-4a53-bab4-3aca7d350a96" />

#### Update to an existing name (409 Conflict)
`PUT /api/departments/2`

Request:
```json
{ "deptName": "CSE" }
```
Response:
```json
{
    "timestamp": "2026-12-16T12:11:16.2570984",
    "status": 409,
    "error": "Conflict",
    "message": "Department already exists with name: CSE"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7e103f5f-69a9-401d-97ae-7ffaf7a458c5" />

### 2. Students

#### Create student (201 Created)
`POST /api/students`

Request:
```json
{
  "studentName": "test",
  "dob": "2003-05-14",
  "email": "test@test.com",
  "departmentId": 1
}
```
Response:
```json
{
    "departmentId": 1,
    "departmentName": "CSE",
    "dob": "2003-05-14",
    "email": "test@test.com",
    "studentId": 1,
    "studentName": "test"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ac7f9a8d-f920-4656-9a3e-c4ef95e82288" />


#### Duplicate email (409 Conflict)
`POST /api/students` with the same body as above.

Response:
```json
{
    "timestamp": "2026-12-16T12:15:41.8226615",
    "status": 409,
    "error": "Conflict",
    "message": "Student with this email already exists"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/287d817d-5f69-4f5a-b4fd-47baa669ecb2" />

#### Validation error (400 Bad Request)
`POST /api/students`

Request:
```json
{
  "studentName": "A",
  "dob": "2030-01-01",
  "email": "bad",
  "departmentId": null
}
```
Response:
```json
{
    "timestamp": "2026-12-16T12:17:34.3115582",
    "status": 400,
    "error": "Bad Request",
    "message": "Validation failed",
    "fieldErrors": {
        "dob": "Date of birth must be in the past",
        "studentName": "Name must be 2 to 100 characters",
        "departmentId": "Department ID is required",
        "email": "Invalid email format"
    }
}
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/45d80c4e-042e-4eb7-8be7-6dd97a0fa823" />



#### Department does not exist (404 Not Found)
`POST /api/students`

Request:
```json
{
  "studentName": "Test User",
  "dob": "2003-05-14",
  "email": "test@test.com",
  "departmentId": 999
}
```
Response:
```json
{
    "timestamp": "2026-12-16T12:20:36.9193195",
    "status": 404,
    "error": "Not Found",
    "message": "Department not found with id:999"
}
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2dca8eb7-e6e1-4050-974e-22ae996ed845" />


#### Invalid date format (400 Bad Request)
`POST /api/students`

Request:
```json
{
  "studentName": "Test User",
  "dob": "14-05-2003",
  "email": "test@test.com",
  "departmentId": 1
}
```
Response:
```json
{
    "timestamp": "2026-12-16T12:23:10.5582223",
    "status": 400,
    "error": "Bad Request",
    "message": "Malformed JSON or invalid field format"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e9c7e3a6-1cd2-4673-b173-33bb441701a0" />


#### Get student by id (200 OK)
`GET /api/students/1`

Request: none

Response:
```json
{
    "departmentId": 1,
    "departmentName": "CSE",
    "dob": "2003-05-14",
    "email": "test@test.com",
    "studentId": 1,
    "studentName": "test"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/afca63a6-4b98-4883-8e02-2838573d9522" />



#### Student not found (404 Not Found)
`GET /api/students/999`

Request: none

Response:
```json
{
    "timestamp": "2026-12-16T12:26:22.7880999",
    "status": 404,
    "error": "Not Found",
    "message": "Student not found with id: 999"
}
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d1f25f8a-bd35-47d9-9edb-a9f967b41ffc" />


#### Update student (200 OK)
`PUT /api/students/1`

Request:
```json
{
  "studentName": "Test User updated",
  "dob": "2003-05-14",
  "email": "test@test.com",
  "departmentId": 1
}
```
Response:
```json
{
    "departmentId": 1,
    "departmentName": "CSE",
    "dob": "2003-05-14",
    "email": "test@test.com",
    "studentId": 1,
    "studentName": "Test User updated"
}
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5ed31f1a-2d96-4f22-a9f2-9969e88109e5" />

Seed data: create five more students using POST /api/students

```json
{ "studentName": "Neha Joshi",      "dob": "2002-11-02", "email": "neha@test.com",  "departmentId": 1 }
{ "studentName": "Rahul Deshmukh",  "dob": "2004-01-20", "email": "rahul@test.com", "departmentId": 1 }
{ "studentName": "Priya Kulkarni",  "dob": "2001-08-09", "email": "priya@test.com", "departmentId": 1 }
{ "studentName": "Sagar More",      "dob": "2003-12-30", "email": "sagar@test.com", "departmentId": 1 }
{ "studentName": "Kavya Shinde",    "dob": "2002-03-17", "email": "kavya@test.com", "departmentId": 1 }
```

#### Get all students, default paging (200 OK)
`GET /api/students`

Request: none (no parameters, so the defaults apply: `page=0`, `size=10`, `sortBy=studentId`, `direction=asc`)

Response (shortened):
```json
{
    "content": [
        { "studentId": 1, "studentName": "Test User updated", "dob": "2003-05-14", "email": "test@test.com", "departmentId": 1, "departmentName": "CSE" },
        { "studentId": 2, "studentName": "Neha Joshi", "...": "..." },
        { "studentId": 3, "studentName": "Rahul Deshmukh", "...": "..." },
        { "studentId": 4, "studentName": "Priya Kulkarni", "...": "..." },
        { "studentId": 5, "studentName": "Sagar More", "...": "..." }
    ],
    "first": true,
    "last": true,
    "number": 0,
    "size": 10,
    "totalElements": 5,
    "totalPages": 1
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/689619b1-db70-453a-bd26-a927ba88547b" />

#### Second page (200 OK)
`GET /api/students?page=1&size=3`
Response:
```json
{
    "content": [
        {
            "departmentId": 1,
            "departmentName": "CSE",
            "dob": "2001-08-09",
            "email": "priya@test.com",
            "studentId": 4,
            "studentName": "Priya Kulkarni"
        },
        {
            "departmentId": 1,
            "departmentName": "CSE",
            "dob": "2003-12-30",
            "email": "sagar@test.com",
            "studentId": 5,
            "studentName": "Sagar More"
        },
        {
            "departmentId": 1,
            "departmentName": "CSE",
            "dob": "2002-03-17",
            "email": "kavya@test.com",
            "studentId": 6,
            "studentName": "Kavya Shinde"
        }
    ],
    "empty": false,
    "first": false,
    "last": true,
    "number": 1,
    "numberOfElements": 3,
    "pageable": {
        "offset": 3,
        "pageNumber": 1,
        "pageSize": 3,
        "paged": true,
        "sort": {
            "empty": false,
            "sorted": true,
            "unsorted": false
        },
        "unpaged": false
    },
    "size": 3,
    "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
    },
    "totalElements": 6,
    "totalPages": 2
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3aae0272-b87b-4ca5-9a15-0219e1bb31d1" />


#### Sort by date of birth, descending (200 OK)
`GET /api/students?sortBy=dob&direction=desc`
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/65590c8b-2a4a-4e77-9ebd-fe031a0ea6a8" />


#### Sort by name, ascending (200 OK)
`GET /api/students?sortBy=studentName&direction=asc`
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1de4f208-2887-4742-ae45-c07c31dbf4bb" />



### 3. Delete rules

#### Delete department that has students (409 Conflict)
`DELETE /api/departments/1`

Request: none

Response:
```json
{
    "timestamp": "2026-12-16T14:04:07.7691793",
    "status": 409,
    "error": "Conflict",
    "message": "Cannot delete department: students are assigned to it"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/27b02f26-f30c-4f98-9182-d143b81c4985" />


#### Delete student (204 No Content)
`DELETE /api/students/6`

Request: none

Response: empty body
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/839a3165-58fb-4e05-9535-64e24f41c47d" />

#### Delete department with no students (204 No Content)
`DELETE /api/departments/2`

Response: empty body


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dadc0a6d-b17b-4658-8ac4-081f9983dae4" />

## Notes
- Pagination is 0-based. `size` is capped at 100, and an invalid `sortBy` falls back to `studentId`.
- The paged response is Spring Data's `Page`. A frontend uses `content` for rows, `totalPages` for page buttons, and `first` / `last` to enable or disable Previous and Next.
- A department that still has students cannot be deleted (409).














