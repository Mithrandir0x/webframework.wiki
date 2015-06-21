
## What is a Web Controller?

The Web Controller is a delegated piece of execution code, implemented by a
developer that uses the Web Framework, to be called by the Servlet Dispatcher,
when it thinks it must be executed.

## Anatomy of a Web Controller

To create a Web Controller, two requirements must be met:

- The class must extend `WebController`.
- The class must be annotated with `@UrlPathController`.

This way, the class is indicating to the Web Framework that it will fulfill its
role as a HTTP request handler to be delegated upon, and will handle those
requests whose URI path matches with the one designed by the controller.

An example of a Web Controller:

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/date")
public class DateController extends WebController {
}
```

#### Extending from the Web Controller

The fact that a Web Controller must extend from `WebController` may be seen as a
bad decision, as it forces the developer to take into account the `WebController`
into the developer's business domain model.

But the reason behind this is that it allowed me to handle the Web Controller's
instantiation a bit easier, and allowed me to define several utility methods in
this base class that come handy afterwards.

#### A class per URI path

I decided to make it this way, as I thought it was simpler to think that each
class may be mapped to a unique URI path, rather than go a-la-Spring, and make
a class be mapped to multiple URI paths.

##### Shouldn't `@UrlPathController` be `@UriPathController`?

Well, nice day isn't it?

Yeah, you got me.

### Handling a HTTP method

The class methods are mapped to HTTP methods using the annotation `@HttpMethod`.
This annotation has the field `type` to indicate which HTTP method is being
mapped the method to.

Following the example, we will add a method to handle a `GET` request:

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/date")
public class DateController extends WebController {

    @HttpMethod(type = HttpMethodType.GET)
    public void getDate() {
        // ...
    }

}
```

This method will be called by the Servlet Dispatcher if the request's HTTP method
is the one from the method's annotation.

Refer to class `edu.webframework.annotations.HttpMethodType` to know which HTTP
methods are currently supported.

### Handling HTTP request parameters

You may access the request's parameters via `request.getParameter` method, and
obtain each of the objects required to process the request.

Instead, you could use the annotation `@HttpRequestParameter` to map request
parameters to arguments of the class method. Though for now, as a String is
returned by `getParameter`, all the arguments of the method must be of class
`String`.

```java
@HttpMethod(type = HttpMethodType.POST)
public void setDate(@HttpRequestParameter(name="date") String date) {
    // ...
}
```

As you can see, the servlet dispatcher will do the work for the developer, and
he/she may then focus on other business logic.

#### Handling URL parameters

Sometimes it is necessary to handle parameters that are inside the URL itself.
Web Framework allows to handle this kind of request "parameters", just like the
normal request parameters.

Let's take this controller, for example:

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/articles/{year}/{month}")
public class ArticlesController extends WebController {

    @HttpMethod(type = HttpMethodType.GET)
    public void getArticle(@HttpRequestParameter(name="year", fromUrl=true) String year, 
            HttpRequestParameter(name="month", fromUrl=true) String month) {
        // ...
    }

}
```

The argument `fromUrl` is required to indicate the servlet dispatcher where to
obtain the value from.

### Requiring Services from a WebController

A Web Controller may require to persist information sent through the HTTP
request, or access information outside the application context. To do so, it
will require a Service, which implement all necessary actions, and serve a
series of methods that will be available to the Web Controller.

A Web Controller will not instantiate a Service ever. It will be done through
the framework. 

To use a Service from a Web Controller, the Web Controller needs to create a 
**public field** of the Service's class, and must be annotated with
`@RequireService`.

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/articles/{year}/{month}")
public class ArticlesController extends WebController {

    @RequireService
    public ArticleService articleService;

    // ...

}
```

## Life cycle of the Web Controller

When a HTTP request is handled by the Servlet Dispatcher, and a controller's
path matches with the request's URI, the dispatcher will instantiate a new web
controller, setting the `HttpServletRequest` and `HttpServletResponse` objects
to the controller, and references to the services the controller may be using.

Next, the dispatcher will look for the method mapped to the HTTP method, and
try to execute it, supplying those arguments defined in the method from the
request's arguments or the URL.
