# CampusBoot — Java Reflection & Custom Annotations

## 1. Project Overview

**CampusBoot** is a small Java-based framework developed to demonstrate the fundamental concepts of Java Reflection, Custom Annotations, Inversion of Control (IoC), Dependency Injection, Field Validation, and Method Routing.

The project demonstrates how a simple framework can dynamically inspect Java classes, identify annotated components, register objects, inject configuration values into fields, validate data using custom annotations, and execute methods based on predefined routes — without relying on external libraries.

This project is designed for educational purposes to help understand the internal working principles behind annotation-driven frameworks such as Spring Boot.

---

## 2. Project Objectives

The primary objectives of this project are:

- To understand the concept and practical application of Java Reflection.
- To create and use custom annotations with runtime retention.
- To implement a basic Inversion of Control (IoC) container.
- To perform configuration-based field injection.
- To validate object fields using custom validation annotations.
- To implement a simple annotation-based routing mechanism.
- To dynamically invoke methods using reflection.
- To understand how annotation-driven frameworks manage application components.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Reflection API | Inspect classes, fields and methods at runtime |
| Custom Annotations | Define framework-specific behaviors |
| Java Runtime | Execute the application |
| Command Line / Terminal | Compile and run the project |
| Visual Studio Code | Development environment |

**Java Version:** Java 11 or later

**External Dependencies:** None

---

## 4. Project Features

### 4.1 Custom Component Registration

The `@Component` annotation is used to mark classes that should be managed by the framework's container.

The container inspects classes at runtime and registers those annotated with `@Component`. Classes without the annotation are skipped.

### 4.2 Configuration-Based Field Injection

The `@Value` annotation allows configuration values to be injected into fields of a component.

The framework supports configuration injection into:

- `String` fields
- `int` fields

This feature demonstrates how reflection can be used to access and modify fields dynamically, including fields that are not publicly accessible.

### 4.3 Field Validation

The custom `@Range` annotation is used to define minimum and maximum allowed values for integer fields.

The `Validator` class uses reflection to inspect annotated fields and validate whether their values fall within the specified range.

When a value violates the defined constraint, the validator reports an appropriate validation message.

### 4.4 Annotation-Based Routing

The custom `@Route` annotation is used to associate a URL-like path with a method.

The `Router` class identifies methods annotated with `@Route`, registers their paths, and invokes the corresponding methods dynamically when a matching route is requested.

If a route does not exist, the router returns a `404 Not Found` message.

---

## 5. Project Structure

```text
CampusBoot/
│
├── src/
│   ├── Component.java
│   ├── Value.java
│   ├── Range.java
│   ├── Route.java
│   ├── Container.java
│   ├── Validator.java
│   ├── Router.java
│   ├── GradeController.java
│   ├── ReportPrinter.java
│   ├── Student.java
│   └── Main.java
│
├── answers.txt
├── README.md
└── out/ (generated after compilation)
```

---

## 6. Core Components

### `Component.java`

Defines the custom `@Component` annotation. It identifies classes that should be registered and managed by the framework's container.

### `Value.java`

Defines the custom `@Value` annotation. It specifies configuration values that should be injected into the annotated fields.

### `Range.java`

Defines the custom `@Range` annotation. It specifies the minimum and maximum values permitted for a field.

### `Route.java`

Defines the custom `@Route` annotation. It associates a method with a specific route path.

### `Container.java`

Responsible for component registration and configuration injection. It uses Java Reflection to inspect classes and inject configuration values into annotated fields.

### `Validator.java`

Responsible for validating object fields using the `@Range` annotation. It examines field values at runtime and reports validation violations.

### `Router.java`

Responsible for route registration and method invocation. It uses reflection to identify annotated methods and execute the appropriate method for a requested path.

### `GradeController.java`

Demonstrates a framework-managed controller containing injected configuration values and route-handling methods.

### `ReportPrinter.java`

Demonstrates a class that is not registered as a component because it does not contain the required `@Component` annotation.

### `Student.java`

Demonstrates field validation using custom annotations and reflection-based validation.

### `Main.java`

The entry point of the application. It demonstrates component registration, configuration injection, validation, routing, and the overall execution of the framework.

---

## 7. How the Framework Works

The framework follows a simple annotation-driven execution process:

1. **Component Scanning and Registration:** The container inspects the provided classes and registers classes marked with `@Component`.
2. **Configuration Injection:** Fields annotated with `@Value` are populated with the corresponding configuration values.
3. **Validation:** The `Validator` inspects object fields marked with `@Range` and checks whether their values satisfy the defined constraints.
4. **Route Registration:** The router discovers methods marked with `@Route` and associates them with their respective paths.
5. **Dynamic Method Invocation:** When a path is requested, the router invokes the matching method using reflection.
6. **Fallback Handling:** If a requested path does not match any registered route, the router returns a `404 Not Found` response.

---

## 8. How to Compile and Run

### Prerequisites

- Java Development Kit (JDK) 11 or later.
- Java compiler (`javac`).
- Java runtime (`java`).

### Step 1: Open the Project Directory

Open the CampusBoot project directory in Visual Studio Code or a terminal.

### Step 2: Compile the Source Files

Run the following command from the project root directory:

```bash
javac -d out src/*.java
```

This command compiles all Java source files inside the `src` directory and stores the generated `.class` files inside the `out` directory.

### Step 3: Run the Application

Execute the following command:

```bash
java -cp out Main
```

The application will execute the framework demonstration and display the registration, injection, validation, and routing results in the terminal.

---

## 9. Expected Output

```text
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark

--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)

--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

---

## 10. Learning Outcomes

After completing this project, the following concepts have been explored:

- Understanding Java Reflection and its runtime capabilities.
- Creating custom annotations and defining their retention policies.
- Using reflection to inspect classes, fields, and methods.
- Implementing a basic IoC container.
- Performing dynamic configuration injection.
- Implementing custom field validation.
- Registering and invoking methods through annotation-based routing.
- Understanding the foundational
## Project Execution Output

The following screenshot demonstrates the successful execution of the CampusBoot project, including component registration, dependency injection, validation, and routing.

![CampusBoot Project Output](CampusBoot-output.png)
