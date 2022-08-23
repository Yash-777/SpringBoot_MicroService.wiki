#### Differences Between Netflix [Feign and OpenFeign](https://www.baeldung.com/netflix-feign-vs-openfeign)

[Feign](https://www.baeldung.com/intro-to-feign) makes writing web service clients easier by providing annotation support that allows us to implement our clients with just interfaces.

Originally, Feign was created and released by Netflix as part of their [Netflix OSS](https://netflix.github.io/) project. Today, it is an open-source project.

> Spring Cloud Netflix Feign

Spring Cloud Netflix integrates the Netflix OSS offerings into the [Spring Cloud](https://www.baeldung.com/spring-cloud-series) ecosystem. This includes Feign, Eureka, Ribbon, and a host of other tools and utilities. However, Feign was given its own Spring Cloud Starter to allow access to just Feign.

> OpenFeign

Ultimately, Netflix decided to stop using Feign internally and ceased its development. As a result of this decision, Netflix fully transferred Feign to the open-source community under a new project named [OpenFeign](https://github.com/OpenFeign/feign).

Luckily, it continues to receive immense support from the open-source community and has seen many new features and updates.

> Spring Cloud OpenFeign

Similar to its predecessor, Spring Cloud OpenFeign integrates the predecessor project into the Spring Cloud ecosystem.

Conveniently, this integration adds support for Spring MVC annotations and provides the same [HttpMessageConverters](https://www.baeldung.com/spring-httpmessageconverter-rest).

Let's compare the Feign implementation found in the [Spring Cloud OpenFeign](https://www.baeldung.com/spring-cloud-openfeign) to one using Spring Cloud Netflix Feign.

----

#### [Declarative REST Client: Feign](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-feign.html)

[Feign](https://github.com/Netflix/feign) is a declarative web service client. It makes writing web service clients easier. To use Feign create an interface and annotate it. It has pluggable annotation support including Feign annotations and JAX-RS annotations. Feign also supports pluggable encoders and decoders. Spring Cloud adds support for Spring MVC annotations and for using the same HttpMessageConverters used by default in Spring Web. Spring Cloud integrates Ribbon and Eureka to provide a load balanced http client when using Feign.

How to Include Feign
To include Feign in your project use the starter with group `org.springframework.cloud` and artifact id `spring-cloud-starter-openfeign`. See the [Spring Cloud Project page](https://projects.spring.io/spring-cloud/) for details on setting up your build system with the current Spring Cloud Release Train.

Example spring boot app

```java
@SpringBootApplication
@EnableFeignClients
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

}
```


URL's to Test with Fegin:

```
https://api.github.com/
https://api.github.com/repos/OpenFeign/feign/contributors
https://api.stackexchange.com/docs

```


