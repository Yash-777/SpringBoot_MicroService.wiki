-------------------------

2.1.2.BUILD-SNAPSHOT

This project provides Netflix OSS integrations for Spring Boot apps through autoconfiguration and binding to the Spring Environment and other Spring programming model idioms. With a few simple annotations you can quickly enable and configure the common patterns inside your application and build large distributed systems with battle-tested Netflix components. The patterns provided include **Service Discovery (Eureka)**, **Circuit Breaker (Hystrix)**, **Intelligent Routing (Zuul)** and **Client Side Load Balancing (Ribbon)**.

 * [How @Transactional works ? Transactional propagation explained ! Transaction Management](https://www.youtube.com/watch?v=IVHcWTegWyM&ab_channel=SeleniumExpress)
 * [Introducing Load Balancer in Microservices architecture | OpenFeign | Spring Boot | Spring Cloud #4](https://www.youtube.com/watch?v=SEPmPXoCIXk&ab_channel=SeleniumExpress)
 * [Java Microservices Concept Walkthrough - Service Discovery and Registration | Spring Cloud Eureka #5](https://www.youtube.com/watch?v=Mamsx7RQocU&ab_channel=SeleniumExpress)
 * [Introducing Spring Cloud EUREKA | HOW TO DISCOVER MICROSERVICES ? Service Discovery | SPRING BOOT #6](https://www.youtube.com/watch?v=1uNo1NrqsX4&ab_channel=SeleniumExpress)
 * [JAVA Microservices pattern - How EUREKA works internally ? | Service Discovery | Spring Cloud #7](https://www.youtube.com/watch?v=ZcM3e_zp6Tk&ab_channel=SeleniumExpress)
 * [This is how MICROSERVICES works in real-time ! Spring Cloud Load Balancer + Eureka in action #8](https://www.youtube.com/watch?v=uIGPX6fVDdw&ab_channel=SeleniumExpress)

------------------------------

Client Side Service Registry [Netflix Eureka, Hashicorp’s Consul, Apache Zookeeper]
Server side Service Registry [NGNIX, AWS ELB]

 * [Load balancing](https://en.wikipedia.org/wiki/Load_balancing_(computing)) : In computing, load balancing is the process of distributing a set of tasks over a set of resources (computing units), with the aim of making their overall processing more efficient. Load balancing can optimize the response time and avoid unevenly overloading some compute nodes while other compute nodes are left idle.

 * [Computer cluster](https://en.wikipedia.org/wiki/Computer_cluster) A computer cluster is a set of computers that work together so that they can be viewed as a single system. Unlike grid computers, computer clusters have each node set to perform the same task, controlled and scheduled by software.
 
 * Scale Up/Scale Down: Dynamically Add or Remove Application Instances. To avoid hardcoded URL's and provide these App_Instances available for loadBalenced use DiscoveryService.

---

> What is Eureka? <sup>**[netflixtechblog](https://netflixtechblog.com/netflix-shares-cloud-load-balancing-and-failover-tool-eureka-c10647ef95e5)**</sup>

Eureka is a REST (Representational State Transfer) based service that is primarily used in the AWS cloud for locating services for the purpose of load balancing and failover of middle-tier servers. We call this service, the Eureka Server. Eureka also comes with a Java-based client component,the Eureka Client, which makes interactions with the service much easier. **The client also has a built-in load balancer that does basic round-robin(Algorithm) load balancing.** At Netflix, a much more sophisticated load balancer wraps Eureka to provide weighted load balancing based on several factors like traffic, resource usage, error conditions etc to provide superior resiliency.

> When should I use Eureka?

You typically run in the AWS cloud and you have a host of middle tier services which you do not want to register with AWS ELB or expose traffic from outside world. You are either looking for a simple **round-robin load balancing solution** or are willing to write your own wrapper around Eureka based on your load balancing need. You do not have the need for sticky sessions and load session data from an external cache such as memcached. More importantly, if your architecture fits the model where a client based load balancer is favored, Eureka is well positioned to fit that usage.


> How does the application client and application server communicate?

The communication technology could be anything you like. Eureka helps you find the information of the services you would want to communicate with but does not impose any restrictions on the protocol or method of communication. For instance, you can use Eureka to obtain the target server address and use protocols such as thrift, http(s) or any other RPC mechanisms.

> High level architecture

![image](https://user-images.githubusercontent.com/17373064/206248725-750ef4a5-7e37-4e9a-898d-f6e966d7ef7d.png)

The architecture above depicts how Eureka is deployed at Netflix and this is how you would typically run it. There is **one Eureka [cluster](https://en.wikipedia.org/wiki/Computer_cluster) per region** which knows only about instances in its region. There is at the least one Eureka server per zone to handle zone failures.

**Services register with Eureka and then send heartbeats to renew their leases every 30 seconds.If the client cannot renew the lease for a few times, it is taken out of the server registry in about 90 seconds.** The registration information and the renewals are replicated to all the Eureka nodes in the cluster. The clients from any zone can look up the registry information (happens every 30 seconds) to locate their services (which could be in any zone) and make remote calls.


> Multiple Regions

Deploying Eureka in multiple AWS regions is a fairly straightforward task. Eureka clusters between regions do not communicate with one another.

> Custom Eureka clients

Following REST API documentation, it is easy to write own custom client. It may be useful in scenarios where one-time query is required, and overhead of bringing up the standard official client with all the dependencies is an overkill. One example might be short-lived, batch jobs.

 * [Simple ReadOnly client] (https://github.com/Netflix/eureka/wiki/Example-Custom-ReadOnly-client)

-----

#### Netflix Eureka [Service Registration and Discovery Service](https://spring.io/guides/gs/service-registration-and-discovery/)

Discovery Service [Service Discovery is one of the key tenets of a microservice-based architecture. , Eureka Service UI to view all the client-services registered with Eureka Server]
Service Registration [Entry of Eureka-cleints with their instance urls (key, values)]


> DNS Registry (Local, Cloud), OS installed apps registry, ... Phone Book Direcotry, Class Register Book 

A web service registry is like a “phone book” for web services. It enables client applications to look up and find web services. [docs.oracle.com](https://docs.oracle.com/cd/E19501-01/819-3658/gbbja/index.html)

Class Register Book - Where we maintain all the class students names with their rollno, on every class/day we will take the attendence/hertbeat to check weather they are present/available or not

Start your tomcat server. Access http://localhost:8080/eureka to verify the information there. Your server's eureka client should register itself in 30 seconds and you should see that information there. If the student is present then mask as present else absent. If the user is moved on the other class/school/anyreason then his details are redmoved from register

https://www.baeldung.com/spring-cloud-netflix-eureka
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-parent</artifactId>
            <version>Greenwich.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Eureka Client sends a heart beat in every 30sec Eureka server.<br />
Eureka server removes the instance if did not receive any heart beat for 90sec
```
lease reneval insterval seconds= set heart beat interval 30 [Client Side]
lease expiration duration in seconds= set service expiry duration 90
```

---------------


[AWS Regions and Availability Zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)


```
EurekaServer:8761
-----------------
server.port=8761
spring.application.name=discovery-service

#Indicates whether this client should fetch eureka registry information from eureka server.
eureka.client.fetch-registry=false
#Indicates how often(in seconds) to fetch the registry information from the eureka server.Default: 30
eureka.client.registry-fetch-interval-seconds=30
#Indicates whether or not this instance should register its information with eureka server for discovery by others
eureka.client.register-with-eureka=false
#The hostname if it can be determined at configuration time (otherwise it will be guessed from OS primitives).
eureka.instance.hostname=localhost
#Map of availability zone to list of fully qualified URLs to communicate with eureka server
eureka.client.service-url.dfalultZone=http://localhost:8761/eureka/



EurekaCLient:8080
-----------------
server.port=0
spring.application.name=jobs-scheduler
server.servlet.context-path=/address/api

eureka.client.serviceUrl.defaultZone=http://<peer1host>:<peer1port>/eureka,http://<peer2host>:<peer2port>/eureka
eureka.client.serviceUrl.z1=http://<peer1host>:<peer1port>/eureka

#service2.baseurl=http://localhost:8081/Service1  #Hardcoded Protocol:HOST:PORT
service2.baseurl=EurekaSerice1/Service1

# Gets the metadata name/value pairs associated with this instance. This information is sent to eureka server and can be used by other instances.
eureka.instance.metadata-map.key1=val1                 #To send required info to service which is requestion Address
eureka.instance.metadata-map.contextPath=/address/api
```

```
Service1
Employee: id, name, email, bloodgroup, address
 
Service2
Address: name, Type[parmenet,current] lane, street, pin, city state
```

```java
@Autowore org.sf...DiscoveryClient ds;
public Address geAddr() {
    ds.getInstance("address-service") : List<ServiceInstance> si // Which is not loadbalenced
    si.get(0) : ServiceInstance s
    s.getUri().toString() : addressUri
}

//@EnableEurekaCLient SBMain  // Specific to Eureka
@EnableDiscoveryCLient SBMain  // Generic Annocation for all Clinets Zookeper,Eureka,...


//@Autowired org.sf...DiscoveryClient ds;
@Autoeired LoadBalencerCLient lb;
public Address geAddr() {
    //ds.getInstance("address-service") : List<ServiceInstance> si; si.get(0) : ServiceInstance s
    lb.chose("address-service"): ServiceInstance s
    
    s.getUri().toString() : addressUri
    //eureka.instance.metadata-map.contextPath=/address/api
    s.getMetadata().get("contextPath"):addressContext
    url+addressC+"/getAddress/?name"+Yash
}
```

-----------------------------------------------

```
Developer Tools
 - Spring Boot Devtools
 - Lombook
 
Spring Cloud Discovery
 - Eureka Server
 - Eureka Discovery Clinet
 
[Eureka REST operations](https://github.com/Netflix/eureka/wiki/Eureka-REST-operations)
 GET /eureka/v2/apps/
	appshashcode=up-4 [instance:port8080, instance:port8081, instance:port8082, instance:port8083]
 GET /eureka/v2/apps/delta appshashcode=up-5 [instance:port8084] only sends updated new instance history
 PUT localhost:8761/eureka/v2/apps/appID/instanceID/status?value=OUT_OF_SERVICE
 PUT localhost:8761/eureka/v2/apps/ADDRESS-SERVICE/127.0.0.1:address-service:8080/status?value=OUT_OF_SERVICE
 DELETE localhost:8761/eureka/v2/apps/ADDRESS-SERVICE/127.0.0.1:address-service:8080/status?value=UP
```
