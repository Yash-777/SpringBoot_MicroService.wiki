
#### Data <sup>[2.7.1](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/data.html#data)</sup>

Spring Boot integrates with a number of data technologies, both SQL and NoSQL.

1. SQL Databases

     The [Spring Framework](https://spring.io/projects/spring-framework) provides extensive support for working with SQL databases, from direct JDBC access using JdbcTemplate to complete “object relational mapping” technologies such as Hibernate. [Spring Data](https://spring.io/projects/spring-data) provides an additional level of functionality: creating Repository implementations directly from interfaces and using conventions to generate queries from your method names.

 * Configure a DataSource

     Java’s `javax.sql.DataSource` interface provides a standard method of working with database connections. Traditionally, a 'DataSource' uses a URL along with some credentials to establish a database connection.

#### DataSource Configuration

DataSource configuration is controlled by external configuration properties in `spring.datasource.*`. For example, you might declare the following section in application.properties:

```properties
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=dbuser
spring.datasource.password=dbpass
```

> You should at least specify the URL by setting the `spring.datasource.url` property. Otherwise, Spring Boot tries to auto-configure an embedded database.


<details>
  <summary>DataSourceProperties</summary>
  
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

# Specific DataSourceProperties
# From this properties Datasource Bean will NOT-be auto created, we need to use @Configuration, @Bean to get Datasource
spring.h2.datasource.platform=h2
spring.h2.datasource.driver-class-name=org.h2.Driver
spring.h2.datasource.url=jdbc:h2:mem:dbUserH2;MODE=MySQL;DB_CLOSE_DELAY=-1;IGNORECASE=TRUE
spring.h2.datasource.username=sa
spring.h2.datasource.secret=

```

```java
@Configuration
//@EnableAutoConfiguration(exclude = { HibernateJpaAutoConfiguration.class })
@PropertySource("classpath:application-h2db.properties")
@ComponentScan("com.github.yash777.User.repository.h2")
public class ConfigH2DataSource {
    @Value("${spring.datasource.secret:}") private String dbPassword;
    @Bean @Profile("!test")
    @ConfigurationProperties(prefix = "spring.h2.datasource") // org.springframework.boot.context.properties
    public DataSourceProperties h2DataSourceProperties() {
        return new DataSourceProperties();
    }
    @Bean @Profile("!test")
    public DataSource h2DataSourceJDBC(@Qualifier("h2DataSourceProperties") DataSourceProperties props) {
        System.out.println("H2 Datasource Properties:"+ props.getDriverClassName());
        DriverManagerDataSource ds = new DriverManagerDataSource();
        ds.setDriverClassName(props.getDriverClassName());
        ds.setUrl(props.getUrl());
        ds.setUsername(props.getUsername());
        ds.setPassword(dbPassword); // props.getPassword()
        return ds;
    }
    @Bean @Profile("!test")
    public JdbcTemplate jdbcTemplate(@Qualifier("h2DataSourceJDBC") DataSource h2DataSource) {
        return new JdbcTemplate(h2DataSource);
    }
    @Bean @Profile("test")
    public JdbcTemplate jdbcTemplateTest(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
    
    @Bean(name = "h2NamedJdbcTemplate") @Profile("!test")
    public NamedParameterJdbcTemplate h2NamedParameterJdbcTemplate(@Qualifier("h2DataSourceJDBC") DataSource h2DataSource) {
        return new NamedParameterJdbcTemplate(h2DataSource);
    }
    @Bean(name = "h2NamedJdbcTemplate") @Profile("test")
    public NamedParameterJdbcTemplate h2TestNamedParameterJdbcTemplate(DataSource h2DataSourceJDBC) {
        return new NamedParameterJdbcTemplate(h2DataSourceJDBC);
    }
}
```

</details>

#### [Embedded Database Support](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/data.html#data.sql.datasource.embedded)

It is often convenient to develop applications by using an in-memory embedded database. Obviously, in-memory databases do not provide persistent storage. You need to populate your database when your application starts and be prepared to throw away data when your application ends.

Spring Boot can auto-configure embedded [H2](https://www.h2database.com/), [HSQL](http://hsqldb.org/), and [Derby](https://db.apache.org/derby/) databases. You need not provide any connection URLs. You need only include a build dependency to the embedded database that you want to use. If there are multiple embedded databases on the classpath, set the `spring.datasource.embedded-database-connection` configuration property to control which one is used. Setting the property to none disables auto-configuration of an embedded database.

#### Using [H2’s Web Console](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/data.html#data.sql.h2-web-console)

The [H2 database](https://www.h2database.com/) provides a [browser-based console](https://www.h2database.com/html/quickstart.html#h2_console) that Spring Boot can auto-configure for you.

```properties
### Enable H2 Console Access 
# Access application url: http://localhost:8080/h2-console/
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

**Changing the H2 Console’s Path**: By default, the console is available at `/h2-console`. You can customize the console’s path by using the `spring.h2.console.path` property.

----

#### [Connecting to a MongoDB Database](https://docs.spring.io/spring-boot/docs/2.7.1/reference/html/data.html#data.nosql.mongodb.connecting)