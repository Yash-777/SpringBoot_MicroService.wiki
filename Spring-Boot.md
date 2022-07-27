#### Using the [@SpringBootApplication Annotation](https://docs.spring.io/spring-boot/docs/2.2.0.M3/reference/html/single-index.html#using-boot-using-springbootapplication-annotation)

@SpringBootApplication is a convenience annotation that adds all of the following:

 1. `@Configuration`: allow to register extra beans in the context or import additional configuration classes.
     * Tags the class as a source of bean definitions for the application context.

 2. [`@EnableAutoConfiguration`](https://docs.spring.io/spring-boot/docs/2.2.0.M3/reference/html/single-index.html#using-boot-auto-configuration): Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added.
     <details>
       <summary>For example</summary>
           
      * if `spring-webmvc` is on the classpath, this annotation flags the application as a web application and activates key behaviors, such as setting up a DispatcherServlet.
      * if `HSQLDB` is on your classpath, and you have not manually configured any database connection beans, then Spring Boot auto-configures an in-memory database.

     </details>

 3. `@ComponentScan`: enable @Component scan on the package where the application is located.
     * Tells Spring to look for other components, configurations, and services in the com/example package, letting it find the controllers.

 4. `@ConfigurationPropertiesScan`: enable `@ConfigurationProperties` scan on the package where the application is located.

The main() method uses Spring Boot’s SpringApplication.run() method to launch an application. Did you notice that there was not a single line of XML? There is no web.xml file, either. This web application is 100% pure Java and you did not have to deal with configuring any plumbing or infrastructure.

<details open>
  <summary>Locating the Main Application Class</summary>
  
```java
package com.example.myapplication;

@org.springframework.boot.autoconfigure.SpringBootApplication // same as @Configuration @EnableAutoConfiguration @ComponentScan @ConfigurationPropertiesScan
public class Application {

    public static void main(String[] args) {
        org.springframework.boot.SpringApplication.run(Application.class, args);
    }

}
```

</details>

We generally recommend that you locate your main application class in a root package above other classes. The [@SpringBootApplication annotation](https://docs.spring.io/spring-boot/docs/2.2.0.M3/reference/html/single-index.html#using-boot-using-springbootapplication-annotation) is often placed on your main class, and it implicitly defines a base “search package” for certain items. For example, if you are writing a JPA application, the package of the `@SpringBootApplication` annotated class is used to search for `@Entity` items. Using a root package also allows component scan to apply only on your project.