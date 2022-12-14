

#### Microservice architectures

<details open>
  <summary>Microservices diagram - Dark</summary>

<img width="550px" src="https://spring.io/images/diagram-microservices-dark-4a2e5817aac093437f4f3b3a5be8be88.svg" alt="Microservices diagram">

</details>

> When setting the property **${spring.application.name}** do not prefix your app name with the reserved word `application-` to prevent issues resolving the correct property source.


----

#### Spring Boot DevTools <sup>[docs.spring.io](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html), [javatpoint](https://www.javatpoint.com/spring-boot-devtools)</sup>

Spring Boot 1.3 provides another module called Spring Boot DevTools. DevTools stands for Developer Tool. The aim of the module is to try and improve the development time while working with the Spring Boot application. Spring Boot DevTools pick up the changes and restart the application.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

The `spring-boot-devtools` module can be included in any project to provide additional development-time features.



Note: We can disable the LiveReload by setting the property `spring.devtools.livereload.enabled` to `false`.

> Developer tools are automatically disabled when running a fully packaged application. If your application is launched using `java -jar` or if it’s started using a special classloader, then it is considered a “production application”. Flagging the dependency as optional in Maven


 * LiveReload

The `spring-boot-devtools` module includes an `embedded LiveReload server` that can be used to trigger a browser refresh when a resource is changed. It is also known as auto-refresh.

If you don’t want to start the LiveReload server when your application runs you can set the `spring.devtools.livereload.enabled` property to `false`.

> You can only run one LiveReload server at a time. Before starting your application, ensure that no other LiveReload servers are running. If you start multiple applications from your IDE, only the first will have LiveReload support.

----

> Production-ready features [Health, API Info, Refresh,  monitor and manage your application]

#### Spring Boot [Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)

Spring Boot includes a number of additional features to help you monitor and manage your application when you push it to production. You can choose to manage and monitor your application by using HTTP endpoints or with JMX. `Auditing`, `health`, and `metrics gathering` can also be automatically applied to your application.

Endpoints

Actuator endpoints let you monitor and interact with your application. Spring Boot includes a number of `built-in endpoints` and `lets you add your own`. For example, the health endpoint provides basic application health information.

You can [enable or disable](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html#actuator.endpoints.enabling) each individual endpoint and [expose them (make them remotely accessible) over HTTP or JMX](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html#actuator.endpoints.exposing). An endpoint is considered to be available when it is both enabled and exposed. The built-in endpoints are auto-configured only when they are available. Most applications choose exposure over HTTP, where the ID of the endpoint and a prefix of `/actuator` is mapped to a URL. For example, by default, the health endpoint is mapped to `/actuator/health`.

Health Indicator: The state of the connected circuit breakers are also exposed in the `/health` endpoint of the calling application
For security purposes, only the /health endpoint is exposed over HTTP by default. You can use the management.endpoints.web.exposure.include property to configure the endpoints that are exposed.

```properties
# ----- Built In
#management.endpoints.web.exposure.include=*
management.endpoints.web.exposure.include=health
management.endpoints.web.exposure.include=refresh

# ===== Your Own
management.endpoints.web.exposure.include=hystrix.stream
```

ID | Description
-- | --
auditevents | Exposes audit events information for the current application. Requires an AuditEventRepository bean.
beans | Displays a complete list of all the Spring beans in your application.
caches | Exposes available caches.
configprops | Displays a collated list of all @ConfigurationProperties.
env | Exposes properties from Spring’s ConfigurableEnvironment.
health | Shows application health information.
info | Displays arbitrary application info.
loggers | Shows and modifies the configuration of loggers in the application.

-----

#### API Gateway

 * Netflix Zuul <sup>[spring-cloud-netflix multi__router_and_filter_zuul](https://cloud.spring.io/spring-cloud-netflix/multi/multi__router_and_filter_zuul.html)</sup>

Intelligent Routing (Zuul)(*DEP) - Gateway 
 Routing is an integral part of a microservice architecture. For example, / may be mapped to your web application, /api/users is mapped to the user service and /api/shop is mapped to the shop service. Zuul is a JVM-based router and server-side load balancer from Netflix.
 It handles all the requests and perform dynamic routing and deligates the requests to its external microservices. it also known as edge server  ------- Spring cloud gateway(APIGateway) non-blocking gateway (a thread is always available to process the incoming requests, these req are then processed asysnc in the background once the req is completed then the response is retured. No request are blocked in case of non-blocking


-------

> Web Application Monitoring

 * [Hystrix](https://github.com/Netflix/Hystrix) is used to wrap calls to our origins, which allows us to shed and prioritize traffic when issues occur.

> Hystrix Circuit-Breaker and Hystrix Dashboard

------


 * [Ribbon](https://github.com/Netflix/ribbon) is our client for all outbound requests from Zuul, which provides detailed information into network performance and errors, as well as handles software load balancing for even load distribution.


-----

> Log Monitoring

#### Distributed Tracing in Micoservices using [Zipkin](https://zipkin.io/), Sleuth and ELK Stack

> What is Distributed Tracing ?

One of the major challenges in microservices is the ability to debug issues and monitor them. A simple action can trigger a chain of microservice calls and it would be tedious to trace these actions across the invoked microservices. This is because each microservice runs in an environment isolated from other microservices so they don’t share resources such as databases or log files. In addition to that, we might also want to track down why a certain microservice call is taking so much time in a given business flow.

There are some helpful open-source tools that can be used for distributed tracing, when creating microservices with Spring Boot and Spring Cloud frameworks.

The Tools

 * [Spring Cloud Sleuth](https://spring.io/projects/spring-cloud-sleuth): A Spring Cloud library that lets you track the progress of subsequent microservices by adding trace and span id’s on the appropriate HTTP request headers. The library is based on the MDC (Mapped Diagnostic Context) concept, where you can easily extract values put to context and display them in the logs.

 * [Zipkin](https://zipkin.apache.org/): A Java-based distributed tracing application that helps gather timing data for every request propagated between independent services. It has a simple management console where we can find a visualization of the time statistics generated by subsequent services.

 * [ELK Stack](https://www.elastic.co/elk-stack): Three open source tools — [Elasticsearch](https://www.elastic.co/), [Logstash](https://www.elastic.co/products/logstash) and [Kibana](https://www.elastic.co/products/kibana) form the ELK stack. They are used for searching, analyzing, and visualizing log data in real-time. Elasticsearch is a search and analytics engine. Logstash is a server‑side data processing pipeline that ingests data from multiple sources simultaneously, transforms it, and then sends it to a “stash” like Elasticsearch. Kibana lets us visualize this data with charts and graphs.

> Zipkin

Zipkin is a distributed tracing system - Enable and expose `traceid, spanid` to Zipkin. As we know microservice architecture involves multiple services which interact with each other. Functionality may involve in calling multiple services. it uses sluth to generate and attach the traceid, spanid to the logs this can be used by zipkin and elk for storage and analysis

-----

Feign - API to API communication


----


swagger for API documentation

------




----

#### [Spring Cloud Config](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/)

Spring Cloud Config provides server-side and client-side support for externalized configuration in a distributed system. With the Config Server, you have a central place to manage external properties for applications across all environments. The concepts on both client and server map identically to the Spring Environment and PropertySource abstractions, so they fit very well with Spring applications but can be used with any application running in any language. As an application moves through the deployment pipeline from dev to test and into production, you can manage the configuration between those environments and be certain that applications have everything they need to run when they migrate.

 * Config Server: Central management for configuration via Git, SVN, or HashiCorp Vault. [`@EnableConfigServer`]
 * Config Client: Client that connects to a Spring Cloud Config Server to fetch the application's configuration.


#### External Git Configuration files for all the environments

`application.yml`, `appication-dev.yml`, `application-qa.yml`, `application-uat.yml`

```yml
info:
  description: Spring Cloud Samples
  url: https://github.com/spring-cloud-samples/config-repo/blob/main/application.yml
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
```

> If your application is running and their is a change in the `Git Configuration file` and you need those changes to be reflected in your application. use Actuator refresh: `http://localhost<Cloud-Server>:8888/actuator/refresh`. 


#### [Spring Cloud Config Server](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_spring_cloud_config_server)
Spring Cloud Config Server provides an HTTP resource-based API for external configuration (name-value pairs or equivalent YAML content). The server is embeddable in a Spring Boot application, by using the **`@EnableConfigServer`** annotation. Consequently, the following application is a config server:

ConfigServer.java
```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServer {
  public static void main(String[] args) {
    SpringApplication.run(ConfigServer.class, args);
  }
}
```

Like all Spring Boot applications, it runs on port 8080 by default, but you can switch it to the more conventional port 8888 in various ways.
 1. The easiest, which also sets a default configuration repository, is by launching it with **`spring.config.name=configserver`** (there is a configserver.yml in the Config Server jar).
 2. Another is to use `server.port= 8888` in `application.properties`.

Spring Cloud Config Server pulls configuration for remote clients from various sources. The following example gets configuration from a git repository (which must be provided), as shown in the following example:

application.properties
```properties
#spring.config.name=configserver
server.port= 8888
#spring.cloud.config.server.git.uri= file://${user.home}/config-repo
spring.cloud.config.server.git.uri= https://github.com/spring-cloud-samples/config-repo
```


#### [Spring Cloud Config Client](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/#_spring_cloud_config_client)

A Spring Boot application can take immediate advantage of the Spring Config Server (or other external property sources provided by the application developer). It also picks up some additional useful features related to Environment change events.

 * Spring Boot Config Data Import

Spring Boot 2.4 introduced a new way to import configuration data via the `spring.config.import` property. This is now the default way to bind to Config Server.

To optionally connect to config server set the following in application.properties:

```properties
spring.config.import=optional:configserver:
```
This will connect to the Config Server at the default location of "`http://localhost:8888`". Removing the `optional:` prefix will cause the Config Client to fail if it is unable to connect to Config Server. To change the location of Config Server either set `spring.cloud.config.uri` or add the url to the `spring.config.import` statement such as, `spring.config.import=optional:configserver:http://myhost:8888`. The location in the import property has precedence over the uri property.

> A bootstrap file (properties or yaml) is not needed for the Spring Boot Config Data method of import via `spring.config.import`.

The following configuration need to be added in all the microservices.
```yml
info:
  description: Spring Cloud Samples
  url: https://github.com/spring-cloud-samples/config-repo/blob/main/application.yml
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
      z1: http://localhost:8761/eureka/
```

```java
@Component @ConfigurationProperties(prefix="eureka.client.serviceUrl")
@lombook @Data
class Properties {
	String defaultZone, z1;
}
```

----




