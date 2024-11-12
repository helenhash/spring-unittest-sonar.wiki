## Config

For previous Spring boot version,

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-test</artifactId>
	<scope>test</scope>
	<exclusions>
		<exclusion>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
		</exclusion>
	</exclusions>
</dependency>

<!-- junit 5 -->
<dependency>
	<groupId>org.junit.jupiter</groupId>
	<artifactId>junit-jupiter-engine</artifactId>
	<version>${junit-jupiter.version}</version>
	<scope>test</scope>
</dependency>        
```
exclude junit4 from spring-boot-starter-test, and include the JUnit 5 jupiter
Mockito is also include in spring boot test starter

https://www.baeldung.com/mockito-junit-5-extension

For newer Spring boot version, The spring-boot-starter-test dependency transitively imports JUnit 5 and Mockito. So we only need to include this dependency.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```
![image](https://github.com/helenhash/spring-unittest-sonar/assets/6938931/46ee850d-edf9-4d13-80f5-c201c8550571)

https://howtodoinjava.com/spring-boot2/testing/spring-boot-mockito-junit-example/

_Starting with Spring Boot 2.4, JUnit 5’s vintage engine has been removed from spring-boot-starter-test._

## Annotations

### @SpringBootTest 

The `@SpringBootTest` annotation is useful when we need to bootstrap the entire container.

The `@SpringBootTest` annotation tells Spring Boot to look for a main configuration class (one with `@SpringBootApplication`, for instance) and use that to start a Spring application context. 
```java
@SpringBootTest(
  webEnvironment = SpringBootTest.WebEnvironment.MOCK,
  classes = Application.class)
@AutoConfigureMockMvc
@TestPropertySource(
  locations = "classpath:application-integrationtest.properties")
```
This annotation is used to load complete application context for end to end integration testing
--> Integration Tests

### @WebMvcTest
Spring Boot support to test Controller without starting Tomcat Server by annotation `@WebMvcTest`.

Ofcourse, if we do not start Tomcat, there an another method to mock =>  Mock.

### @ExtendWith

The purpose of Junit 5 extensions is to extend the behavior of test classes or methods

#### SpringExtension
"SpringExtension integrates the Spring TestContext Framework into JUnit 5's Jupiter programming model."
The SpringExtension acts as a glue between JUnit Jupiter and Spring Test
```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = YourClass.class)
```
`@ContextConfiguration` loads an ApplicationContext for Spring integration test. 

`@MockBean` is a Spring test framework annotation and used along with `@ExtendWith(SpringExtension.class)`

#### @MockBean

For example, we don't need to know or care about how the persistence layer is implemented. Bypass the call to the actual Repo

```java
@MockBean
TodoRepository todoRepository;
```

#### MockitoExtension

Allows you to use the Mockito framework to create and inject mocked objects into your JUnit 5 test classes.

#### @Mock 
 is used to declare/mock the references of the dependent beans, 
#### @InjectMocks
 is used to mock the bean for which test is being created.

https://howtodoinjava.com/mockito/mockito-mock-injectmocks/

#### When we use

- When the test requires a Spring Test Context ( to autowire a bean / use of @MockBean ) along with JUnit 5's Jupiter programming model use `@ExtendWith(SpringExtension.class)`. This will support Mockito annotations as well through TestExecutionListeners.

- When the test uses Mockito and needs JUnit 5's Jupiter programming model support use `@ExtendWith(MockitoExtension.class)`

- When you use Integration test - `@SpringBootTest` annotation- or any slice test -@xxxTest annotations- you don't need `@ExtendWith(SpringExtension.class)` annotation since mentioned annotations include it.

**Observation**: I expect that a test with `@ExtendWith(SpringExtension.class)` faster than the same test with `@SpringBootTest`

### Setup a class test

* Setup data for testing (`@BeforeAll`, `@BeforeEach`)
* Define a test case (using `@Test`)
* `Assertions`: compare the output with expectation

Some useful annotations/Class:

* `@Test`: mark as a test case
* `@BeforeAll/@AfterAll`: the annotated method should be executed before/after all the @Test
* `@BeforeEach/@AfterEach`: the annotated method should be executed before/after each @Test method
* `org.junit.jupiter.api.Assertions`

#### Controller
* 1st way: Using `@WebMvcTest` to mock (need not to start Tomcat server by using MockMvc
* 2nd way: Using `@ExtendWith(SpringExtension.class)` and `MockHttpServletRequestBuilder`

#### Service
* Using `@SpringBootTest` for end to end testing
* Using `@ExtendWith(SpringExtension.class)` and `@MockBean` for repository/dao layer
* Using `@ExtendWith(MockitoExtension.class)`, `@InjectMock` for class under test and `@Mock` for mock class

#### Repository
* Using `@DataJpaTest` - not using embedded database 

the scope of @DataJpaTest is limited to the JPA repository layer of the application. It doesn’t load the entire application context

```java
@ExtendWith(SpringExtension.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
```
`replace = AutoConfigureTestDatabase.Replace.NONE` means we are using same databasee with application.

Moreover, each test method annotated with @DataJpaTest runs within a transactional boundary. => automatically rolled back at the end of the test.

However, we can disable this transaction 

```java
@ExtendWith(SpringExtension.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Transactional(propagation = Propagation.NOT_SUPPORTED) // turn off transaction in testing.
public class ProductRepositoryTest {
}
``` 
* Using test database (ex: h2) 

By default DataJpaTest replaces your DataSource with an embedded database, so for this option, we will remove config - `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)`, but we need config h2 database 

```
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
```

For this case, the test database is separated with our application database. I prefer this option because we should not touch on real database and depend on evironment (qa, prod ...)



