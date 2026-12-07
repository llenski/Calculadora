# Calculadora — Java

![Java](https://img.shields.io/badge/Java-17-ED8B00)
![Maven](https://img.shields.io/badge/Maven-C71A36)
![JUnit](https://img.shields.io/badge/JUnit-5-25A162)

Calculator in Java with an API, built with TDD (test-driven development).

> Study project (2025). For my current Spring Boot work, see [order-api](https://github.com/llenski/order-api) and [task-api](https://github.com/llenski/task-api).

## What it shows

- Java + Maven (Maven wrapper included — no local Maven install needed)
- TDD: tests written first, in `src/test/java/com/dojo/tdd/Taskmanager`
- GitHub Actions workflow (`.github/workflows`)
- Extra documentation in `docs/`

## How to run the tests

```bash
./mvnw test
```

## Project structure

```
├── .github/workflows/   # CI
├── docs/                # Documentation
├── src/                 # Source and tests (TDD dojo)
├── pom.xml
├── mvnw / mvnw.cmd     # Maven wrapper
```

## Author

Leandro Lopes da Silva — Solutions Consultant III in Java
- LinkedIn: https://www.linkedin.com/in/leandro-lenski
- GitHub: https://github.com/llenski
