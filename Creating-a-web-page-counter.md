
In this little guide we will create a web application that stores and shows
the number of times a web page has been accessed. This will allows us to see
several problems that arise when designing a distributed application for the
Web, and how to solve them using Web Framework.

To follow this guide, it is required to have some knowledge about Java's
Servlet architecture, i.e. how does a Servlet or a JSP work.

## Initializing the framework

You have a clean web application based on Java, ready to be messed up. After
including this library in the classpath of the application, the `web.xml`
has to be modified to include this servlet mapping:

```xml
<servlet-mapping>
    <servlet-name>ServletDispatcher</servlet-name>
    <url-pattern>/</url-pattern>
</servlet-mapping>
<servlet>
    <servlet-name>ServletDispatcher</servlet-name>
    <servlet-class>edu.webframework.ServletDispatcher</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
```

This allows the web application to route all URL paths to the servlet dispatcher.

## Creating a controller

Next step will be creating a controller that will handle the root path of your
web application, a `CounterController`:

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/count/")
public class CounterController extends WebController {

    @HttpMethod(type = HttpMethodType.GET)
    public void index() throws Exception {
        setModel("counter", 0);
        view("index");
    }

}
```

Whenever a HTTP request is handled by the servlet dispatcher, a new instance of
the controller will be created, on which will be delegated the execution of the
request.

As you can see, we use `@UrlPathController` to connect a URL path to the controller,
and `@HttpMethod` to check which controller's method will handle a HTTP method.

If you want more information about controller design, please refer to [[The controller]]
wiki page.

## Creating the controller's view

As you can see, it relies on a view to show content. To create a view, just go
to the folder `WEB-INF` and create a new folder named `jsp`. Inside, create the
file `index.jsp`, and put the following code inside:

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
  <head>
    <title>The Counter View</title>
    <meta charset="utf-8">
  </head>
  <body>
    Counter value <code><%= request.getAttribute("counter") %></code>
  </body>
</html>
```

## Hinting the Servlet Dispatcher

After creating the controller, we have to put this controller in the list of
controllers to be handled by the servlet dispatcher. To do so, edit again the
`web.xml` and add the followings code:

```xml
<context-param>
    <param-name>webcontrollers</param-name>
    <param-value>
        CounterController
    </param-value>
</context-param>
```

## Try the thingie

Now, if you go to `/count/`, you will see something like this:

![Initial state of the counter]()

Notice that we do not take into account in which context is deployed the web app,
so it is up to you to decide where you deploy the app. If you use the examples in
the repo, the path will be `http://localhost:8080/webcounter/count`.

## Hit counting with a Service

For now we are able to show the counter, but the damn thing does not count. To
do so, we are going to implement a service, which will store the count and will
allow the controller to issue hits.

First of all, we will create a new class, `WebCounterService`:

```java
import edu.webframework.ServiceController;
import edu.webframework.annotations.*;

@Service
public class CounterService extends ServiceController {

    private int count;

    @Override
    public void initialize() {
        count = 0;
    }

    @Override
    public void shutdown() {
    }

    public int count() {
        int currentCount;

        synchronized (this) {
            currentCount = ++count;
        }

        return currentCount;
    }

}
```

**All services in Web Framework are singletons.** For more information about
service design, please refer to [[The Service]].

## Add the service to the dispatcher's context

Now, as with controllers, we have to hint the servlet dispatcher to include the
service into its context, so that it is available to be used by any controller
that needs it.

To do so, we will modify again the `web.xml` to include a new context parameter:

```xml
<context-param>
    <param-name>services</param-name>
    <param-value>
        CounterService
    </param-value>
</context-param>
```

## Make the controller require the service

Finally, before testing again our application, we have to tie the new service
with the controller.

As mentioned before, the services are singletons, and when a controller requires
a service, the Servlet Dispatcher will inject a reference of the service into the
current instance of the controller's HTTP request.

All service references have to be **public fields**, to make easier the dependency
injection, and must be annotated with `@RequireService`.

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/count/")
public class CounterController extends WebController {

    @RequireService
    public CounterService counterService;

    @HttpMethod(type = HttpMethodType.GET)
    public void index() throws Exception {
        setModel("counter", counterService.count());
        view("index");
    }

}
```

And there you have it, a nice counter. The source code is available at [Examples/WebCounter](https://github.com/Mithrandir0x/webframework/tree/master/Examples/WebCounter).
