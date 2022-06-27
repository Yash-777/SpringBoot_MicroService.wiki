


#### Lombok Serialize and Deserialize [`@Builder`](https://projectlombok.org/features/Builder) Class


#### Download Lombook from the [site](https://projectlombok.org/download).

1. Double-click `lombok.jar`. This starts the eclipse installer which will find eclipse (and eclipse variants as listed above), and offers to install lombok into these eclipse installations. The same tool can also uninstall lombok:

![](https://projectlombok.org/img/lombok-installer.png)

2. IDE's Configuration settings file. `plugin installer`

| Installer File | Add Option |
| :-- | :-- |
| `<STS Home Direcotry>\SpringToolSuite4.ini` | `-javaagent:<jar-path-here>/lombok.jar` |
| `C:\Softwares\eclipse\eclipse.ini` | `-javaagent:C:/Softwares/lombok.jar` |


> After modifying ini file, You need to actually quit Eclipse and start it again; the regular restart is not good enough.

You can check if your eclipse installation is lombok-enabled in eclipse's about dialog. The lombok version will be listed at the end of the copyright text: `Lombok v1.18.24 "Envious Ferret" is installed. https://projectlombok.org/`

![](https://projectlombok.org/img/eclipse-about.png)

-----

```xml
<dependency>
  <groupId>org.projectlombok</groupId>
  <artifactId>lombok</artifactId>
  <version>1.18.24 </version>
  <scope>provided</scope>
</dependency>
```

`@Singular` annotation, lombok will treat that builder node as a collection, and it generates 2 'adder' methods instead of a 'setter' method.
 1. One which adds a single element to the collection, and 
 2. one which adds all elements of another collection to the collection.

<details open>
  <summary>With Lombok</summary>
  
```java
import java.util.Set;
import lombok.Builder;
import lombok.Data;
import lombok.Singular;

@Builder
@Data
public class Person {
  private String name;
  private int age;
  private String city;
  @Singular private Set<String> jobs;
}
```

</details>

<details>
  <summary>Vanilla Java</summary>

```java
import java.util.Set;

public class Person {
  private String name;
  private int age;
  private String city;
  private Set<String> jobs;
  
  Person(String name, int age, String city, Set<String> jobs) {
    this.name = name;
    this.age = age;
    this.city = city;
    this.jobs = jobs;
  }
  
  public static PersonBuilder builder() {
    return new PersonBuilder();
  }
  
  public static class PersonBuilder {
    private String name;
    private int age;
    private String city;
    private java.util.ArrayList<String> jobs;
    
    PersonBuilder() { }
    
    public PersonBuilder name(String name) {
      this.name = name;
      return this;
    }
    
    public PersonBuilder age(int age) {
      this.age = age;
      return this;
    }
    
    public PersonBuilder city(String city) {
      this.city = city;
      return this;
    }
    
    public PersonBuilder job(String job) {
      if (this.jobs == null) {
        this.jobs = new java.util.ArrayList<String>();
      }
      
      this.jobs.add(job);
      return this;
    }
    
    public PersonBuilder jobs(Collection<? extends String> jobs) {
      if (this.jobs == null) {
        this.jobs = new java.util.ArrayList<String>();
      }

      this.jobs.addAll(jobs);
      return this;
    }
    
    public PersonBuilder clearOccupations() {
      if (this.jobs != null) {
        this.jobs.clear();
      }
      
      return this;
    }

    public Person build() {
      // complicated switch statement to produce a compact properly sized immutable set omitted.
      Set<String> jobs = ...;
      return new Person(name, age, city, jobs);
    }
    
    @java.lang.Override
    public String toString() {
      return "Person.PersonBuilder(name = " + this.name + ", age = " + this.age + ", city = " + this.city + ", jobs = " + this.jobs + ")";
    }
  }
}
```

</details>

#### [Serializing @Builder Class](https://howtodoinjava.com/lombok/lombok-builder-read-write-json/)

The serialization process is very simple and we do not do anything extra. It works out of the box.

use Google GSON library to serialize Java Objects into their JSON string and to deserialize a JSON string to an equivalent Java object. GSON provides simple toJson() and fromJson() methods to convert Java objects to JSON and vice-versa.

```xml
<dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
    <version>2.8.9</version>
</dependency>
```

<details>
  <summary>Gson Serializing, Deserializing</summary>
  
```java
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;

public class PersonTest {
    public static void main(String[] args) {
        Gson gson = new GsonBuilder()
                .setPrettyPrinting()
                .create();
        // Use @Data annotation before the Person class which need to Serialize
        // Serialization in the context of Gson means converting a Java object to its JSON representation.
        Person personObjToJson = Person.builder()
                .name("Yashwanth")
                .age(30)
                .city("Hyderabad")
                .job("Software Developer")
                .job("Freelancer")
                .build();
        String gsonJson = gson.toJson(personObjToJson);
        System.out.println("Serialization: "+ gsonJson);
        
        // Deserialization in the context of Gson means converting a JSON string to an equivalent Java object.
        String jsonString = """
            {
              "name": "Yashwanth",
              "age": 30,
              "city": "Hyderabad",
              "jobs": [
                "Software Developer",
                "Freelancer"
              ]
            }
             """;
        Person jsonToPersonObject = gson.fromJson(jsonString, Person.class);
        System.out.println("Deserialization: "+ jsonToPersonObject.toString() );
    }
}
```

</details>




