## Unit test

"A unit test is a way of testing a unit - the smallest piece of code that can be logically isolated in a system."
(function, module, component)

![image](https://github.com/helenhash/spring-unittest-sonar/assets/6938931/37a5f860-c376-46c8-84e8-479ccac58842)

(Unit testing is a white box technique.)
https://www.geeksforgeeks.org/levels-of-software-testing/

### When we write UT

It is performed early in the development process before the code is integrated and tested as a whole system.

![image](https://github.com/user-attachments/assets/1b8dfb7b-5207-441d-bda8-f5274a1b2942)

### Where Unit test in CI/CD Process

![1613165004796](https://github.com/user-attachments/assets/fa1fa395-2adc-4f84-9ece-5d2e0888ac80)


### Benefit

If done correctly, unit tests can detect early flaws in code which may be more difficult to find in later testing stages.

Unit tests are automated and are run each time the code is changed to ensure that new code does not break existing functionality.

Refactor code with confidence


### Test Driven Development (TDD) (Test First Development)
"Test-driven development (TDD) is a [method of coding](https://www.geeksforgeeks.org/how-to-approach-a-coding-problem/) in which you first write a test and it fails, then write the code to pass the test of development, and clean up the code."

=> focus is on writing tests before writing the actual code for a feature.

![image](https://github.com/user-attachments/assets/45c0bd72-a364-435b-9e69-e423aafa8d02)

#### Advantage
* Increase quality of design
* Ensures that your application actually meets requirements defined for it.


### 
## JUnit

JUnit is a unit testing framework for Java programming language.

## JUnit5

https://junit.org/junit5/docs/current/user-guide/#overview-what-is-junit-5

JUnit 5 is the next generation of JUnit. The goal is to create an up-to-date foundation for developer-side testing on the JVM. 

The JUnit 5 version contains a number of exciting innovations, with the goal of supporting new features in Java 8 and above, as well as enabling many different styles of testing.

JUnit 5 requires Java 8 (or higher) at runtime.

### Module

![image](https://user-images.githubusercontent.com/6938931/230780834-1ac69502-587c-457c-b74d-f44be61a7a44.png)

**JUnit Platform**
The platform is responsible for launching testing frameworks on the JVM.

**JUnit Jupiter**
This module includes new programming and extension models for writing tests in JUnit 5.

**JUnit Vintage**
JUnit Vintage supports running tests based on JUnit 3 and JUnit 4 on the JUnit 5 platform.

![image](https://user-images.githubusercontent.com/6938931/230780906-b63c11cc-6918-4faf-b7e1-b69215c0c426.png)

### A Test Class

* Setup data for testing (@BeforeAll, @BeforeEach)
* Define a test case (using @Test)
* Assertions: compare the output with expectation

![image](https://github.com/user-attachments/assets/594abed7-9e81-4bc2-b62e-684a9a63db8e)


Some useful annotations:

`@Test`: mark as a test case

`@BeforeAll`: the annotated method should be executed before all the @Test

`@BeforeEach`: the annotated method should be executed before each @Test method

`@AfterEach`

`@AfterAll`

Assertions vs Assumptions

https://howtodoinjava.com/junit5/junit-5-assertions-examples/

https://www.geeksforgeeks.org/junit-5-assumptions/

`org.junit.jupiter.api.Assertions`

Test Parameter 

https://www.baeldung.com/parameterized-tests-junit-5

## Mockito

https://github.com/mockito/mockito

Mockito is a mocking framework, JAVA-based library that is used for effective unit testing of JAVA applications
The main purpose of using the Mockito framework is to simplify the development of a test by mocking external dependencies and use them in the test code.

### Mock

A mock object is a dummy implementation for an interface or a class. It allows to define the output of certain method calls.

@Mock is used for mock creation. - Mock dependencies for the class under test

Ex: ...

### Spy

Mockito.spy() to spy on a real object.

### Difference between Mock and Spy.

Spy: refer to real object

Mock: create mock object  

When Mockito creates a mock, it does so from the Class of a Type, not from an actual instance. The mock simply creates a bare-bones shell instance of the Class, entirely instrumented to track interactions with it.

On the other hand, the spy will wrap an existing instance. It will still behave in the same way as the normal instance; the only difference is that it will also be instrumented to track all the interactions with it.
