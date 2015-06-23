
Although the Web Framework is based on Spring Web Annotations, and it would be
easier to just reference [their documentation][1], there are several patterns
used in their MVC architecture that are worth talking about.

## Inversion of Control

The core design of a Servlet Dispatcher is this pattern, which allows an easier
integration and modularization of business logic, as the developer allows the
execution flow of its application to be handled by a third entity.

The basic idea behind the inversion of control is that a framework will supply
many "gaps" where code can be "filled in" to perform the business logic the
developer wants the framework to execute when it thinks it should be.

When designing the framework, taking this design pattern into account, it is
interesting to see which places are good to place the required "gaps", as it
will define how customizable will be the flow of control.

## Dependency Injection

As Inversion of Control defines the base structure from where to start designing
the framework, the Dependency Injection pattern allows us to define the way to
instantiate and invoke the business logic inside the framework's flow of control.

The idea behind this pattern is that the framework is in charge of how dependencies
are being loaded.

## Use of Java Annotation and the Reflection API

Having these two patterns in mind, the reason behind using Java Annotations is
pretty straightforward: the best place to define all the business logic of a
framework consumer element is the class itself, and not a configuration file. 
The annotations allows to describe this element that will be instantiated and
used by the framework.

The Reflection API is required to inspect these classes, know how are they
described to be put in the right place, so that in execution time, they will be
used to fill those "gaps" of execution, mentioned before.

## Articles about IoC and dependency injection

[Inversion of Control Containers and the Dependency Injection pattern][2]

[InversionOfControl][3]

[1]: http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html
[2]: http://www.martinfowler.com/articles/injection.html
[3]: http://martinfowler.com/bliki/InversionOfControl.html
