# IDE

[JetBrains IntelliJ](https://www.jetbrains.com/idea/)

# Web application technologies

## Springboot

A framework for Java that allows us to easily make our web-app. It's "easy" to learn and is useful to make production grade web-app. It is widely used and has a really good documentation.

## Maven

We are using Maven for managing the Java project. We will use this over Gradle because all the devs have some experience in this technology.

## Tomcat

An application server allows us to run our java webapp on a server. We use this technology because it's the most popular and fits all the needs.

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

As for the template engine we have chosen to use **Thymeleaft**, this technology is fast and easy to use, moreover it has already been used in the past by some members of the group. In terms of performance it equals its competitors in the market (FreeMarker, Mustache, ...) and is easily adaptable to any Maven project with a rich support for syntax highlighting in various IDEs. Moreover Thymeleaft comes out directly integrated with the spring boot framework thus having an extreme compatibility together.

# Database

## MongoDB 
As our project is an e-commerce website, NoSQL databases offers better data flexibility, scalability, and slightly better performance (to manage large catalogs and unstructured data like user data and images).

With a document database, data is simpler and easier to access as an entire product can be stored in a single document instead of storing across multiple tables. We chose MongoDB as it offers great performances, reliability, availability and scalability, which are all essentials to an e-commerce website.
