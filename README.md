# Lunch Home (`lunch-hotel`)

A Spring Boot web application for managing hotel lunch menus, orders, and restaurant operations.

## Tech Stack
* **Backend:** Java, Spring Boot
* **Build Tool:** Maven (`mvnw`)
* **Frontend:** HTML / CSS / Templates *(update as applicable)*
* **Database:** MySQL / H2 *(update with your database)*

## Prerequisites
* **Java Development Kit (JDK):** Version 17 or higher
* **Maven:** Included via Maven Wrapper (`./mvnw` or `mvnw.cmd`)
* **Git**

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com
cd lunch-hotel
```

### 2. Configure Database (Optional)
Open `src/main/resources/application.properties` and update your database connection settings if required:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/lunch_home
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 3. Run the Application
On Windows:
```bash
mvnw.cmd spring-boot:run
```

On macOS/Linux:
```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`.

## Project Structure
```text
├── .mvn/                  # Maven Wrapper configuration
├── src/
│   ├── main/
│   │   ├── java/com/hotel/_lunchHome/
│   │   │   └── Application.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/              # Unit and integration tests
├── pom.xml                # Maven dependencies and build settings
└── README.md
```

## How to Add This to GitHub
1. Click the green **Add a README** button on your GitHub repository page (or create a `README.md` file in your project root in VS Code).
2. Paste the Markdown content above.
3. Click **Commit changes** (or commit & sync from VS Code).
4.
