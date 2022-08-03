
> @MockBean cannot be used to mock the behavior of a bean that is exercised during application context refresh. By the time the test is executed, the application context refresh has completed and it is too late to configure the mocked behavior. We recommend using a @Bean method to create and configure the mock in this situation.

#### [Database Initialization](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/howto.html#howto.data-initialization)

An SQL database can be initialized in different ways depending on what your stack is. Of course, you can also do it manually, provided the database is a separate process. `It is recommended to use a single mechanism for schema generation`.

Initialize a Database Using JPA: JPA has features for DDL generation, and these can be set up to run on startup against the database. This is controlled through two external properties:

 * `spring.jpa.generate-ddl` (boolean) switches the feature on and off and is vendor independent.
 * `spring.jpa.hibernate.ddl-auto` (enum) is a Hibernate feature that controls the behavior in a more fine-grained way. This feature is described in more detail later in this guide.


#### Use [Spring Data Repositories](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/howto.html#howto.data-access.spring-data-repositories)

Spring Data can create implementations of @Repository interfaces of various flavors. Spring Boot handles all of that for you, as long as those @Repositories are included in the same package (or a sub-package) of your @EnableAutoConfiguration class.

For many applications, all you need is to put the right Spring Data dependencies on your classpath. There is a spring-boot-starter-data-jpa for JPA, spring-boot-starter-data-mongodb for Mongodb

Spring Boot tries to guess the location of your @Entity definitions, based on the @EnableAutoConfiguration it finds. To get more control, you can use the @EntityScan annotation, as shown in the following example:

```java
@Configuration(proxyBeanMethods = false)
@EnableAutoConfiguration
@EntityScan(basePackageClasses = City.class)
public class MyApplication {

    // ...

}
```

>> You need to ensure that names defined under `spring.jpa.properties.*` exactly match those expected by your JPA provider. Spring Boot will not attempt any kind of relaxed binding for these entries.

#### Configure Hibernate Naming Strategy

Hibernate uses [two different naming strategies](https://docs.jboss.org/hibernate/orm/5.4/userguide/html_single/Hibernate_User_Guide.html#naming) to map names from the object model to the corresponding database names. The fully qualified class name of the physical and the implicit strategy implementations can be configured by setting the spring.jpa.hibernate.naming.physical-strategy and spring.jpa.hibernate.naming.implicit-strategy properties, respectively. Alternatively, if ImplicitNamingStrategy or PhysicalNamingStrategy beans are available in the application context, Hibernate will be automatically configured to use them.

By default, Spring Boot configures the physical naming strategy with CamelCaseToUnderscoresNamingStrategy. Using this strategy, all dots are replaced by underscores and camel casing is replaced by underscores as well. Additionally, by default, all table names are generated in lower case. For example, a `TelephoneNumber` entity is mapped to the `telephone_number` table. If your schema requires mixed-case identifiers,

If you prefer to use **Hibernate 5’s** default instead, set the following property:

```properties
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
```

-----

#### Using Multiple EntityManagerFactories


-----

#### [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/html/index.html)


 * [Application Properties](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/html/application-properties.html#appendix.application-properties)

Various properties can be specified inside your `application.properties` file, inside your `application.yml` file

Data Properties

```

```

----

> [H2 Database Engine Cheat Sheet](h2database.com/html/cheatSheet.html)

Database, server, and application run in one JVM; an application connects

Main Features
 * Very fast database engine, Open source, Written in Java
 * Supports standard SQL, JDBC API
 * Embedded and Server mode, Clustering support

Security Features
 * User password authentication uses SHA-256 and salt
 * Small footprint (around 2.5 MB), low memory requirements
 * All database files (including script files that can be used to backup data) can be encrypted using the AES-128 encryption algorithm
 * The remote JDBC driver supports TCP/IP connections over TLS

The following connection modes are supported:
 1. Embedded mode (local connections using JDBC)
 2. Server mode (remote connections using JDBC or ODBC over TCP/IP)
 3. Mixed mode (local and remote connections at the same time)

Embedded Mode

In embedded mode, an application opens a database from within the same JVM using JDBC. This is the fastest and easiest connection mode. The disadvantage is that a database may only be open in one virtual machine (and class loader) at any time. As in all modes, both persistent and in-memory databases are supported. There is no limit on the number of database open concurrently, or on the number of open connections.


Database URL [Overview](http://www.h2database.com/html/features.html#database_url)

<html>
<body>
<!--StartFragment-->

[In-memory (private)](http://www.h2database.com/html/features.html#in_memory_databases) | jdbc:h2:mem:
-- | --
[In-memory (named)](http://www.h2database.com/html/features.html#in_memory_databases) | `jdbc:h2:mem:<databaseName>`<br/>jdbc:h2:mem:<databaseName>jdbc:h2:mem:test_mem

<!--EndFragment-->
</body>
</html>



-----

<html>
<body>
<!--StartFragment-->

Header Topic | Header Topic
-- | --
1 | 1
2 | <code type="java">public static void main</code>
3 | **ccc**
4 | ```(java) dd ```

<!--EndFragment-->
</body>
</html>


-----



