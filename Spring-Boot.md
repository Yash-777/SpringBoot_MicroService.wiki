#### Introducing Spring Boot <sup>[2.7.1](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/getting-started.html)</sup>

Spring Boot helps you to create `stand-alone`, `production-grade` Spring-based applications that you can run.

#### Using the [@SpringBootApplication Annotation](https://docs.spring.io/spring-boot/docs/2.2.0.M3/reference/html/single-index.html#using-boot-using-springbootapplication-annotation)

@SpringBootApplication is a convenience annotation that adds all of the following:

 1. `@Configuration`: allow to register extra beans in the context or import additional configuration classes.
     * Tags the class as a source of bean definitions for the application context.

    <details>
      <summary>Configuring Beans</summary>
      
    ```properties
    #<prefix>-<key>
    spring.datasource.driverClassName=
    spring.datasource.url=
    spring.datasource.username=
    spring.datasource.password=
    ```

    ```java
    @Configuration
    //@EnableAutoConfiguration(exclude = { HibernateJpaAutoConfiguration.class })
    @PropertySource("classpath:application-h2db.properties")
    @ComponentScan("com.github.yash777.User.repository.h2")
    public class ConfigH2DataSource {
        @Bean
        public JdbcTemplate jdbcTemplateTest(DataSource dataSource) {
            return new JdbcTemplate(dataSource);
        }
        @Bean(name = "h2NamedJdbcTemplate")
        public NamedParameterJdbcTemplate h2TestNamedParameterJdbcTemplate(DataSource h2DataSourceJDBC) {
            return new NamedParameterJdbcTemplate(h2DataSourceJDBC);
        }
    }
    ```

    </details>

 2. [`@EnableAutoConfiguration`](https://docs.spring.io/spring-boot/docs/2.2.0.M3/reference/html/single-index.html#using-boot-auto-configuration): Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added.
     <details>
       <summary>For example</summary>
           
       This annotation tells Spring Boot to “guess” how you want to configure Spring, based on the jar dependencies that you have added.
 
      * if `spring-boot-starter-web` is on the classpath, this annotation flags/assumes the application as a web application and activates key behaviors(added Tomcat and Spring MVC[DispatcherServlet]).
      * if `HSQLDB` is on your classpath, and you have not manually configured any database connection beans, then Spring Boot auto-configures an in-memory database.
      * Spring Boot can auto-configure embedded [H2](https://www.h2database.com/), [HSQL](http://hsqldb.org/), and [Derby](https://db.apache.org/derby/) databases. You need not provide any connection URLs. You need only include a build dependency to the embedded database that you want to use. If there are multiple embedded databases on the classpath, set the `spring.datasource.embedded-database-connection` configuration property to control which one is used. Setting the property to none disables auto-configuration of an embedded database.

     </details>

 3. `@ComponentScan`: enable `@Component` scan on the package where the application is located.
     * Tells Spring to look for other components, configurations, and services in the com/example package, letting it find the controllers.

 4. `@ConfigurationPropertiesScan`: enable `@ConfigurationProperties` scan on the package where the application is located.

     <details>
       <summary>@ConfigurationProperties(prefix = "spring.datasource") class DataSourceProperties</summary>
           
       To use configuration property scanning, add the `@ConfigurationPropertiesScan` annotation to your application. Typically, it is added to the main application class that is annotated with `@SpringBootApplication` but it can be added to any `@Configuration` class. By default, scanning will occur from the package of the class that declares the annotation.
       
       When the `@ConfigurationProperties` bean is registered using configuration property scanning or through `@EnableConfigurationProperties`, the bean has a conventional name: `<prefix>-<fqn>`, where `<prefix>` is the environment key prefix specified in the `@ConfigurationProperties` annotation and `<fqn>` is the fully qualified name of the bean. If the annotation does not provide any prefix, only the fully qualified name of the bean is used.

       ```properties
       #<prefix>-<key>=<val>
     # From this properties Datasource Bean will be auto created, just use @Autowired to get obj from container
     spring.datasource.driverClassName=
     spring.datasource.url=
     spring.datasource.username=
     spring.datasource.password=

     #@ConfigurationProperties(prefix = "spring.datasource") class DataSourceProperties
     #<key> now considers only key
     driverClassName=
     url=
     username=
     password=
       ```

     </details>

    <details>
      <summary>Relaxed Binding (prefix . key = my.main-project . person)</summary>
      
      #### [Relaxed Binding](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/features.html#features.external-config.typesafe-configuration-properties.relaxed-binding)
      
      Spring Boot uses some relaxed rules for binding Environment properties to @ConfigurationProperties beans, so there does not need to be an exact match between the Environment property name and the bean property name.

    ```java
    @ConfigurationProperties(prefix = "my.main-project.person")
    public class MyPersonProperties {

        private String firstName;

        public String getFirstName() {
            return this.firstName;
        }
        public void setFirstName(String firstName) {
            this.firstName = firstName;
        }
    }
    ```

    | Property | Note |
    | :-- | :-- |
    | `my.main-project.person`.`first-name` | Kebab case, which is recommended for use in .properties and .yml files. |
    | `my.main-project.person`.`firstName` | Standard camel case syntax. |
    | `my.main-project.person`.`first_name` | Underscore notation, which is an alternative format for use in .properties and .yml files. |
    | `MY_MAINPROJECT_PERSON_FIRSTNAME` | Upper case format, which is recommended when using system environment variables. |

    > The prefix value for the annotation must be in kebab case (lowercase and separated by -, such as my.main-project.person).

    ```yml
    spring
      datasource
        driver_class_name: org.h2.Driver # Underscore notation
        driver-class-name: org.h2.Driver # Kebab case
        driverClassName: org.h2.Driver   # Standard camel case syntax
    ```
    
    ```properties
    spring.h2.datasource.url= #Valid
    spring-h2.datasource.url= #Valid
    spring_h2.datasource.url= #Invalid characters: '_', Reason: Canonical names should be kebab-case ('-' separated), lowercase alpha-numeric characters and must start with a letter
    ```

    </details>

    <details>
      <summary>@ConfigurationProperties vs. @Value</summary>
      
       * [@ConfigurationProperties vs. @Value](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/features.html#features.external-config.typesafe-configuration-properties.vs-value-annotation)

         The @Value annotation is a core container feature, and it does not provide the same features as type-safe configuration properties. The following table summarizes the features that are supported by @ConfigurationProperties and @Value:

    ```java
    @PropertySource("classpath:application-h2db.properties")

    @Value("${spring.datasource.url:}") private String dbURL;
    ```

    > If you do want to use `@Value`, we recommend that you refer to property names using their canonical form (kebab-case using only lowercase letters). This will allow Spring Boot to use the same logic as it does when relaxed binding @ConfigurationProperties.
    >
    > For example, `@Value("{demo.item-price}")` will pick up `demo.item-price` and `demo.itemPrice` forms from the `application.properties` file, as well as DEMO_ITEMPRICE from the system environment. If you used `@Value("{demo.itemPrice}")` instead, `demo.item-price` and `DEMO_ITEMPRICE` would not be considered.

    </details>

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