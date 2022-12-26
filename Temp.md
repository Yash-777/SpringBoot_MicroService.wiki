Web Application Monitoring

#### Hystrix Circuit-Breaker and Hystrix Dashboard

**[Hystrix](https://github.com/Netflix/Hystrix)**: Latency and Fault Tolerance for Distributed Systems

**Hystrix Dashboard**: This is a dashboard for monitoring applications using Hystrix. It is now deprecated and no longer supported. 

> **Security:** Hystrix dashboard is not intended to be deployed on untrusted networks, or without external authentication and authorization. Specifically, hystrix-dashboard does not offer any default security protection and can perform server side requests based on user provided urls.

Spring Cloud Starter Hystrix(last impl/support 2019) (deprecated, please use spring-cloud-starter-netflix-hystrix(last impl/support 2021))

Resilience4j is a lightweight, easy-to-use fault tolerance library designed for Java8 and functional programming (latest)

---

#### Gateway

Clients make requests to Spring Cloud Gateway. If the Gateway Handler Mapping determines that a request matches a route, it is sent to the Gateway Web Handler. This handler runs the request through a filter chain that is specific to the request. The reason the filters are divided by the dotted line is that filters can run logic both before and after the proxy request is sent. All “pre” filter logic is executed. Then the proxy request is made. After the proxy request is made, the “post” filter logic is run.

#### [Zuul](https://github.com/Netflix/zuul) is a gateway service that provides dynamic routing, monitoring, resiliency, security, and more.

Zuul is built on servlet 2.5 (works with 3.x), using blocking APIs. It doesn't support any long lived connections, like websockets.

#### [Spring Cloud Gateway](https://cloud.spring.io/spring-cloud-gateway/reference/html/)
Gateway is built on Spring Framework 5, Project Reactor and Spring Boot 2 using non-blocking APIs. Websockets are supported and it's a much better developer experience since it's tightly integrated with Spring.<sup>[How is Spring Cloud Gateway different from Zuul?](https://stackoverflow.com/a/47094859/5081877)</sup>

```yml
server:
  port: 9191

spring:
  application:
    name: API-GATEWAY
  cloud:
    gateway:
      routes:
        - id: USER-SERVICE
          uri: lb://USER-SERVICE
          predicates:
            - Path=/users/**
          filters:   // fallback sevice method response given to client
            - name: CircuitBreaker
              args:
                name: USER-SERVICE
                fallbackuri: forward:/userServiceFallBack
        - id: DEPARTMENT-SERVICE
          uri: lb://DEPARTMENT-SERVICE
          predicates:
            - Path=/departments/**
          filters:
            - name: CircuitBreaker
              args:
                name: DEPARTMENT-SERVICE
                fallbackuri: forward:/departmentServiceFallBack

#configuration for actuators: EnableHystrix steam so that we can use it in HystrixDashBoard
management:  
  endpoints:
    web:
      exposure:
        include: hystrix.stream
```

```yml
spring:
  cloud:
    gateway:
      routes:
      - id: USER-SERVICE
        uri: lb://USER-SERVICE
        predicates:
        - Path=/user/**,/users/**   #Controler Path[Sub Services]
      - id: EMP-SERVICE
        uri: lb://EMP-SERVICE
        predicates:
        - Path=/emp/api/**      #Context Path

// hystrix configuration
hystrix:  
  command:
    fallbackcmd:
      execution:
        isolation:
          thread:
            timeoutInMilliseconds: 4000
```

```java
@RestController
public class FallBackMethodController {

    @GetMapping("/userServiceFallBack")
    public String userServiceFallBackMethod() {
        return "User Service is taking longer than Expected." +
                " Please try again later";
    }

    @GetMapping("/departmentServiceFallBack")
    public String departmentServiceFallBackMethod() {
        return "Department Service is taking longer than Expected." +
                " Please try again later";
    }
}
```

--------------

#### Transitive Dependency <sup>[transitive-dependency-in-dbms](https://www.scaler.com/topics/transitive-dependency-in-dbms/)</sup>

![image](https://user-images.githubusercontent.com/17373064/209571742-f7b482a1-4796-4f42-bf19-fc80dfb1aeaa.png)


 * [Spring Boot Microservices - API development with Feign Client + Eureka + Spring Cloud Loadbalancer#9](https://www.youtube.com/watch?v=FnxXp1m1TTw&ab_channel=SeleniumExpress)

------

https://www.baeldung.com/java-executor-service-tutorial

[ExecutorService](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/concurrent/ExecutorService.html) is a JDK API that simplifies running tasks in asynchronous mode. Generally speaking, ExecutorService automatically provides a pool of threads and an API for assigning tasks to it.