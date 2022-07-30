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