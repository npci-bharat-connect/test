# Minimal Spring Boot Web Service

This project is a minimal Spring Boot web service with a single endpoint:

- GET /api/hello?name=YourName

Build and run with Maven:

```bash
mvn -U -DskipTests package
mvn spring-boot:run
```

Or run the jar:

```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

The service listens on port 8080 by default.
