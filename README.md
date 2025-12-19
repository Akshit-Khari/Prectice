# My Java Application

A simple Java project built with Maven.

## Project Structure

```
src/
├── main/
│   └── java/
│       └── com/example/
│           └── Main.java
└── test/
    └── java/
        └── com/example/
            └── MainTest.java
```

## Building the Project

### Prerequisites
- Java 11 or higher
- Maven 3.6.0 or higher

### Compile the Project
```bash
mvn clean compile
```

### Run Tests
```bash
mvn test
```

### Package the Application
```bash
mvn clean package
```

### Run the Application
```bash
mvn exec:java -Dexec.mainClass="com.example.Main"
```

Or after building:
```bash
java -jar target/my-java-app-1.0-SNAPSHOT.jar
```

## Configuration

- **Java Version**: 11
- **Build Tool**: Maven
- **Main Class**: `com.example.Main`

## License

This project is open source and available under the MIT License.
