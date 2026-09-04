# Student Management System

A robust Java-based web application for managing student records with secure role-based access control. Built with Spring MVC framework, this system allows administrators to manage student information efficiently while maintaining data integrity through a MySQL database.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Usage Guide](#usage-guide)
- [Database Schema](#database-schema)
- [Key Components](#key-components)
- [Contributing](#contributing)
- [License](#license)

## Features

- ✅ **Secure Login System** - Role-based authentication with email and password
- ✅ **Admin Dashboard** - Complete admin interface for system management
- ✅ **Student Management** - Full CRUD operations for managing 500+ student records
- ✅ **Role-Based Access Control** - Separate admin and user access levels
- ✅ **Search Functionality** - Find students by name, email, phone number, or course
- ✅ **Data Validation** - Input validation on both client and server sides
- ✅ **Responsive UI** - JSP-based user interface with clean design
- ✅ **Database Persistence** - Reliable MySQL database with Hibernate ORM
- ✅ **Course Management** - Assign and manage student courses
- ✅ **Edit/Update Records** - Modify student and admin information easily

## Tech Stack

- **Language**: Java 8
- **Framework**: Spring MVC 5.3.18
- **View Engine**: JSP (Java Server Pages)
- **ORM**: Hibernate 5.6.15.Final
- **Database**: MySQL 8.3.0
- **Build Tool**: Maven
- **Code Generation**: Lombok 1.18.30
- **Testing**: JUnit 4.13.1
- **Servlet API**: 3.1.0

## Project Structure

```
StudentManagementSystem/
├── pom.xml                                          # Maven configuration
├── src/main/
│   ├── java/edu/jspiders/springmvc/
│   │   ├── App.java                                # Application entry point
│   │   ├── controller/                             # Spring MVC Controllers
│   │   │   ├── PageController.java                # Page navigation controller
│   │   │   ├── AdminController.java               # Admin operations
│   │   │   └── StudentController.java             # Student CRUD operations
│   │   ├── service/                               # Business Logic Layer
│   │   │   ├── AdminService.java                  # Admin business logic
│   │   │   └── StudentService.java                # Student business logic
│   │   ├── dao/                                   # Data Access Layer
│   │   │   ├── AdminDAO.java                      # Admin database operations
│   │   │   └── StudentDAO.java                    # Student database operations
│   │   └── dto/                                   # Data Transfer Objects (Models)
│   │       ├── Admin.java                         # Admin entity
│   │       └── Student.java                       # Student entity
│   ├── resources/                                 # Application resources
│   └── webapp/
│       ├── index.jsp                              # Landing page
│       └── WEB-INF/
│           ├── Dispatcher-servlet.xml             # Spring MVC dispatcher config
│           ├── web.xml                            # Web application config
│           └── views/                             # JSP view pages
│               ├── login.jsp                      # Login page
│               ├── sign_up.jsp                    # Admin registration
│               ├── home.jsp                       # Admin dashboard
│               ├── add_student.jsp                # Add student form
│               ├── edit_student.jsp               # Edit student form
│               ├── edit_admin.jsp                 # Edit admin profile
│               ├── students.jsp                   # View all students
│               ├── student_name.jsp               # Search by name
│               ├── student_mobile.jsp             # Search by phone
│               ├── Student_email.jsp              # Search by email
│               ├── student_course.jsp             # Search by course
│               ├── findStudentbyName.jsp          # Search results by name
│               ├── findStudentbyPhoneno.jsp       # Search results by phone
│               ├── findStudentbyEmail.jsp         # Search results by email
│               └── findStudentbyCourse.jsp        # Search results by course
├── .classpath                                     # Eclipse classpath config
├── .project                                       # Eclipse project config
└── .mvn/                                          # Maven wrapper

```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)** - Version 8 or higher
- **Maven** - Version 3.6+ for building the project
- **MySQL Server** - Version 5.7+ or 8.0+
- **Web Server** - Apache Tomcat 8.0+ for deployment
- **Git** - For version control

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/tushar037/StudentManagementSystem.git
cd StudentManagementSystem
```

### 2. Set Up MySQL Database

Create a MySQL database for the application:

```bash
# Connect to MySQL
mysql -u root -p

# Create database
CREATE DATABASE student_management_system;

# Select database
USE student_management_system;
```

Hibernate will automatically create the required tables (students and admins) when the application starts.

### 3. Configure Database Connection

Edit `src/main/resources/hibernate.cfg.xml` (or create if it doesn't exist) with your MySQL credentials:

```xml
<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/student_management_system</property>
<property name="hibernate.connection.username">root</property>
<property name="hibernate.connection.password">your_password</property>
```

### 4. Build the Project

```bash
# Build using Maven
mvn clean install

# Or using Maven wrapper (if available)
./mvnw clean install
```

## Configuration

### Hibernate Configuration

The application uses Hibernate ORM for database operations. Key properties:

```properties
Database URL: jdbc:mysql://localhost:3306/student_management_system
Database Username: root
Database Password: your_password
Dialect: org.hibernate.dialect.MySQL8Dialect
Show SQL: true (for debugging)
```

### Spring Configuration

**Dispatcher-servlet.xml** - Spring MVC configuration:
- Component scanning for package `edu.jspiders.springmvc`
- ViewResolver configured to look for JSP files in `/WEB-INF/views/`
- JSP file extension: `.jsp`

## Running the Application

### Method 1: Using Maven

```bash
# Run with Maven plugin (requires configured Tomcat)
mvn tomcat:run
```

### Method 2: Deploy on Tomcat

```bash
# Build WAR file
mvn clean package

# Copy the WAR file to Tomcat webapps directory
cp target/springmvc.war /path/to/tomcat/webapps/

# Start Tomcat
/path/to/tomcat/bin/startup.sh  # On Linux/Mac
/path/to/tomcat/bin/startup.bat  # On Windows
```

### Method 3: Using IDE (Eclipse/IntelliJ)

1. Import the project as Maven project
2. Configure Tomcat server in IDE
3. Right-click project → Run as → Run on Server

### Access the Application

Once deployed, access the application at:

```
http://localhost:8080/springmvc
```

## Usage Guide

### Initial Setup

1. **Navigate to Home Page**: Visit `http://localhost:8080/springmvc/`
2. **Create Admin Account**: Click "Sign Up" to create an admin account
   - Enter email, password, and mobile number
   - All fields are required

### Admin Dashboard

After successful login:
- View all students
- Add new students
- Edit student records
- Search students by various criteria
- Manage admin profile

### Student Management

#### Adding a Student
1. Click "Add Student" from dashboard
2. Fill in required fields:
   - Student Name
   - Email (unique)
   - Phone Number (unique)
   - Course
3. Click "Submit"

#### Searching Students
Multiple search options available:
- **By Name**: Search students by full or partial name
- **By Email**: Exact email search
- **By Phone Number**: Search using phone number
- **By Course**: Find all students in a specific course

#### Editing Student Records
1. View student from "View All Students"
2. Click "Edit" button
3. Modify required fields
4. Click "Update" to save changes

## Database Schema

### Admin Table

| Column | Type | Constraint | Description |
|--------|------|-----------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique admin identifier |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | Admin email address |
| `password` | VARCHAR(255) | NOT NULL | Admin password (encrypted) |
| `mob` | BIGINT | NOT NULL, UNIQUE | Admin mobile number |

### Student Table

| Column | Type | Constraint | Description |
|--------|------|-----------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique student identifier |
| `name` | VARCHAR(255) | NOT NULL | Student full name |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | Student email address |
| `phoneno` | BIGINT | NOT NULL, UNIQUE | Student phone number |
| `course` | VARCHAR(255) | NOT NULL | Course name/code |

## Key Components

### Controllers

**PageController** - Handles page navigation
- Manages routing to login, sign-up, and home pages
- Handles navigation between different sections

**AdminController** - Admin operations
- Sign-up: Create new admin account
- Login: Authenticate admin credentials
- Update admin profile information

**StudentController** - Student CRUD operations
- Create: Add new student records
- Read: Retrieve and display student data
- Update: Modify existing student records
- Delete: Remove student records
- Search: Find students using various criteria

### Services

**AdminService** - Business logic for admin operations
- User authentication and validation
- Admin profile management
- Password encryption and verification

**StudentService** - Business logic for student operations
- Validate student data before database operations
- Handle business rules for student management
- Manage search and filtering operations

### Data Access Objects (DAO)

**AdminDAO** - Database operations for admin
- Insert new admin records
- Retrieve admin by email for login
- Update admin profile
- Delete admin records (if needed)

**StudentDAO** - Database operations for students
- CRUD operations using Hibernate
- Query students by various criteria:
  - Find by name
  - Find by email
  - Find by phone number
  - Find by course
- Retrieve all students

### Data Models

**Admin Entity**
- Properties: id, email, password, mob (mobile)
- Used for admin authentication and profile management

**Student Entity**
- Properties: id, name, email, phoneno, course
- Mapped to MySQL 'students' table
- Unique constraints on email and phone number

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Troubleshooting

### Database Connection Issues

**Error**: `Communications link failure`

**Solution**: 
- Ensure MySQL server is running
- Verify database URL and credentials in Hibernate configuration
- Check if MySQL port (3306) is accessible

### Page Not Found (404)

**Error**: `The requested resource is not available`

**Solution**:
- Verify Tomcat is running correctly
- Check WAR file is deployed in webapps folder
- Ensure JSP files are present in `/WEB-INF/views/` directory
- Check dispatcher-servlet.xml for correct view resolver configuration

### Authentication Failed

**Error**: `Invalid email or password`

**Solution**:
- Verify admin account exists in database
- Check email and password are correct
- Ensure database connection is established
- Run SQL query to verify admin record exists

### Unique Constraint Violation

**Error**: `Duplicate entry for email or phone number`

**Solution**:
- Email and phone numbers must be unique for each student
- Check if the value already exists in database
- Use different email/phone number for new records

---

**For more information or support, please open an issue on GitHub.**

**Created by**: @tushar037
**Last Updated**: February 2026

