# Hi, I'm Ilgar Oruc 👋

### Backend Developer · Java & Spring Boot · Economics Student

I build backend applications with **Java, Spring Boot and PostgreSQL**: secured REST APIs, server-rendered web apps and database-backed services, each with automated tests and documentation.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

**At a glance:** 5 public projects · 140 automated test cases across 3 of them · REST API, web app, console apps and a Telegram bot

---

## Featured Projects

### Web and API

**[EduRank API](https://github.com/IlgarsCode/EduRank-API)** — Online entrance exam and university admission system
Students register, take a timed exam, rank their preferred majors and receive a placement; administrators manage questions and approve results.
- Stateless JWT authentication, BCrypt, role-based and ownership checks
- Row-level locks prevent double start and double submit; a scheduled job closes expired sessions
- Swagger UI, audit log, 28 unit and integration tests
- *Spring Boot 3.5 · Spring Security · JPA · PostgreSQL · JUnit 5 · Mockito*

**[CarBook](https://github.com/IlgarsCode/Final-Project-Car-Book)** — Car rental web application with admin dashboard
Customers browse cars, book through a cart → checkout → payment flow and receive email notifications. Payments are simulated.
- No double booking: pessimistic row locks and overlap re-checks inside one transaction
- Email OTP registration, login brute-force protection and rate limiting, CSRF protection
- Flyway migrations, asynchronous HTML emails, Docker setup
- *Spring Boot 3.5 · Thymeleaf · Spring Security · JPA · PostgreSQL · Flyway · Docker*

### Core Java

**[Bank App](https://github.com/IlgarsCode/Bank-App-PostgreSQL)** — Console banking application
Savings and checking accounts with deposit, withdrawal and monthly interest, stored in PostgreSQL.
- Layered design (UI → service → repository → database) with plain JDBC
- Money handled with `BigDecimal`; injected `Clock` makes interest rules testable
- 54 test cases (5 PostgreSQL integration tests run when a test database is configured)
- *Java 17 · JDBC · PostgreSQL · JUnit 5*

**[OOP Car Simulator](https://github.com/IlgarsCode/OOP-Car-APP)** — Object-oriented model of gasoline and electric cars
Drive, refuel, recharge and use autopilot, with domain rules that decide what is allowed.
- Template Method, capability interfaces (`Refuelable`, `Rechargeable`), immutable `record`, custom exceptions
- No I/O in the domain layer; the menu receives its input and output through the constructor, so it is testable
- 58 test cases
- *Java 17 · Maven · JUnit 5*

**[Web Scraper Telegram Bot](https://github.com/IlgarsCode/Web-Scraper-Telegram-Bot)** — Product search bot for a demo store
Send a product name and the bot replies with the photo, price, description, sizes and colors.
- Scrapes 12 catalog pages in parallel with a fixed thread pool
- Each request runs on its own background thread, so the bot stays responsive
- *Java 17 · Jsoup · TelegramBots · `ExecutorService`*

---

## Tech Stack

| Area | Tools |
|---|---|
| **Language** | Java 17 |
| **Backend** | Spring Boot, Spring MVC, Spring Security, Spring Data JPA / Hibernate, Bean Validation |
| **Data** | PostgreSQL, JDBC, Flyway |
| **Security** | JWT, BCrypt, role-based access, email OTP, rate limiting |
| **Testing** | JUnit 5, Mockito, MockMvc |
| **Tools** | Maven, Docker, Git, GitHub, Postman, Swagger / OpenAPI, IntelliJ IDEA |
| **Also used** | Thymeleaf, Jsoup, Telegram Bot API |

---

## How I Work

- Clear layers: controller → service → repository
- Input validation and consistent error responses
- Safe handling of money and concurrent requests
- Secrets come from environment variables, never from the code
- Every project has a README with its scope and known limitations

---

## Currently

- **Backend development:** designing, building and improving backend services with Spring Boot
- **Quality assurance:** running QA tests on my projects: unit and integration tests, plus API testing with Postman
- **Content creation:** sharing backend development content on [TikTok](https://www.tiktok.com/@ilgarscode) and [Instagram](https://www.instagram.com/ilgars_code)
- **Education:** studying Economics alongside software development

---

## Open To

Internships, junior backend roles, freelance projects and collaboration.

## Contact

Follow my backend content or reach out directly:

[![Email](https://img.shields.io/badge/Email-ilgarscode%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ilgarscode@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-ilgars__code-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/ilgars_code)
[![TikTok](https://img.shields.io/badge/TikTok-ilgarscode-000000?style=flat&logo=tiktok&logoColor=white)](https://www.tiktok.com/@ilgarscode)
