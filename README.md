# Student Management REST API Using Spring Boot

## Student Information

- **Name:** Sadia Kabir Mou
- **Student ID:** IT24016
- **Project:** Student Management REST API
- **Technology:** Java, Spring Boot, Maven, Spring Web

---

## 1. Project Overview

This project is a simple **RESTful Student Management API** developed using **Java and Spring Boot**.

The application provides REST API endpoints to perform basic **CRUD (Create, Read, Update, Delete)** operations on student information.

Student data is stored using an in-memory `ArrayList`, so no external database is required.

---

## 2. Student Information

Each student contains the following information:

- Student ID
- Student Name
- Email
- Department
- Semester

Example:

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

---

## 3. Technologies Used

- **Java**
- **Spring Boot**
- **Spring Web**
- **Maven**
- **Postman**
- **ArrayList** for temporary data storage

---

## 4. Project Structure

```text
StudentManagementRESTAPI/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com.example.studentmanagement/
│   │           ├── StudentManagementApplication.java
│   │           ├── Student.java
│   │           └── StudentController.java
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

---

## 5. REST API Endpoints

| HTTP Method | Endpoint | Description |
|-------------|----------|-------------|
| POST | `/api/students` | Add a new student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get a student by ID |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

---

## 6. API Operations

### 6.1 Add Student

**Method:** `POST`

**Endpoint:**

```text
/api/students
```

Example Request:

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

This API adds a new student to the student list.

---

### 6.2 Get All Students

**Method:** `GET`

**Endpoint:**

```text
/api/students
```

This API returns the complete list of students.

---

### 6.3 Get Student by ID

**Method:** `GET`

**Endpoint:**

```text
/api/students/101
```

This API searches for a student using the student ID and returns the student's information.

---

### 6.4 Update Student

**Method:** `PUT`

**Endpoint:**

```text
/api/students/101
```

Example Request:

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim123@gmail.com",
  "department": "ICT",
  "semester": "6th"
}
```

This API updates the information of an existing student.

---

### 6.5 Delete Student

**Method:** `DELETE`

**Endpoint:**

```text
/api/students/101
```

This API deletes the student whose ID is `101`.

---

## 7. Testing

All REST API operations were tested using **Postman**.

The following operations were tested:

- Add Student
- Get All Students
- Get Student by ID
- Update Student
- Delete Student

Screenshots of the Postman testing results can be included in the project report.

---

## 8. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/iammoubee/SpringBootRestAPI/tree/main
```

### Step 2: Open the Project

Open the project using **IntelliJ IDEA**, **Eclipse**, or **VS Code**.

### Step 3: Run the Application

Run:

```text
StudentManagementApplication.java
```

The Spring Boot application will start on:

```text
http://localhost:8080
```

### Step 4: Test Using Postman

Use the following base URL:

```text
http://localhost:8080/api/students
```

Then test the POST, GET, PUT, and DELETE requests.

---

## 9. Learning Outcomes

Through this project, I learned:

- How to create a Spring Boot project.
- How to create a REST Controller.
- How to handle HTTP requests.
- How to implement CRUD operations.
- How to use `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, and `@DeleteMapping`.
- How to test REST APIs using Postman.
- How to manage data using an in-memory `ArrayList`.

---

## 10. Conclusion

The Student Management REST API successfully implements the basic CRUD operations required for managing student information. The project demonstrates the fundamental concepts of RESTful web services using Java and Spring Boot and provides practical experience in developing and testing REST APIs.
