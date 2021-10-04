# IDE

* JetBrains IntelliJ : 
the best IDE.

# Web application technologies

* Springboot : 
a framework for Java that allows us to easily make our web-app. It's easy to learn and is useful to make production grade web-app. It is widely used and has a really good documentation.

* Maven : 
We are using Maven for managing the Java project. We will use this over Gradle because all the devs have some experience in this technology.

* Tomcat :
an application server allows us to run our java webapp on a server. We use this technology because it's the most popular and fits all the needs.

# Testing

Spring Boot provides a number of utilities and annotations to help when testing your application. 

Most developers use the `spring-boot-starter-test` “Starter”.

The `spring-boot-starter-test` “Starter” (in the `test` `scope`) contains the following provided libraries:

- [JUnit 4](https://junit.org/): The de-facto standard for unit testing Java applications.
- [Spring Test](https://docs.spring.io/spring/docs/5.1.7.RELEASE/spring-framework-reference/testing.html#integration-testing) & Spring Boot Test: Utilities and integration test support for Spring Boot applications.

**Unit** and **TestNG** are the most popular testing frameworks out there.
JUnit ranked first with a presence in 62% of the projects, and TestNG was in at #20 with 6%. The [Maven repository](https://mvnrepository.com/) shows similar results with JUnit rocking the popularity charts at #1 with 42,484 uses.

In terms of differences the dependency tests are missing in JUnit, but we decided that it wasn't too relevant to our project, so we opted for the technology that best fit our **Spring boot** development environment and with more documentation, so as to have as few problems as possible in the future.

# Template Engine

As for the template engine we have chosen to use **FreeMarker**, this technology is fast and easy to use, moreover it has already been used in the past by some members of the group. In terms of performance it equals its competitors in the market (Thymeleaft, Mustache, ...) and is easily adaptable to any Maven project with a rich support for syntax highlighting in various IDEs.

The syntax of FreeMarker is clean and readable. Anyone who understands HTML can understand FreeMarker templates. For these reasons it seemed to us the most suitable for our project.

# Database

* Couchbase : 
We want to use a noSQL database and we will need a document oriented database. We chose Couchbase over Mongo DB because they are equivalent and we have more experience with this technology.

