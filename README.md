# Business Management Web Application

A Spring Boot and Thymeleaf application for managing products, users, and orders, with separate user and admin flows.

## Features

- Product catalogue and product management
- User and order management
- User and admin login pages
- Thymeleaf-rendered web pages
- MySQL persistence through Spring Data JPA

## Technology

Java 17, Spring Boot 3.1.3, Spring MVC, Thymeleaf, Spring Data JPA, and MySQL.

## Run locally

Prerequisites: Java 17 and a local MySQL database.

1. Clone this repository and enter its directory:

   ```bash
   git clone https://github.com/priyansh-27/business-management-system.git
   cd business-management-system
   ```

2. Configure the database connection in `src/main/resources/application.properties`. Keep your local credentials out of commits.

3. Start the application with the Maven wrapper:

   macOS/Linux:
   ```bash
   ./mvnw spring-boot:run
   ```

   Windows:
   ```bat
   mvnw.cmd spring-boot:run
   ```

4. Open [http://localhost:2330/home](http://localhost:2330/home).

## Project layout

- `src/main/java/com/business/controllers`: web controllers
- `src/main/java/com/business/entities`: product, user, order, and admin entities
- `src/main/java/com/business/services`: application services
- `src/main/resources/templates`: Thymeleaf pages
- `src/main/resources/static`: CSS, JavaScript, and image assets

## Author

Priyansh Kushwaha · [GitHub](https://github.com/priyansh-27) · [LinkedIn](https://www.linkedin.com/in/priyansh-kushwaha-0985252a4/)
