What are MicroServices?
Over the past decade, most applications were deployed using monolithic architecture design principles. This means in an application all modules, libraries, and inter-dependencies that exist in a single code base is deployed and, importantly, scaled as a single unit.



This architecture concept created a significant impediment in the emerging IoT world. For ex: If a small piece of the application needs a change, the whole application has to be compiled, tested and deployed again. This means that all parts of the application have to undergo the software development process even though most of the modules don’t experience any changes. This comes at big costs taking manpower, time and IT resources and in most cases lead to delays. In addition, a monolith makes it difficult to ensure:


#### [Spring Initializr](https://start.spring.io/)
Initializr generates spring boot project with just what you need to start quickly!


Project: Maven Project
Language: Java
Packaging: Jar
Java: 8

Project Metadata:
| Meta-Element | Value |
| :-- | :-- |
| Group | `com.github.yash777` |
| Artifact/Name | `User-Service` |
| Description | |
| Package name | `com.github.yash777.user` |

Dependencies:

 * Spring Web WEB: Build web, including RESTful, applications using Spring MVC. Uses Apache Tomcat as the default embedded container.
 * Spring Boot DevTools DEVELOPER TOOLS: Provides fast application restarts, LiveReload, and configurations for enhanced development experience.
 * Spring Data JPA SQL: Persist data in SQL stores with Java Persistence API using Spring Data and Hibernate.
 * Lombok DEVELOPER TOOLS: Java annotation library which helps to reduce boilerplate code.
 * H2 Database SQL: Provides a fast in-memory database that supports JDBC API and R2DBC access, with a small (2mb) footprint. Supports embedded and server modes as well as a browser based console application.
 
`http://localhost:8080/`

- Create Entity
- Repository
- Service


C:\Users\yash\.m2\repository\org\apache\maven\plugins
 
 
> [Failure to transfer](https://stackoverflow.com/a/33762105/5081877) org.sonatype.sisu:sisu-parent:pom:1.4.2 from https://repo.maven.apache.org/maven2 was cached in the local repository, resolution will not be reattempted until the update interval of central has elapsed or updates are forced. Original error: Could not transfer artifact org.sonatype.sisu:sisu-parent:pom:1.4.2 from/to central (https://repo.maven.apache.org/maven2): The operation was cancelled.

Right Click on your project: Run (As) -> Maven clean
Right Click on your project: Run (As) -> Maven install