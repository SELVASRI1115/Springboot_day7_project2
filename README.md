# Day7 Project 2 - Spring Boot Greeting Application

## Project Title

day7proj2phase1

---

## Project Description

This project is a basic REST API application developed using Spring Boot.

The application demonstrates:

* Spring Boot project setup
* Embedded Apache Tomcat server
* REST API development
* Path Variable usage
* Custom server port configuration
* Multiple REST Controllers

---

## Technologies Used

* Java 17
* Spring Boot 3.2.3
* Maven
* Embedded Apache Tomcat

---

## Project Structure

```text
day7proj2phase1/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── day7/
        │           └── helloproject/
        │               ├── SpringbootGreetingApplication.java
        │               └── controller/
        │                   ├── HelloController.java
        │                   └── GreetController.java
        └── resources/
            └── application.properties
```

---

## Features

* REST API using Spring Boot
* Embedded Tomcat server
* Custom server port configuration
* Dynamic greeting using Path Variable
* Multiple controller implementation

---

## API Endpoints

| Method | Endpoint        | Description                   |
| ------ | --------------- | ----------------------------- |
| GET    | `/hello`        | Returns a greeting message    |
| GET    | `/greet/{name}` | Returns personalized greeting |

---

## Example Outputs

### Hello Endpoint

```text
http://localhost:9090/hello
```

Output:

```text
Hello from Spring Boot!
```

---

### Greet Endpoint

```text
http://localhost:9090/greet/Pravin
```

Output:

```text
Hello, Pravin! Welcome to Spring Boot.
```

---

## Server Port Configuration

The application port is configured in:

```text
src/main/resources/application.properties
```

Configuration:

```properties
server.port=9090
```

---

## How to Run the Project

### Clone Repository

```bash
git clone <repository-url>
```

### Navigate to Project Folder

```bash
cd day7proj2phase1
```

### Run the Application

```bash
mvn spring-boot:run
```

---

## Build JAR File

```bash
mvn clean package
```

Generated JAR:

```text
target/day7proj2phase1-1.0-SNAPSHOT.jar
```

Run JAR:

```bash
java -jar target/day7proj2phase1-1.0-SNAPSHOT.jar
```

---

## Concepts Covered

* Spring Boot Basics
* REST API Development
* Embedded Tomcat
* Maven Dependency Management
* Path Variables
* Configuration using application.properties

---

## Author

Selvasri
