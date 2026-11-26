# Spring Boot Interview Questions & Answers

> **Part A** (Q1–39) is from your notes. **Part B** (Q40–77) has extra questions, **Part C** (Q78–118) has advanced questions, and **Part D** (Q119–141) has scenario questions.

# PART A: From Your Notes

## 🔹 Spring Framework & Spring Boot

**1. What is the Spring Framework?**
👉 Spring Framework is a lightweight, open-source Java framework used to build enterprise-level applications. It provides **dependency injection**, **inversion of control**, and modular components.

**2. What is Spring Boot?**
👉 Spring Boot is an extension of the Spring Framework that simplifies the code and reduces complexity. It is a Java-based framework used to develop **stand-alone, production-ready** applications with minimal configuration. It simplifies Spring development by offering an **embedded server, auto-configuration, and fast startup**.

**3. What is the difference between Spring and Spring Boot?**

| Spring Framework | Spring Boot |
|---|---|
| Core framework (IoC, DI, MVC, AOP, JDBC...) | Built on top of Spring to remove setup effort |
| Lots of manual configuration (XML / Java config) | **Auto-configuration** with sensible defaults |
| You manage dependency versions yourself | **Starters** manage compatible versions |
| Needs an external server (Tomcat) for web apps | **Embedded server** (Tomcat by default), run as a plain JAR |
| Slower project setup | Fast setup (Spring Initializr), production features (Actuator) |

---

## 🔹 IoC & Dependency Injection

**4. What is IoC (Inversion of Control)?**
👉 IoC is a **principle**. The IoC container is responsible for **creating, managing and assembling** the objects, instead of your code creating them with `new`. The container reads its configuration (XML, annotations, or Java config) and works accordingly.

**5. What are the main tasks of the IoC container?**
👉
1. Instantiate the application classes (beans)
2. Configure the objects
3. Assemble the dependencies between the objects

⚠️ Note: the container can read metadata from XML, annotations (`@Component`) or Java config (`@Configuration` + `@Bean`), not only XML. Modern Spring Boot apps use annotations and Java config.

**6. What is Dependency Injection (DI)?**
👉 DI is a design pattern where Spring **provides the required objects (dependencies)** to a class instead of the class creating them itself. It gives **loose coupling**.

```java
// Instead of this (tight coupling):
Engine engine = new Engine();

// Spring does this (loose coupling):
@Autowired
Engine engine;
```

**7. Why Dependency Injection?**
👉
- Reduces tight coupling
- Improves testability (easy to inject mocks)
- Makes code easy to maintain
- Follows the IoC principle

**8. What is the difference between IoC and DI?**
👉 **IoC** is a broad design **principle**. **DI** is a specific design **pattern** used to implement that principle. In Spring, IoC is implemented using DI.

**9. What are the types of Dependency Injection?**
👉 Three main types: **Constructor injection**, **Setter injection**, **Field injection**.

**10. What is Constructor Injection?**
👉 Dependencies are provided through the constructor.

```java
@Component
class Car {
    private final Engine engine;

    public Car(Engine engine) {      // @Autowired optional when there is a single constructor
        this.engine = engine;
    }
}
```

**11. What is Setter Injection?**
👉 Dependencies are provided using setter methods, after the object is created.

```java
@Component
class Car {
    private Engine engine;

    @Autowired
    public void setEngine(Engine engine) {
        this.engine = engine;
    }
}
```

**12. What is Field Injection?**
👉 Dependencies are injected directly into fields.

```java
@Component
class Car {
    @Autowired
    Engine engine;
}
```

**13. Which type of DI should you prefer?**
👉 **Constructor injection**, the one recommended by Spring. (Reasons are in Q46.)

---

## 🔹 Component & Autowired

**14. What is `@Component` in Spring? Why use it?**
👉 It marks a class as a **Spring-managed bean**, so Spring can detect it and create its object automatically.
- Enables auto-detection during component scanning
- Removes the need for XML bean configuration
- Allows Dependency Injection using `@Autowired`

**15. What is the difference between `@Component` and Dependency Injection?**
👉 `@Component` is a **tool for registering** an object as a bean. DI is the **design pattern** used to pass that object where it is needed.

**16. What is `@Autowired`?**
👉 It is used to **automatically inject a required bean** into another class.
- Spring finds the matching bean
- Injects it automatically
- Removes the need for the `new` keyword

**17. Where can `@Autowired` be used?**
👉 In three places:
1. **Field injection:** injects the dependency directly into a variable
2. **Constructor injection (recommended ⭐):** injects through the constructor
3. **Setter injection:** injects through setter methods

---

## 🔹 Core Annotations

**18. What is `@SpringBootApplication`?**
👉 It marks the **main class** of a Spring Boot application. It combines three annotations:
- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**19. What is `@Configuration`?**
👉 Indicates that a class contains **bean definitions and configuration logic**. It turns the class into a source of bean definitions, and methods annotated with `@Bean` define the beans.

```java
@Configuration
public class AppConfig {
    @Bean
    public Engine engine() { return new Engine(); }
}
```

**20. What is `@ComponentScan`?**
👉 Specifies the **packages to scan** for Spring components such as controllers, services and repositories.

**21. What is `@EnableAutoConfiguration`?**
👉 Enables **automatic configuration** of the Spring Boot application based on the **classpath** and the properties in `application.properties` / `application.yml`.

---

## 🔹 Controller, Service, Repository

**22. What is `@RestController`?**
👉 Marks a class as a controller that handles incoming HTTP requests and returns responses in formats such as **JSON or XML**.

**23. What is `@Controller`? How is it different from `@RestController`?**
👉 `@Controller` marks a class as a controller too, but its methods return **views** (HTML pages, for example Thymeleaf templates). `@RestController` = `@Controller` + `@ResponseBody`, so the return value is written directly to the response body.

**24. What is `@Service`?**
👉 Marks a class as a **service** that provides the business logic of the application.

**25. What is `@Repository`?**
👉 Marks a class as a **repository** providing data access. Spring also **converts database exceptions into Spring's `DataAccessException`** hierarchy (exception translation).

---

## 🔹 Request Handling Annotations

**26. What is `@RequestMapping`?**
👉 Maps HTTP requests (URLs) to controller classes and methods, supporting the HTTP methods (GET, POST, PUT, DELETE...). It is the foundation of the specialized annotations `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping`.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping            // GET /api/users
    public List<User> all() { ... }

    @PostMapping           // POST /api/users
    public User create(@RequestBody User u) { ... }
}
```

**27. What is `@RequestBody`?**
👉 Extracts the **request body** of an HTTP request and binds it to a method parameter, converting JSON/XML into a Java object.

**28. What is `@ResponseBody`?**
👉 Indicates that the method's return value should be written **directly to the HTTP response body**, converted into the proper format (JSON, XML).

**29. What is `@PathVariable`?**
👉 Extracts values from the **URI path** and binds them to method parameters, capturing dynamic parts of the URL.

```java
@GetMapping("/users/{id}")            // GET /users/101
public User get(@PathVariable Long id) { ... }
```
⚠️ Note: in Spring the path variable is written with curly braces `{id}` in the mapping, not with a colon (`:id` is the Express.js / Node style).

**30. What is `@RequestParam`?**
👉 Extracts **query parameters** (the key-value pairs after `?` in the URL) and binds them to method parameters.

```java
@GetMapping("/users")                 // GET /users?id=122
public User get(@RequestParam("id") Long id) { ... }
```

**31. What is the difference between `@PathVariable` and `@RequestParam`?**

| `@PathVariable` | `@RequestParam` |
|---|---|
| Part of the **URL path** | **Query string** after `?` |
| `/users/122` | `/users?id=122` |
| Identifies a specific resource | Filters, sorting, paging, optional values |
| Required by default | Required by default (`required = false` or `defaultValue` to make it optional) |

**32. What is `@ExceptionHandler`?**
👉 Handles exceptions in a **controlled and centralized** way. You define methods that handle specific exceptions and return custom responses.

```java
@ExceptionHandler(UserNotFoundException.class)
public ResponseEntity<String> handle(UserNotFoundException ex) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
}
```

**33. What is `@RestControllerAdvice`?**
👉 Creates a **global exception handler** that can manage exceptions across **multiple controllers**, centralizing the exception-handling logic (it is `@ControllerAdvice` + `@ResponseBody`).

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> notFound(UserNotFoundException ex) {
        return ResponseEntity.status(404).body(new ErrorResponse(ex.getMessage()));
    }
}
```

---

## 🔹 Starters, Auto-configuration, Initializr, Actuator

**34. Name some of the starters provided by Spring Boot.**
👉
1. `spring-boot-starter-web`: builds web applications and RESTful services using Spring MVC. Uses **Tomcat** as the default embedded container.
2. `spring-boot-starter-data-jpa`: integrates with databases using Hibernate/JPA.
3. `spring-boot-starter-test`: testing with JUnit, Hamcrest, Mockito and more.
4. `spring-boot-starter-web-services`: for Spring Web Services.
5. `spring-boot-starter-security`: adds security features.

**35. What is auto-configuration in Spring Boot?**
👉 Spring Boot auto-configuration simplifies setup by **automatically configuring Spring and third-party libraries based on the dependencies on your classpath**, removing the need for boilerplate configuration, manual beans or XML.

Example: with `spring-boot-starter-web` on the classpath, Boot configures Tomcat, `DispatcherServlet` and Jackson automatically. With `spring-boot-starter-data-jpa` and a DB driver, it configures `DataSource`, `EntityManagerFactory` and a transaction manager.

**36. What is the use of Spring Initializr?**
👉 Spring Initializr (start.spring.io) is a web tool that sets up Spring Boot projects easily and quickly. Setting up a project manually is time-consuming and confusing.
Advantages: rapid project setup, simplified dependency management, and customizable configuration (Maven/Gradle, Java version, packaging, dependencies).

**37. What is Spring Boot Actuator?**
👉 A sub-project of Spring Boot that offers built-in **endpoints and tools for managing and monitoring** your application (health, metrics, environment, beans, loggers and more).

**38. How do you enable Actuator in a Spring Boot application?**
👉
1. Add the Actuator dependency:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
2. Enable/expose the endpoints in `application.properties`:
```properties
management.endpoints.web.exposure.include=health,info,metrics
```
3. Run the app and open `http://localhost:8080/actuator/health`.

By default only the `health` endpoint is exposed over HTTP.

**39. Show an example of `@RequestParam` (search users by name).**
```java
@RestController
public class UserController {

    // GET /search?name=Harish&page=0
    @GetMapping("/search")
    public List<User> search(@RequestParam String name,
                             @RequestParam(defaultValue = "0") int page) {
        return userService.findByName(name, page);
    }
}
```
Query parameters are the key-value pairs after the `?` in the URL.

---

# PART B: Extra Questions Expected in Interviews

## 🔹 Container, Beans & Configuration

**40. What is the difference between BeanFactory and ApplicationContext?**

| BeanFactory | ApplicationContext |
|---|---|
| Basic container | Advanced container (extends BeanFactory) |
| Lazy loading of beans | **Eager** creation of singleton beans at startup |
| Only basic DI | Also: events, i18n messages, AOP, annotation support, environment/profiles |

Spring Boot always uses an `ApplicationContext`.

**41. What are the bean scopes in Spring?**

| Scope | Meaning |
|---|---|
| `singleton` (default) | One instance per Spring container |
| `prototype` | New instance every time it is requested |
| `request` | One per HTTP request (web) |
| `session` | One per HTTP session (web) |
| `application` | One per ServletContext |

```java
@Component
@Scope("prototype")
public class ReportBuilder { }
```
Note: "singleton" means one per **container**, not one per JVM.

**42. What is the bean lifecycle?**
👉
1. Instantiate the bean
2. Inject dependencies
3. Aware callbacks (`BeanNameAware`, `ApplicationContextAware`)
4. `BeanPostProcessor` before-init
5. Initialization: `@PostConstruct` / `InitializingBean.afterPropertiesSet()` / `initMethod`
6. `BeanPostProcessor` after-init (AOP proxies are created here)
7. Bean is ready to use
8. On shutdown: `@PreDestroy` / `DisposableBean.destroy()`

Prototype beans are **not** destroyed by the container.

**43. What is the difference between `@Bean` and `@Component`?**

| `@Component` | `@Bean` |
|---|---|
| Class level | **Method level** (inside a `@Configuration` class) |
| Auto-detected by component scan | Registered explicitly by your method |
| For your own classes | For **third-party classes** or custom construction logic |

```java
@Bean
public ObjectMapper objectMapper() {
    return new ObjectMapper().findAndRegisterModules();
}
```

**44. What is the difference between `@Component`, `@Service`, `@Repository` and `@Controller`?**
👉 All are **stereotype annotations** that register a bean.
- `@Component`: generic bean
- `@Service`: business layer (no extra behavior, it is for readability and AOP targeting)
- `@Repository`: data layer + **exception translation** (to `DataAccessException`)
- `@Controller` / `@RestController`: web layer, handles requests

**45. What are `@Qualifier` and `@Primary`?**
👉 When there are multiple beans of the same type, Spring throws `NoUniqueBeanDefinitionException`.
- `@Primary`: marks the **default** bean to pick
- `@Qualifier("name")`: picks a **specific** bean by name at the injection point

```java
@Bean @Primary
PaymentService cardPayment() { ... }

@Bean
PaymentService upiPayment() { ... }

public OrderService(@Qualifier("upiPayment") PaymentService payment) { ... }
```

**46. Why is constructor injection preferred over field injection?**
👉
- Fields can be `final` → **immutable**, and the object is never half-initialized
- **Easy to test:** pass mocks with plain `new`, no Spring or reflection needed
- Dependencies are **explicit**, and too many constructor parameters reveals a class doing too much
- Circular dependencies are detected at startup
- `@Autowired` is optional when there is a single constructor (Spring 4.3+)
- Works well with Lombok `@RequiredArgsConstructor`

**47. What is `@Lazy`?**
👉 Creates the bean **only when first needed** instead of at startup (`@Lazy` on a bean or injection point, or `spring.main.lazy-initialization=true` globally). It speeds up startup, but errors show up later at runtime.

**48. What is a circular dependency and how do you fix it?**
👉 Bean A needs B and B needs A. Spring Boot 2.6+ **prohibits** it by default and fails at startup (`BeanCurrentlyInCreationException`).
Fixes (best first):
- **Redesign:** extract the shared logic into a third bean
- Use `@Lazy` on one injection point
- Use setter injection for one side
- (Not recommended) `spring.main.allow-circular-references=true`

**49. What is `@Value`?**
👉 Injects a value from properties/environment into a field.

```java
@Value("${app.name}")
private String appName;

@Value("${app.timeout:30}")      // default value 30
private int timeout;
```

**50. What is `@ConfigurationProperties` and how is it different from `@Value`?**
👉 `@ConfigurationProperties` binds a **group of properties** to a typed class.

```java
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(String host, int port, String username) { }
```
```properties
app.mail.host=smtp.example.com
app.mail.port=587
```

| `@Value` | `@ConfigurationProperties` |
|---|---|
| One property at a time | Whole group, type-safe |
| SpEL supported | Relaxed binding (`mail-host` = `mailHost`) |
| No validation | Supports `@Validated` |

**51. What is `@Profile`?**
👉 Activates a bean or config only for a given profile (dev, test, prod).

```java
@Profile("dev")
@Bean
DataSource devDataSource() { ... }
```
```properties
spring.profiles.active=dev
```
Profile-specific files: `application-dev.properties`, `application-prod.properties`.

**52. `application.properties` vs `application.yml`?**
👉 Same purpose. YAML is hierarchical and less repetitive, and supports multiple profile documents in one file. Properties is flat. Don't mix both for the same keys. YAML indentation errors are the common pitfall.

**53. What is the order of property precedence in Spring Boot (highest first)?**
👉 Command-line args → Java system properties → OS environment variables → profile-specific files (`application-{profile}`) → `application.properties/yml` (files **outside** the jar override those inside) → `@PropertySource` → default properties.
This is why you can override anything in production using **environment variables** or `--server.port=9090`.

---

## 🔹 Web Layer

**54. What is `ResponseEntity`?**
👉 Represents the **whole HTTP response**: status code, headers and body.

```java
@PostMapping("/users")
public ResponseEntity<User> create(@RequestBody User u) {
    User saved = service.save(u);
    return ResponseEntity.created(URI.create("/users/" + saved.getId())).body(saved);
}
```

**55. What is `@ResponseStatus`?**
👉 Sets the HTTP status for a method or an exception class.

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class UserNotFoundException extends RuntimeException { }
```

**56. How do you validate request data?**
👉 Add `spring-boot-starter-validation`, put constraints on the DTO, and use `@Valid` on the parameter.

```java
public record UserRequest(
    @NotBlank String name,
    @Email String email,
    @Min(18) int age) { }

@PostMapping("/users")
public User create(@Valid @RequestBody UserRequest req) { ... }
```
Failure throws `MethodArgumentNotValidException` (handle it in `@RestControllerAdvice` to return a 400). Use `@Validated` on the class to validate `@PathVariable` / `@RequestParam` (throws `ConstraintViolationException`).

**57. What are `@RequestHeader` and `@CookieValue`?**
👉 They bind an HTTP **header** or **cookie** value to a method parameter.

```java
@GetMapping("/info")
public String info(@RequestHeader("User-Agent") String agent,
                   @CookieValue(name = "sessionId", required = false) String sid) { ... }
```

**58. What is CORS and how do you enable it?**
👉 Cross-Origin Resource Sharing: browsers block calls from another origin (for example a React app on `localhost:3000` calling an API on `localhost:8080`) unless the server allows it.

```java
@CrossOrigin(origins = "http://localhost:3000")      // one controller/method

@Bean
WebMvcConfigurer cors() {                            // global
    return new WebMvcConfigurer() {
        public void addCorsMappings(CorsRegistry r) {
            r.addMapping("/api/**").allowedOrigins("http://localhost:3000");
        }
    };
}
```
With Spring Security, CORS must also be enabled in the security config.

**59. Why use DTOs instead of exposing entities?**
👉 Hides internal/sensitive fields, controls the API contract, avoids lazy-loading and JSON recursion problems, and decouples the DB schema from the API. Map with MapStruct or manual mappers.

**60. How does Spring MVC handle a request (DispatcherServlet flow)?**
👉
1. Request reaches `DispatcherServlet` (front controller)
2. `HandlerMapping` finds the controller method
3. `HandlerAdapter` calls it (arguments resolved, `@RequestBody` converted)
4. Controller returns a result
5. For `@RestController`: an `HttpMessageConverter` (Jackson) writes JSON. For views: `ViewResolver` renders the page
6. Response is returned to the client

**61. What is the difference between a Filter and an Interceptor?**

| Filter | HandlerInterceptor |
|---|---|
| Servlet specification, runs **before** `DispatcherServlet` | Spring MVC, runs **around the controller** |
| Can wrap/modify request & response | `preHandle`, `postHandle`, `afterCompletion` |
| No knowledge of the handler method | Knows which handler/controller is called |
| Use: security, logging, CORS, compression | Use: auth checks, timing, request context |

**62. What are the commonly used Jackson annotations?**
👉 `@JsonIgnore` (skip a field), `@JsonProperty("user_name")` (rename), `@JsonFormat` (date format), `@JsonInclude(NON_NULL)` (skip nulls), `@JsonIgnoreProperties(ignoreUnknown = true)`.

**63. RestTemplate vs WebClient vs RestClient?**

| Client | Notes |
|---|---|
| `RestTemplate` | Older, blocking, in maintenance mode |
| `WebClient` | Reactive/non-blocking (needs WebFlux), can also be used blocking |
| `RestClient` (Spring 6.1 / Boot 3.2+) | Modern **blocking** fluent API, the recommended replacement for RestTemplate |

```java
User u = restClient.get().uri("/users/{id}", 1).retrieve().body(User.class);
```

**64. What are the ways to handle exceptions in Spring Boot?**
👉
1. `@ExceptionHandler` inside a controller (that controller only)
2. `@RestControllerAdvice` (global, recommended)
3. `@ResponseStatus` on custom exceptions
4. `ResponseStatusException` thrown directly
5. A custom `ErrorController` / `ErrorAttributes` for the default `/error` response

---

## 🔹 Boot Basics

**65. What happens when `SpringApplication.run()` is called?**
👉
1. Creates the `ApplicationContext` (type decided by the classpath: servlet web, reactive, or none)
2. Loads configuration (properties, profiles, environment)
3. Performs component scanning and applies auto-configuration
4. Creates the singleton beans
5. Starts the embedded server (for web apps)
6. Runs `CommandLineRunner` / `ApplicationRunner` beans
7. Publishes `ApplicationReadyEvent`

**66. What is the embedded server and how do you change it or its port?**
👉 The server (Tomcat by default) is packaged inside the application, so no external server is needed.
```properties
server.port=9090
server.servlet.context-path=/api
```
To switch the server: exclude `spring-boot-starter-tomcat` from `spring-boot-starter-web` and add `spring-boot-starter-jetty` (Undertow is another option, depending on your Boot version).

**67. Executable JAR vs WAR?**
👉
- **JAR** (default): a "fat jar" with the app, dependencies and the embedded server, run with `java -jar app.jar`
- **WAR:** deployed to an external servlet container. Needs `packaging war`, a `SpringBootServletInitializer`, and the Tomcat starter as `provided`

**68. What is Spring Boot DevTools?**
👉 A development helper: **automatic restart** when classes change, LiveReload, and development-friendly defaults. It is automatically disabled for a packaged production jar.

**69. How does logging work in Spring Boot?**
👉 Default is **Logback** through the SLF4J API. Default level is `INFO`.
```properties
logging.level.root=INFO
logging.level.com.myapp=DEBUG
logging.file.name=app.log
```
```java
private static final Logger log = LoggerFactory.getLogger(UserService.class);   // or Lombok @Slf4j
log.info("User {} created", id);       // use {} placeholders, not string concatenation
```

**70. What are the useful Actuator endpoints?**

| Endpoint | Purpose |
|---|---|
| `/actuator/health` | App and dependency health (DB, disk) |
| `/actuator/info` | App info |
| `/actuator/metrics` | JVM, HTTP, pool metrics |
| `/actuator/env` | Environment/properties |
| `/actuator/beans` | All beans |
| `/actuator/mappings` | All request mappings |
| `/actuator/loggers` | View/change log levels at runtime |
| `/actuator/conditions` | Auto-configuration report |
| `/actuator/threaddump`, `/heapdump` | Diagnostics |

**71. How do you create a custom health indicator?**
```java
@Component
public class PaymentGatewayHealth implements HealthIndicator {
    @Override
    public Health health() {
        boolean up = gatewayClient.ping();
        return up ? Health.up().build()
                  : Health.down().withDetail("reason", "gateway unreachable").build();
    }
}
```

**72. What are the testing annotations in Spring Boot?**

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Loads the **full** application context (integration test) |
| `@WebMvcTest` | Only the web layer (controllers) with `MockMvc` |
| `@DataJpaTest` | Only JPA components + embedded DB, rolls back after each test |
| `@JdbcTest` | Only JDBC components |
| `@RestClientTest`, `@JsonTest` | Slices for clients / JSON |

**73. How do you mock a bean in a Spring Boot test?**
👉 `@MockBean` (older) is deprecated in newer versions in favor of Spring's `@MockitoBean`. For plain unit tests use Mockito's `@Mock` and `@InjectMocks` with no Spring context, which is faster.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean UserService service;     // @MockBean in older Boot versions

    @Test
    void getUser() throws Exception {
        when(service.find(1L)).thenReturn(new User(1L, "Harish"));
        mockMvc.perform(get("/users/1")).andExpect(status().isOk());
    }
}
```

**74. What are `@Scheduled` and `@Async`?**
👉
- `@Scheduled` runs a method on a schedule (`fixedRate`, `fixedDelay`, `cron`). Needs `@EnableScheduling`.
- `@Async` runs a method in **another thread**. Needs `@EnableAsync`. Return `void` or `CompletableFuture`.

```java
@Scheduled(cron = "0 0 2 * * *")     // every day at 2 AM
public void nightlyJob() { ... }
```
`@Async` works through a proxy, so self-invocation does not run asynchronously.

**75. What is `@Cacheable`?**
👉 Caches a method's result by its arguments. Needs `@EnableCaching` and a cache provider (Caffeine, Redis...).

```java
@Cacheable("users")
public User findById(Long id) { ... }

@CacheEvict(value = "users", key = "#id")
public void delete(Long id) { ... }
```

**76. What changed in Spring Boot 3 (baseline requirements)?**
👉 Java **17 minimum**, Spring Framework 6, and the Java EE → **Jakarta EE** namespace change (`javax.*` → `jakarta.*`, for example `jakarta.persistence.Entity`). Hibernate 6 and Spring Security 6 come with it.

**77. What is the typical layered architecture of a Spring Boot REST app?**
👉
```
Controller (@RestController): HTTP, DTOs, validation
      ↓
Service (@Service): business logic, @Transactional
      ↓
Repository (@Repository / JpaRepository): data access
      ↓
Database
```
Plus DTO/mapper classes, the exception handler (`@RestControllerAdvice`), and configuration classes.

---

# PART C: Advanced Questions Expected in Interviews

## 🔹 Auto-configuration & Container Internals

**78. How does auto-configuration work internally?**
👉
1. `@EnableAutoConfiguration` (inside `@SpringBootApplication`) triggers an import selector
2. It reads the list of auto-configuration classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` inside the Boot jars (older versions used `spring.factories`)
3. Each auto-configuration class is **conditional**: it applies only if its conditions match (class on classpath, bean missing, property set...)
4. Matching ones register their beans (DataSource, DispatcherServlet, ObjectMapper...)
5. Your own beans always win, because most defaults use `@ConditionalOnMissingBean`

**79. What are the `@Conditional...` annotations?**

| Annotation | Applies when |
|---|---|
| `@ConditionalOnClass` / `OnMissingClass` | A class is / is not on the classpath |
| `@ConditionalOnBean` / `OnMissingBean` | A bean exists / does not exist |
| `@ConditionalOnProperty` | A property has a given value |
| `@ConditionalOnWebApplication` | It is a web app |
| `@Conditional` (custom `Condition`) | Your own logic |

```java
@Bean
@ConditionalOnMissingBean
public ObjectMapper objectMapper() { ... }    // backs off if you define your own
```

**80. How do you exclude an auto-configuration, and how do you see what was auto-configured?**
👉
```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
// or: spring.autoconfigure.exclude=org.springframework...DataSourceAutoConfiguration
```
To see why something was or wasn't configured, run with `--debug` (or `debug=true`) to print the **conditions evaluation report** (positive and negative matches), or use `/actuator/conditions`.

**81. How do you create a custom Spring Boot starter?**
👉 Two modules by convention:
1. **`xyz-spring-boot-autoconfigure`**: `@AutoConfiguration` classes with `@ConditionalOn...`, `@ConfigurationProperties`, registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
2. **`xyz-spring-boot-starter`**: an empty module that only pulls in the autoconfigure module and the needed dependencies

Teams use it to share common logging, security or client configuration across microservices.

**82. Why must your classes be in the same package (or a sub-package) as the main class?**
👉 `@SpringBootApplication` runs `@ComponentScan` starting from the **main class's package**. Beans in other packages are **not found** (`NoSuchBeanDefinitionException`). Fix: move the main class to a root package, or add `@ComponentScan(basePackages = {...})`.

**83. What is the difference between `BeanPostProcessor` and `BeanFactoryPostProcessor`?**

| BeanFactoryPostProcessor | BeanPostProcessor |
|---|---|
| Runs **before** beans are created | Runs around the **initialization of each bean** |
| Modifies **bean definitions** (metadata) | Modifies / wraps **bean instances** |
| Example: `${...}` placeholder resolution | Example: creates AOP proxies, handles `@Autowired` / `@PostConstruct` |

**84. How does Spring choose a bean when several candidates match?**
👉 By type first. If more than one matches: `@Primary` bean → `@Qualifier` match → then the **injection point's name** (field/parameter name matching a bean name) → otherwise `NoUniqueBeanDefinitionException`.

**85. What are JDK dynamic proxies and CGLIB proxies in Spring?**
👉 Spring uses proxies for AOP features (`@Transactional`, `@Async`, `@Cacheable`, security).
- **JDK proxy:** needs the bean to implement an interface
- **CGLIB proxy:** creates a **subclass** of the bean class (so the class and methods must not be `final`)
- Spring Boot defaults to **CGLIB** (`spring.aop.proxy-target-class=true`)

**86. What are the main AOP concepts?**
👉
- **Aspect:** a class holding cross-cutting logic (`@Aspect`)
- **Join point:** a point in execution (in Spring, a method call)
- **Pointcut:** expression that selects join points
- **Advice:** the action: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`

```java
@Aspect
@Component
public class TimingAspect {
    @Around("execution(* com.app.service..*(..))")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try { return pjp.proceed(); }
        finally { log.info("{} took {} ms", pjp.getSignature(), System.currentTimeMillis() - start); }
    }
}
```
Use cases: logging, timing, transactions, security, caching.

**87. What is the self-invocation problem?**
👉 Calling a proxied method from **another method in the same class** (`this.method()`) bypasses the proxy, so `@Transactional`, `@Async`, `@Cacheable` and security annotations **don't apply**. Fix: move the method to another bean, or inject the bean into itself / use `AopContext`.

**88. How does `@Transactional` work in Spring Boot, and where should it go?**
👉 Through an AOP proxy: begin the transaction before the method, commit on success, roll back on a `RuntimeException`/`Error` (checked exceptions only with `rollbackFor`). Put it on **public service-layer methods**. Spring Boot auto-configures the transaction manager (`JpaTransactionManager` or `DataSourceTransactionManager`). (See the Spring JDBC file, Q43–53 and Q96–109, for the full details.)

**89. What is the difference between `CommandLineRunner` and `ApplicationRunner`?**
👉 Both run code **after the context is started** (for example, load seed data).
- `CommandLineRunner.run(String... args)` gets raw args
- `ApplicationRunner.run(ApplicationArguments args)` gets parsed args (`--name=value` options)
Order with `@Order`.

**90. How do application events work?**
👉 Beans publish events with `ApplicationEventPublisher`, and others listen with `@EventListener`. Boot publishes lifecycle events (`ApplicationStartedEvent`, `ApplicationReadyEvent`, `ContextClosedEvent`).

```java
publisher.publishEvent(new OrderPlacedEvent(order.getId()));

@EventListener
public void onOrderPlaced(OrderPlacedEvent e) { ... }

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)   // run only after DB commit
public void afterCommit(OrderPlacedEvent e) { ... }
```

**91. How do you enable graceful shutdown?**
```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```
The server stops accepting new requests and waits for in-flight ones to finish. It is important for rolling deployments in Kubernetes.

**92. How do you handle externalized configuration and secrets?**
👉 Never keep secrets in the repo. Use **environment variables**, a secrets manager (Vault, AWS/Azure secrets, Kubernetes Secrets), or a config server. Use `spring.config.import` to load external sources. Use profiles for non-secret per-environment settings. Don't log secrets, and restrict the `/env` and `/configprops` actuator endpoints.

---

## 🔹 Web Layer (Advanced)

**93. How does content negotiation work?**
👉 The client's `Accept` header decides the response format, and `Content-Type` decides how the request body is read. Spring uses `HttpMessageConverter`s: Jackson for JSON (default), and `jackson-dataformat-xml` on the classpath adds XML. You can restrict with `produces` / `consumes`.

```java
@PostMapping(value = "/users", consumes = "application/json", produces = "application/json")
```
No matching converter gives **415 Unsupported Media Type** (request) or **406 Not Acceptable** (response).

**94. What is `ProblemDetail` (RFC 7807)?**
👉 A standard JSON error format (`type`, `title`, `status`, `detail`, `instance`) supported in Spring 6 / Boot 3.

```java
@ExceptionHandler(UserNotFoundException.class)
public ProblemDetail notFound(UserNotFoundException ex) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    pd.setTitle("User not found");
    return pd;
}
```
Enable for built-in MVC exceptions with `spring.mvc.problemdetails.enabled=true`.

**95. How do you write a custom interceptor?**
```java
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        return req.getHeader("X-Api-Key") != null;   // false = request stops here
    }
}

@Configuration
class WebConfig implements WebMvcConfigurer {
    @Autowired AuthInterceptor interceptor;
    public void addInterceptors(InterceptorRegistry r) {
        r.addInterceptor(interceptor).addPathPatterns("/api/**");
    }
}
```

**96. How do you handle long-running requests (async REST)?**
👉 Return `Callable`, `DeferredResult` or `CompletableFuture` from the controller. The servlet thread is released while the work runs on another thread. In newer setups, **virtual threads** (`spring.threads.virtual.enabled=true`, Java 21+, Boot 3.2+) let simple blocking code scale much better.

**97. How do you upload a file?**
```java
@PostMapping("/upload")
public String upload(@RequestParam("file") MultipartFile file) throws IOException {
    Files.copy(file.getInputStream(), Path.of("uploads", file.getOriginalFilename()));
    return "uploaded";
}
```
```properties
spring.servlet.multipart.max-file-size=10MB      # default 1MB
spring.servlet.multipart.max-request-size=20MB   # default 10MB
```
Validate the file name, type and size, and never trust `getOriginalFilename()` for the path (path traversal risk).

**98. What are the ways to version a REST API?**
👉 URI (`/v1/users`), request header (`X-API-VERSION`), media type (`Accept: application/vnd.app.v1+json`), or query param (`?version=1`). URI versioning is the simplest and most common. Newer Spring versions also add built-in API versioning support, so check your version's docs.

**99. How do you implement pagination in a REST API?**
👉 Accept `Pageable` in the controller (`?page=0&size=10&sort=name,desc`) and return a `Page` (or your own response DTO with items + total).

```java
@GetMapping("/users")
public Page<UserDto> list(Pageable pageable) {
    return userRepo.findAll(pageable).map(mapper::toDto);
}
```
Cap the maximum page size to protect the server.

---

## 🔹 Spring Security

**100. What is the difference between authentication and authorization?**
👉 **Authentication** = who are you (login, token). **Authorization** = what are you allowed to do (roles, permissions). Typical status codes: **401** unauthenticated, **403** forbidden.

**101. How do you configure security in Spring Boot 3 (Spring Security 6)?**
👉 Declare a `SecurityFilterChain` bean. (`WebSecurityConfigurerAdapter` has been **removed**.)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())                         // typical for stateless APIs
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/auth/**", "/actuator/health").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

**102. How does JWT authentication work?**
👉
1. Client sends credentials to `/auth/login`
2. Server verifies them and returns a **signed JWT** (with subject, roles, expiry)
3. Client sends `Authorization: Bearer <token>` with each request
4. A filter validates the **signature and expiry**, loads the user, and sets the `SecurityContext`
5. Authorization rules then apply

The server stays **stateless**. Keep tokens short-lived, use refresh tokens, and protect the signing key.

**103. Why is CSRF usually disabled for stateless APIs, and how does CORS fit in?**
👉 **CSRF** attacks exploit browser-managed **cookies/sessions**. If the API uses a bearer token header (not cookies), CSRF isn't applicable, so it is commonly disabled. For session/cookie-based apps keep CSRF **enabled**. **CORS** decides which browser origins may call the API, and with Spring Security it must be configured in the security chain (`http.cors(...)`) so that preflight requests aren't blocked.

**104. How do you store passwords?**
👉 Never plain text. Use a `PasswordEncoder` with **BCrypt** (or Argon2): one-way, **salted**, adaptive (slow on purpose).

```java
@Bean
PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }

String hash = encoder.encode(rawPassword);
boolean ok  = encoder.matches(rawPassword, hash);
```

**105. What is method-level security?**
👉 Enable it with `@EnableMethodSecurity`, then secure methods:

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

@PreAuthorize("#id == authentication.principal.id")   // only own data
public User getProfile(Long id) { ... }
```

---

## 🔹 Production & Operations

**106. How do you secure Actuator endpoints in production?**
👉
- Expose only what you need: `management.endpoints.web.exposure.include=health,info,prometheus`
- Protect sensitive ones (`env`, `heapdump`, `beans`, `loggers`) with Spring Security (admin role only)
- Use a **separate management port** (`management.server.port=9001`) that is not publicly reachable
- Mask secrets (`management.endpoint.env.show-values=never`)

**107. How do you expose metrics to Prometheus/Grafana?**
👉 Actuator is built on **Micrometer**. Add `micrometer-registry-prometheus`, expose `/actuator/prometheus`, and let Prometheus scrape it. You get JVM, HTTP, DB pool (Hikari), and custom metrics (`MeterRegistry`). Distributed tracing is available with Micrometer Tracing.

**108. What are liveness and readiness probes?**
👉 Used by Kubernetes. **Liveness**: is the app alive (restart it if not)? **Readiness**: can it receive traffic right now?
```properties
management.endpoint.health.probes.enabled=true
```
Endpoints: `/actuator/health/liveness` and `/actuator/health/readiness`. (They are enabled automatically on Kubernetes.) Don't include external dependencies (DB) in **liveness**, or a DB outage will restart all pods.

**109. How do you containerize a Spring Boot app?**
👉
- Buildpacks: `./mvnw spring-boot:build-image` (no Dockerfile needed)
- Or a multi-stage Dockerfile using the **layered jar** (dependencies in a separate layer for better caching), with a JRE-only base image

```dockerfile
FROM eclipse-temurin:21-jre
COPY target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```
Also set container-aware memory options, a non-root user, and graceful shutdown.

**110. What is a GraalVM native image / AOT in Spring Boot?**
👉 Spring AOT processing + GraalVM compile the app ahead-of-time into a native executable: **very fast startup and lower memory**. Trade-offs: much **longer build time**, limits on reflection/dynamic proxies (needs hints), and some libraries need extra support.

**111. How do you reduce Spring Boot startup time?**
👉
- Remove unused dependencies and exclude unused auto-configurations
- `spring.main.lazy-initialization=true`
- Narrow component scanning, avoid heavy work in `@PostConstruct`
- Use AOT / CDS (Class Data Sharing) or a native image
- Measure first (`BufferingApplicationStartup` + `/actuator/startup`)

**112. How do you tune the embedded Tomcat?**
```properties
server.tomcat.threads.max=200          # default 200 worker threads
server.tomcat.accept-count=100         # queue when all threads are busy
server.tomcat.max-connections=8192
server.tomcat.connection-timeout=20s
```
Remember that the DB pool (for example Hikari's default 10 connections) is often the real bottleneck, not Tomcat threads.

**113. What are virtual threads in Spring Boot?**
👉 With Java 21+ and Boot 3.2+, `spring.threads.virtual.enabled=true` runs request handling (and `@Async`, schedulers) on **virtual threads**. Blocking calls (JDBC, REST) no longer tie up expensive platform threads, so throughput under high concurrency improves without reactive code. Be careful with `synchronized` blocks that pin threads and with limited resources like the DB pool.

**114. How do multiple profiles and config imports work?**
```yaml
spring:
  profiles:
    active: dev
---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 8081
```
Profile groups (`spring.profiles.group.prod=prod-db,prod-logging`) and `spring.config.import=optional:configtree:/run/secrets/` (or Vault/Config Server) load extra config.

**115. How do you do integration tests with a real database?**
👉 Use **Testcontainers** with `@ServiceConnection` (Boot 3.1+) so the datasource properties are wired automatically, or `@DynamicPropertySource` for custom properties.

```java
@SpringBootTest
@Testcontainers
class OrderIT {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16");
}
```

**116. What are the most common startup errors and what do they mean?**

| Error | Cause / Fix |
|---|---|
| `Web server failed to start. Port 8080 was already in use` | Another process uses the port. Change `server.port` or stop the other process |
| `Failed to configure a DataSource: 'url' attribute is not specified` | JDBC starter without DB properties. Add `spring.datasource.*` or exclude the auto-config |
| `NoSuchBeanDefinitionException` | Bean missing, or not scanned (wrong package) |
| `NoUniqueBeanDefinitionException` | Multiple beans of a type. Use `@Primary` / `@Qualifier` |
| `BeanCurrentlyInCreationException` | Circular dependency |
| `Could not resolve placeholder 'x'` | Property missing in config. Add it or give a default `${x:default}` |
| `Unable to find a @SpringBootConfiguration` | Test or main class in the wrong package |
| Whitelabel Error Page (404) | No controller mapping for the URL |

**117. How do you safely upgrade from Spring Boot 2 to 3?**
👉
1. First upgrade to the **latest 2.7.x** and fix deprecation warnings
2. Move to **Java 17+**
3. Use `spring-boot-properties-migrator` to detect renamed properties
4. Replace `javax.*` with `jakarta.*` imports
5. Replace `WebSecurityConfigurerAdapter` with `SecurityFilterChain` beans
6. Check Hibernate 6 changes (ID generation, HQL differences)
7. Upgrade third-party libraries to Boot 3 compatible versions, run the full test suite, then move to the target 3.x

**118. How does `@ConfigurationProperties` binding work (relaxed binding)?**
👉 Boot binds properties to a class with **relaxed rules**: `app.mail-host`, `app.mailHost`, `APP_MAIL_HOST` (env var) all map to `mailHost`. Enable with `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties`, and add `@Validated` + constraints (`@NotBlank`, `@Min`) to **fail fast** at startup when the configuration is wrong. Records and constructor binding give immutable config.

---

# PART D: Scenario Questions

**119. Scenario: the app fails with "Failed to configure a DataSource: 'url' attribute is not specified". What do you do?**
👉 Boot found a JDBC/JPA starter but no database configuration. Add `spring.datasource.url/username/password` (and the driver dependency), or if the app doesn't need a DB, remove the starter or exclude `DataSourceAutoConfiguration`. Also check that the profile-specific properties file is actually loaded.

**120. Scenario: "Port 8080 was already in use". What are your options?**
👉 Find and stop the process using the port, or change it: `server.port=8081` (or `--server.port=0` for a random port in tests). In CI or tests use `@SpringBootTest(webEnvironment = RANDOM_PORT)`.

**121. Scenario: two implementations of an interface exist and the app fails with `NoUniqueBeanDefinitionException`. How do you fix it?**
👉 Mark one as `@Primary` if it is the default, or select explicitly using `@Qualifier("name")` at the injection point. To use all of them, inject a `List<PaymentService>` or `Map<String, PaymentService>` and choose by key (strategy pattern).

**122. Scenario: a class is annotated with `@Service` but the app says the bean is not found. Why?**
👉 Most likely it is **outside the component-scan base package** (the main class package and sub-packages). Move the main class up, or add `@ComponentScan` / `scanBasePackages`. Other causes: missing annotation, the bean is excluded by a `@Profile` or `@Conditional`, or the class is not a Spring-managed instance (created with `new`).

**123. Scenario: after upgrading Spring Boot the app fails with a circular dependency error. What do you do?**
👉 Boot 2.6+ prohibits circular references by default. The long-term fix is to **redesign** (extract the common logic into a third bean, or use events). A quick fix is `@Lazy` on one injection point. `spring.main.allow-circular-references=true` is only a temporary workaround.

**124. Scenario: you need different DB URLs, log levels and credentials for dev, test and prod. How do you set it up?**
👉 Use **profiles**: `application-dev.yml`, `application-prod.yml`, and `spring.profiles.active` set by the environment (not hardcoded). Keep non-secret defaults in the files, and take **secrets from environment variables or a vault**: `spring.datasource.password=${DB_PASSWORD}`. Never commit real credentials.

**125. Scenario: every API should return errors in one consistent JSON format. How?**
👉 Create one `@RestControllerAdvice` that maps exceptions to an `ErrorResponse` (or `ProblemDetail`): custom business exceptions (404, 409), `MethodArgumentNotValidException` (400), `ConstraintViolationException` (400), `AccessDeniedException` (403), and a catch-all `Exception` handler (500) that logs the stack trace but returns a **generic message** (no internal details).

**126. Scenario: the API must return all field validation errors with a 400 status. How?**
```java
@RestControllerAdvice
public class ValidationHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handle(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
}
```
Result: `{"email": "must be a well-formed email address", "name": "must not be blank"}`.

**127. Scenario: a POST request returns `415 Unsupported Media Type`. Why?**
👉 The `Content-Type` header is missing or doesn't match what the endpoint consumes (usually `application/json`). Check the client sends `Content-Type: application/json`, that the endpoint's `consumes` matches, and that a JSON converter (Jackson) is on the classpath.

**128. Scenario: a request returns 400, 404 or 405. How do you tell them apart and debug?**
👉
- **400:** malformed JSON, wrong types, failed validation. Check the response body and `HttpMessageNotReadableException` in the logs
- **404:** URL/path variable mismatch, wrong context path, or no mapping. Check `/actuator/mappings`
- **405:** the URL exists but not for that HTTP method (for example calling GET on a `@PostMapping`)

Turn on `logging.level.org.springframework.web=DEBUG` to see why the request was rejected.

**129. Scenario: the React/Angular frontend gets a CORS error calling your API. What do you check?**
👉 Add the CORS config for the frontend origin (`@CrossOrigin` or a global `WebMvcConfigurer`). If **Spring Security** is used, enable CORS in the security chain too (otherwise the **preflight OPTIONS** request is blocked with 401/403). Check allowed methods, headers, and `allowCredentials` (cannot be combined with `*` origins).

**130. Scenario: uploading a 5 MB file fails with an exception. Why?**
👉 The default `spring.servlet.multipart.max-file-size` is 1MB. Increase `max-file-size` and `max-request-size`. Also check any reverse proxy limit (for example nginx `client_max_body_size`).

**131. Scenario: you run 3 instances and the `@Scheduled` job executes 3 times. How do you fix it?**
👉 `@Scheduled` runs on every instance. Use a **distributed lock** (ShedLock with a DB/Redis table), a clustered scheduler (Quartz with JDBC job store), or run the job in a single dedicated instance or a Kubernetes CronJob. Make the job idempotent anyway.

**132. Scenario: in Kubernetes the pods restart repeatedly. What do you check?**
👉 Failing **liveness** probe (too aggressive timing, or it checks the DB), startup taking longer than the probe's initial delay (use a **startup probe**), OOMKilled (memory limit too low vs JVM heap), or crashes from startup errors. Check `kubectl describe pod` / logs. Keep liveness simple, and put dependency checks in **readiness**.

**133. Scenario: one API is slow in production. How do you investigate?**
👉
1. Measure: Actuator/Micrometer metrics (`http.server.requests`), tracing, logs with timings
2. Find where the time goes: DB (slow query, N+1, missing index), remote calls, serialization, locks, GC
3. Check DB pool usage (waiting for connections) and thread pool saturation
4. Take thread dumps during slowness
5. Fix the bottleneck (index, fetch join, caching, pagination, async, timeouts)

**134. Scenario: the app gets `OutOfMemoryError` / is OOMKilled in a container. What do you do?**
👉 Check the container memory limit vs JVM settings (`-XX:MaxRAMPercentage=75`), look for leaks (heap dump via `/actuator/heapdump`, analyze in Eclipse MAT / VisualVM), large result sets loaded into memory (use pagination/streaming), unbounded caches or queues, and too many threads. Remember total memory = heap + metaspace + thread stacks + native memory.

**135. Scenario: you must trace a single request across logs (correlation id). How?**
👉 Add a **filter** that reads or creates a `X-Correlation-Id`, puts it in the SLF4J **MDC**, and returns it in the response header. Print it with the logging pattern `%X{correlationId}`. Pass it to downstream calls. With **Micrometer Tracing** the `traceId`/`spanId` are added to logs automatically.

```java
MDC.put("correlationId", id);
try { chain.doFilter(req, res); } finally { MDC.clear(); }
```

**136. Scenario: under heavy load requests time out although CPU is low. Why?**
👉 Thread or connection **starvation**: all Tomcat threads are blocked waiting on slow downstream calls or on the **DB connection pool** (default 10). Check thread dumps and pool metrics. Fixes: timeouts on every remote call, size the pool properly, reduce transaction length, cache, use async/virtual threads, and apply backpressure or rate limiting.

**137. Scenario: a `@Transactional` method does not roll back in Spring Boot. Why?**
👉
- The exception is a **checked exception** (needs `rollbackFor`)
- The exception was **caught** inside the method
- **Self-invocation**, or the method is `private`/`final`
- The class isn't a Spring bean (created with `new`)
- The DB table doesn't support transactions (MySQL MyISAM)

**138. Scenario: your service calls another microservice that is sometimes slow or down. How do you protect yourself?**
👉 Set **connect and read timeouts** on the HTTP client, add **retries with backoff** only for idempotent calls, use a **circuit breaker** and fallback (Resilience4j), limit concurrency (bulkhead), and monitor failures. Never use unbounded timeouts.

**139. Scenario: users double-click "Pay" and two payments are created. How do you prevent it?**
👉 Use an **idempotency key**: the client sends a unique `Idempotency-Key` header, the server stores it with the result (unique constraint), and a repeated request returns the **stored response** instead of processing again. Also disable the button on the UI, but the server-side guard is the real protection.

**140. Scenario: design a clean CRUD REST API for a `Student` resource in Spring Boot.**
👉
```
POST   /api/students        → create (201 + Location)
GET    /api/students/{id}   → read (200 / 404)
GET    /api/students?page=0&size=10  → list/paginate
PUT    /api/students/{id}   → update (200)
DELETE /api/students/{id}   → delete (204)
```
- `StudentController` (DTOs, `@Valid`) → `StudentService` (`@Transactional`, mapping, business rules) → `StudentRepository` (`JpaRepository`)
- `StudentRequest` / `StudentResponse` DTOs (don't expose the entity)
- `@RestControllerAdvice` for errors, and correct status codes
- Unit tests for the service, `@WebMvcTest` for the controller, `@DataJpaTest` for the repository

**141. Scenario: the JSON response is leaking a sensitive field (for example `password`). How do you stop it?**
👉 Best: return a **DTO** that doesn't contain the field. Alternatively mark it `@JsonIgnore` (or use `@JsonProperty(access = WRITE_ONLY)` so it can be accepted in requests but never returned). Also never log it, and store only the password **hash**.
