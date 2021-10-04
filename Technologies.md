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

The `spring-boot-starter-test` “Starter” contains the following provided libraries:

- **JUnit 4**: The de-facto standard for unit testing Java applications.
- **Spring Test & Spring Boot Test**: Utilities and integration test support for Spring Boot applications.

**Unit** and **TestNG** are the most popular testing frameworks out there.
JUnit ranked first with a presence in 62% of the projects, and TestNG was in at #20 with 6%. The Maven repository shows similar results with JUnit rocking the popularity charts at #1 with 42,484 uses.

In terms of differences the dependency tests are missing in JUnit, but we decided that it wasn't too relevant to our project, so we opted for the technology that best fit our **Spring boot** development environment and with more documentation, so as to have as few problems as possible in the future.

# Template Engine

As for the template engine we have chosen to use **FreeMarker**, this technology is fast and easy to use, moreover it has already been used in the past by some members of the group. In terms of performance it equals its competitors in the market (Thymeleaft, Mustache, ...) and is easily adaptable to any Maven project with a rich support for syntax highlighting in various IDEs.

The syntax of FreeMarker is clean and readable. Anyone who understands HTML can understand FreeMarker templates. For these reasons it seemed to us the most suitable for our project.

# Database

* Couchbase : 
As our project is an e-commerce website, NoSQL databases offers better data flexibility, scalability, and slightly better performance (to manage large catalogs and unstructured data like user data and images).

With a document database, data is simpler and easier to access as an entire product can be stored in a single document instead of storing across multiple tables.

We chose Couchbase as it offers great performances, reliability, availability and scalability. It's a distributed scale-anywhere database, focusing on memory-first high-performance design, distributed ACID transactions, masterless clustering and rebalancing on a distributed cloud-to-edge architecture.
All these features are essentials to an e-commerce website.
