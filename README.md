# JavaSpringBoot

A Spring Boot MVC application that returns a plain-text greeting and renders a Thymeleaf page with the Vistula University logo.

## Technologies

- Java 21
- Spring Boot 4.2.1
- Spring Web MVC and Thymeleaf
- Maven and Maven Wrapper

## Routes

| Method | Path | Result |
| --- | --- | --- |
| GET | `/` | Plain-text welcome message |
| GET | `/greeting` | Greeting with the default name `World` |
| GET | `/greeting?name=Adilet` | Personalized greeting |

## Run locally

Install JDK 21. From the repository root, run

```bash
./mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd spring-boot:run`. Open [http://localhost:8080/](http://localhost:8080/) or [the greeting page](http://localhost:8080/greeting). Stop the application with Ctrl+C.

Run tests with `./mvnw test` or `.\mvnw.cmd test` on Windows.

## Project structure

- `src/main/java` contains the application and `HelloController`.
- `src/main/resources/templates/greeting.html` renders the greeting.
- `src/main/resources/static/images` contains the logo.
- `src/test/java` contains the application test.

## Screenshots

### Home page

![Plain-text home response](src/main/resources/screenshots/hello-vistula.png)

### Default greeting

![Default greeting with Vistula logo](src/main/resources/screenshots/greeting.png)

### Greeting page in the browser

![Greeting page and browser address](src/main/resources/screenshots/greeting-browser.png)

The browser screenshot shows the default greeting. To personalize it, use `/greeting?name=Adilet`.

