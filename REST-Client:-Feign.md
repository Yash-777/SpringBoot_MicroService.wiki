
Rest Clients:

#### [Consuming a RESTful Web Service](https://spring.io/guides/gs/consuming-rest/)

#### [WebClient](https://www.baeldung.com/spring-5-webclient) - webflux

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

```java
\\https://restcountries.com/v3.1/name/{name}?fullText=true
WebClient client = WebClient.builder()
  .baseUrl("https://restcountries.com")
  .defaultCookie("cookieKey", "cookieValue")
  .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE) 
  .defaultUriVariables(Collections.singletonMap("url", "https://restcountries.com"))
  .build();
  
List<Object> response = cleint.get().uri("/v3.1/name/India?fullText=true").retrieve(List.class).bodyToMono().block();
```

---

#### RestTemplate

```java
String restCountriesEndpoint = "https://restcountries.com/v3.1/name/India?fullText=true";

RestTemplate restTemplate = new RestTemplate();
ResponseEntity<String> response = restTemplate.getForEntity(endPoint, String.class);

System.out.println("Response:"+response.getBody());
```

----

Netflix Open Source Software Center <img src="https://netflix.github.io/images/Netflix-OSS-Logo.png" height="40px">

#### Differences Between Netflix [Feign and OpenFeign](https://www.baeldung.com/netflix-feign-vs-openfeign)

[Feign](https://www.baeldung.com/intro-to-feign) makes writing web service clients easier by providing annotation support that allows us to implement our clients with just interfaces.

Originally, Feign was created and released by Netflix as part of their [Netflix OSS](https://netflix.github.io/) project. Today, it is an open-source project.

> Spring Cloud Netflix Feign

Spring Cloud Netflix integrates the Netflix OSS offerings into the [Spring Cloud](https://www.baeldung.com/spring-cloud-series) ecosystem. This includes Feign, Eureka, Ribbon, and a host of other tools and utilities. However, Feign was given its own Spring Cloud Starter to allow access to just Feign.

> OpenFeign

Ultimately, Netflix decided to stop using Feign internally and ceased its development. As a result of this decision, Netflix fully transferred Feign to the open-source community under a new project named [OpenFeign](https://github.com/OpenFeign/feign).

Luckily, it continues to receive immense support from the open-source community and has seen many new features and updates.

> [**Spring Cloud OpenFeign**](https://spring.io/projects/spring-cloud-openfeign) <sup>[baeldung.com](https://www.baeldung.com/spring-cloud-openfeign)</sup>

Similar to its predecessor, Spring Cloud OpenFeign integrates the predecessor project into the Spring Cloud ecosystem.

Conveniently, this integration adds support for Spring MVC annotations and provides the same [HttpMessageConverters](https://www.baeldung.com/spring-httpmessageconverter-rest).

Let's compare the Feign implementation found in the [Spring Cloud OpenFeign](https://www.baeldung.com/spring-cloud-openfeign) to one using Spring Cloud Netflix Feign.

Dependencies `pom.xml`

```xml
<!-- Spring Cloud Openfeign 
Add Spring Openfeign starter
As Spring cloud is not part of spring boot, As it is sub-project then add the Spring-cloud-dependencies as a parent POM file under dependencyManagement -->
<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
</dependencies>

<dependencyManagement>
     <dependencies>
         <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```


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


