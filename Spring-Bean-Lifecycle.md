The Spring Framework provides an easy way to create, initialize, and connect software components into practical, decoupled, easy-to-test, enterprise-ready applications.

## Dependency Injection
Every software application consists of software components that interact, collaborate, and depend on other components to successfully execute a set of tasks. The relationships between components are established during the design phase, and linking dependents with their dependencies is called dependency injection.

This software design pattern implies that dependent components delegate the dependency resolution to an external service that will take care of injecting the dependencies.

## IOC
The dependent component is not allowed to call the injector service and has very little to say when it comes to the dependencies that will be injected. This is why the behavior is also known as the “Don’t call us, we’ll call you!” principle, and it is technically known as inversion of control (IoC).

> Inversion of control is a common characteristic of frameworks that facilitate injection of dependencies. And the basic idea of the dependency injection pattern is to have a separate object that injects dependencies with the required behavior, based on an interface contract.

## Spring IOC container
The software components that Spring uses to build applications are called beans, which are POJOs that are created, assembled (dependencies are injected), initialized, and managed by the Spring IoC container and located in the Spring application context.
The order of these operations and the relationships between objects are provided to the Spring IoC container using configuration. XML prior to Spring 2.5 version.
> Spring Boot is the epitome of convention over configuration.
Spring IoC container is tasked with the responsibility of connecting beans together to build a working application and it does so by reading a configuration provided by the developer.
Injection, happens at runtime, when the application is being put together after being compiled, and this allows a lot of flexibility, because the functionality of an application can be extended by modifying an external configuration without a full recompile of the application.
Spring applications are very easy to navigate through, very easy to test and maintain.

## Core Spring modules
    spring-core : basic utility classes, interfaces, and enums that all other Spring libraries depend on.
    spring-beans:  provide the core components of the framework, including the Spring IoC container and dependency Injection features.
    spring-context: it contains components that help build and use an application context.
    spring-context-support: Provides support for integration with third-party libraries;
    spring-expressions: Provides a powerful expression language (Spring Expression Language, also known as SpEL) used for querying and manipulating objects at runtime; 