# CARE-LINK-AI: Intelligent Health Monitoring and Alert Optimization using AI

CARE LINK AI is an intelligent healthcare system for elderly care, offering real-time monitoring, medication reminders, emergency alerts, and health tracking. It improves communication between patients, caregivers, and doctors while ensuring secure, reliable, and efficient digital healthcare management.

---

## Features

- **Health monitoring:** record and track patient health information.
- **Medication reminders:** keep patients on schedule with their medicines.
- **Emergency alerts:** notify caregivers quickly when something needs attention.
- **Patient, caregiver and doctor data management:** create, view, update and delete records (CRUD operations).
- **REST APIs:** backend services that connect the frontend and the database.
- **Responsive interface:** built with Bootstrap for desktop and mobile screens.

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Java, Spring Boot, REST APIs |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Tools | Git, GitHub, Postman |

## Project Structure

```
CARE-LINK-AI/
├── src/main/java/        # Controllers, services, repositories, models
├── src/main/resources/   # Application properties, static files, templates
├── pom.xml               # Project dependencies (if using Maven)
└── README.md
```

> Update this section to match your actual folder structure.

## Getting Started

### Prerequisites

- Java JDK 17 or later (use the version your project is built with)
- MySQL Server
- Maven (or your IDE's built-in build tool)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/PratikshaPatil18/CARE-LINK-AI-Intelligent-Health-Monitoring-and-AlertOptimization-using-AI.git
   cd CARE-LINK-AI-Intelligent-Health-Monitoring-and-AlertOptimization-using-AI
   ```

2. **Create the database**
   ```sql
   CREATE DATABASE carelink;
   ```

3. **Configure the database connection** in `src/main/resources/application.properties`
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/carelink
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

4. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

5. **Open the app** at `http://localhost:8080`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/...` | Fetch records |
| POST | `/api/...` | Create a record |
| PUT | `/api/...` | Update a record |
| DELETE | `/api/...` | Delete a record |

> Replace these with your real endpoints. You can test them with Postman.


## Future Improvements

- Add user login and role-based access for patients, caregivers and doctors.
- Send SMS or email notifications for reminders and emergency alerts.
- Add charts for health trends over time.
- Add automated tests and deploy the app to a cloud platform.

## Author

**Pratiksha Patil**
B.E. in Information Technology, SKNCOE, Pune (2026)

- GitHub: [PratikshaPatil18](https://github.com/PratikshaPatil18)
- LinkedIn: [Pratiksha Patil](https://www.linkedin.com/in/pratiksha-patil-193b48257)
- Email: pratikshapatil7060@gmail.com
