

-----

#### API Gateway

 * Netflix Zuul <sup>[spring-cloud-netflix multi__router_and_filter_zuul](https://cloud.spring.io/spring-cloud-netflix/multi/multi__router_and_filter_zuul.html)</sup>

Intelligent Routing (Zuul)(*DEP) - Gateway 
 Routing is an integral part of a microservice architecture. For example, / may be mapped to your web application, /api/users is mapped to the user service and /api/shop is mapped to the shop service. Zuul is a JVM-based router and server-side load balancer from Netflix.
 It handles all the requests and perform dynamic routing and deligates the requests to its external microservices. it also known as edge server  ------- Spring cloud gateway(APIGateway) non-blocking gateway (a thread is always available to process the incoming requests, these req are then processed asysnc in the background once the req is completed then the response is retured. No request are blocked in case of non-blocking


-------


 * [Hystrix](https://github.com/Netflix/Hystrix) is used to wrap calls to our origins, which allows us to shed and prioritize traffic when issues occur.

> Hystrix Circuit-Breaker and Hystrix Dashboard

------


 * [Ribbon](https://github.com/Netflix/ribbon) is our client for all outbound requests from Zuul, which provides detailed information into network performance and errors, as well as handles software load balancing for even load distribution.


-----

