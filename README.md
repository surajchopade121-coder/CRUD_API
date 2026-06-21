# CRUD_API

A Spring Boot REST API for CRUD (Create, Read, Update, Delete) operations on User entities.

## Features

- ✅ Create new users
- ✅ Read/Retrieve users (all or by ID)
- ✅ Update existing users
- ✅ Delete users (single or all)
- ✅ H2 in-memory database
- ✅ RESTful API endpoints
- ✅ CORS enabled

## Technologies Used

- Java 17
- Spring Boot 3.1.5
- Spring Data JPA
- H2 Database
- Maven
- Lombok

## Project Structure

```
CRUD_API/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/crudapi/
│   │   │       ├── CrudApiApplication.java
│   │   │       ├── controller/
│   │   │       │   └── UserController.java
│   │   │       ├── model/
│   │   │       │   └── User.java
│   │   │       └── repository/
│   │   │           └── UserRepository.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
├── .gitignore
└── README.md
```

## API Endpoints

### Create a new user
```
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "address": "123 Main St, City"
}
```

### Get all users
```
GET /api/users
```

### Get user by ID
```
GET /api/users/{id}
```

### Update a user
```
PUT /api/users/{id}
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "9876543210",
  "address": "456 Oak Ave, City"
}
```

### Delete a user
```
DELETE /api/users/{id}
```

### Delete all users
```
DELETE /api/users
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven 3.6+

### Installation

1. Clone the repository:
```bash
git clone https://github.com/surajchopade121-coder/CRUD_API.git
cd CRUD_API
```

2. Build the project:
```bash
mvn clean build
```

3. Run the application:
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### H2 Database Console

Access the H2 console at: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (leave blank)

## Example Usage

### Using cURL

Create a user:
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890",
    "address": "123 Main St"
  }'
```

Get all users:
```bash
curl http://localhost:8080/api/users
```

Get user by ID:
```bash
curl http://localhost:8080/api/users/1
```

Update user:
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phone": "9876543210",
    "address": "456 Oak Ave"
  }'
```

Delete user:
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## Future Enhancements

- Add database validation
- Implement custom exception handling
- Add API documentation (Swagger/OpenAPI)
- Add authentication and authorization
- Add logging
- Add unit and integration tests
- Switch to persistent database (MySQL, PostgreSQL)

## License

This project is open source and available under the MIT License.

## Author

Suraj Chopade