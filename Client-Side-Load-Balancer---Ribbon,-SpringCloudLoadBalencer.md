#### Client Side Load Balancer

In the @FeignClient annotation the String value ("stores" above) is an arbitrary client name, which is used to create either a [Ribbon](https://github.com/Netflix/ribbon) load-balancer or [Spring Cloud LoadBalancer](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/reactive/ReactiveLoadBalancer.java).

 * Youtube [Introducing Load Balancer in Microservices architecture | OpenFeign | Spring Boot | Spring Cloud #4](https://www.youtube.com/watch?v=SEPmPXoCIXk&ab_channel=SeleniumExpress)

----

#### [Ribbon](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-ribbon.html)

Ribbon is a client-side load balancer that gives you a lot of control over the behavior of HTTP and TCP clients. Feign already uses Ribbon, so, if you use @FeignClient, this section also applies.


Maven: [spring-cloud-dependencies](https://mvnrepository.com/artifact/org.springframework.cloud/spring-cloud-dependencies) `Hoxton.SR12` version has  Ribbon. After that Ribbon is removed and Spring own Loadbalencer is used.
```xml
parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>2.3.1.REEASE</version>
	<relativePath/> <!-- lookup parent from repository -->
</parent>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-netflix-ribbon</artifactId>
</dependency>

<dependencyManagement>
	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-dependencies</artifactId>
			<version>Hoxton.SR12</version>
			<type>pom</type>
			<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
```

```java
@org.springframework.cloud.openfeign.FeignClient(name="githubName", url = "https://api.github.com")
@RibbonClinet(name="githubRibbonLoad")
public interface Feign_GithubClient {
	//https://api.github.com/users/Yash-777
	@RequestMapping(method = RequestMethod.GET, value = "/users/{user}", consumes = "application/json")
	GitHubUserDTO userInfo(@PathVariable("user") String user);
}
```
```properties
githubRibbonLoad.ribbon.listOfServers=http://api.github.com:80,https://api.github.com:443
```
Instead of using Ribbon(Hardcoded URL's) use Spirng cloud loadbalencer(EurekaServcieDiscovery)

----

#### Spirng cloud loadbalencer

```xml
parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>3.0.0</version>
	<relativePath/> <!-- lookup parent from repository -->
</parent>

<dependencyManagement>
	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-dependencies</artifactId>
			<version>2022.0.0-RC2</version>
			<type>pom</type>
			<scope>import</scope>
		</dependency>
	</dependencies>
</dependencyManagement>
```