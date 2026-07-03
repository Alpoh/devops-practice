# devops-practice

Hands-on companion project for an AWS DevOps crash course, built as a Spring Boot app used to practice DevOps concepts and tooling.

## Chapter 1 — Fundamentals

Topics covered in this chapter:

- **DevOps fundamentals** — culture, CI/CD, infrastructure as code, and the feedback loop between dev and ops
- **AWS fundamentals** — core services overview (compute, storage, networking, IAM) and how they support a DevOps workflow
- **Project setup** — a minimal Spring Boot service used as the base for later chapters

### Project stack

- Java 26 (toolchain), Spring Boot 4.1.0, Spring Cloud
- Gradle (Kotlin DSL) build
- Docker Compose for local dependencies

### Getting started

```bash
./gradlew build
./gradlew bootRun
```

### Running with Docker Compose

```bash
docker compose up
```
