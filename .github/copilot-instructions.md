# Copilot Instructions for My Java Application

This is a Maven-based Java project.

## Project Information
- **Language**: Java 11
- **Build Tool**: Maven
- **Main Class**: com.example.Main

## Common Tasks

### Build the Project
```bash
mvn clean compile
```

### Run Tests
```bash
mvn test
```

### Package and Run
```bash
mvn clean package
java -jar target/my-java-app-1.0-SNAPSHOT.jar
```

## Development Guidelines
- Keep Java source files in `src/main/java/com/example/`
- Add test files in `src/test/java/com/example/`
- Update dependencies in `pom.xml` as needed
- Follow Java naming conventions for packages and classes
