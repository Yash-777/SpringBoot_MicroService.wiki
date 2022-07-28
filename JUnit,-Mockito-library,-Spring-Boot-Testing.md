#### JUnit

```java
@org.junit.jupiter.api.Test

org.junit.jupiter.api.Assertions.assertEquals
```

----

#### Mockito library <sup>Mockito [`1.9.0-rc1`](https://www.javadoc.io/doc/org.mockito/mockito-core/1.9.0-rc1/org/mockito/Mockito.html), [`2.25.1`](https://www.javadoc.io/doc/org.mockito/mockito-core/2.25.1/org/mockito/Mockito.html)</sup>

<img src="https://www.javadoc.io/static/org.mockito/mockito-core/2.25.1/org/mockito/logo.png" alt="Mockito logo" width="150px">

The Mockito library enables mock creation, verification and stubbing.

```java
@RunWith(MockitoJUnitRunner.class) /*(OR)*/ @ExtendWith(MockitoExtension.class)

@Mock
```

<details>
  <summary>verification: Once created, mock will remember all interactions. Then you can selectively verify whatever interaction you are interested in.</summary>

```java
 //Let's import Mockito statically so that the code looks clearer
 import static org.mockito.Mockito.*;
 
 //mock creation
 List mockedList = mock(List.class);

 //using mock object
 mockedList.add("one");
 mockedList.clear();

 //verification
 verify(mockedList).add("one");
 verify(mockedList).clear();
```

</details>

<details>
  <summary>stubbing</summary>
  
```java
 //You can mock concrete classes, not only interfaces
 LinkedList mockedList = mock(LinkedList.class);
 
 //stubbing
 when(mockedList.get(0)).thenReturn("first");
 when(mockedList.get(1)).thenThrow(new RuntimeException());
 
 //following prints "first"
 System.out.println(mockedList.get(0));
 
 //following throws runtime exception
 System.out.println(mockedList.get(1));
 
 //following prints "null" because get(999) was not stubbed
 System.out.println(mockedList.get(999));
  
 //Although it is possible to verify a stubbed invocation, usually it's just redundant
 //If your code cares what get(0) returns then something else breaks (often before even verify() gets executed).
 //If your code doesn't care what get(0) returns then it should not be stubbed. Not convinced? See [here](http://monkeyisland.pl/2008/04/26/asking-and-telling).
 verify(mockedList).get(0);
```

 * By default, for all methods that return value, mock returns null, an empty collection or appropriate primitive/primitive wrapper value (e.g: 0, false, ... for int/Integer, boolean/Boolean, ...).
 * Stubbing can be overridden: for example common stubbing can go to fixture setup but the test methods can override it. Please note that overridding stubbing is a potential code smell that points out too much stubbing
 * Once stubbed, the method will always return stubbed value regardless of how many times it is called.
 * Last stubbing is more important - when you stubbed the same method with the same arguments many times. Other words: the order of stubbing matters but it is only meaningful rarely, e.g. when stubbing exactly the same method calls or sometimes when argument matchers are used, etc.

</details>


-----

#### [Spring Boot Testing](https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html) <sup>[`1.5.2`](https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html), [2.7.1](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/)</sup>

#### [Testing Spring Boot Applications](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/features.html#features.testing.spring-boot-applications)

> `@SpringBootTest with webEnvironment = WebEnvironment.RANDOM_PORT` will also start the management server on a separate random port if your application uses a different port for the management server.

```java
@RunWith(SpringRunner.class) /*(OR)*/ @ExtendWith(SpringExtension.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)

@Autowired @MockBean
```
[Test Auto-configuration Annotations](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/test-auto-configuration.html#appendix.test-auto-configuration)
```java
@DataJpaTest @JdbcTest @DataMongoTest
```

If you use the spring-boot-starter-test ‘Starter’ (in the test scope), you will find the following provided libraries:

 * [JUnit](http://junit.org/) — The de-facto standard for unit testing Java applications.
 * [Spring Test](https://docs.spring.io/spring/docs/4.3.7.RELEASE/spring-framework-reference/htmlsingle/#integration-testing) & Spring Boot Test — Utilities and integration test support for Spring Boot applications.
 * [AssertJ](https://joel-costigliola.github.io/assertj/) — A fluent assertion library.
 * [Hamcrest](http://hamcrest.org/JavaHamcrest/) — A library of matcher objects (also known as constraints or predicates).
 * [Mockito](http://mockito.org/) — A Java mocking framework.
 * [JSONassert](https://github.com/skyscreamer/JSONassert) — An assertion library for JSON.
 * [JsonPath](https://github.com/jayway/JsonPath) — XPath for JSON.


