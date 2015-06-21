
Web Framework allows to handle application exception, so that whenever an
exception is thrown, the user is able to react upon it and decide what to do.

Though you may be thinking why not handling it from the controller itself.
The purpose of this recipe is to show a mechanism to treat any exception, from
the business logic's point of view.

Let's consider this controller:

```java
import edu.webframework.WebController;
import edu.webframework.annotations.*;

@UrlPathController(path = "/throwException")
public class ThrowExceptionController extends WebController {

    @HttpMethod(type = HttpMethodType.GET)
    public void index() throws Exception {
        throw new Exception("I never asked for this");
    }

}
```

As you can see, whenever a request is done, an exception will be thrown. 

## The Error Handler Controller

The Error Handler Controller is the web controller which the framework will
rely upon to handle a thrown exception. When a exception is thrown and catched
by the Server Dispatcher, if such controller has been defined, it will try to
redirect the request to the error handler.

As it relies on the internal redirect mechanism from the HttpResponse, this
redirection will be handled this way:

1. A `302` status code will be sent as response of the current HTTP request, with
the new URL to go (the one defined by the error handler controller).
2. The browser, will process this `302` response, thus generating a new HTTP `GET`
request to the URL.
3. The exception handling will be done in this request, and the developer is able
to manage it as he/she desires.

> `INFO` The reason behind managing exception in such manner is to avoid user
> repeating the same exception just because the person is happily hammering the
> `F5` key, for example.

## Creating an Error Handler Controller

As said before, the error handler controller is a web controller, but with some
differences. As other controllers must be annotated with `@UrlPathController`,
and extend from `WebController`. But it can fetch some attributes from the **session**:

- `ServletDispatcher.WebControllerExceptionAttr`, which stores the Exception object
captured by the servlet dispatcher.
- `ServletDispatcher.WebControllerErrorTypeAttr`, which stores an `enum` object of
type `ServletDispatcher.WebControllerError` that tells the HTTP error type.

This is an example code for an error handler:

```java
import edu.webframework.*;
import edu.webframework.annotations.*;

import javax.servlet.http.HttpSession;
import java.io.PrintWriter;
import java.io.StringWriter;

@UrlPathController(path = "/error")
public class ApplicationErrorController extends WebController {

    @HttpMethod(type = HttpMethodType.GET)
    public void handleException() throws Exception {
        HttpSession session = request.getSession();

        Object o = session.getAttribute(ServletDispatcher.WebControllerExceptionAttr);
        ServletDispatcher.WebControllerError error = (ServletDispatcher.WebControllerError) session.getAttribute(ServletDispatcher.WebControllerErrorTypeAttr);

        Exception ex = o == null ? null : (Exception) o;
        String message = "Null";
        String stackTrace = "";
        if ( ex != null ) {
            message = ex.getMessage() == null ? message : ex.getMessage();
            StringWriter sw = new StringWriter();
            PrintWriter pw = new PrintWriter(sw);
            ex.printStackTrace(pw);
            stackTrace = sw.toString();
        }

        setModel("httpStatusCode", error.getStatusCode());
        setModel("message", message);
        setModel("stackTrace", stackTrace);

        view("error");
    }

}
```

Finally, we just need to add a new context parameter to tell this class will 
handle the application exceptions.

```xml
<context-param>
    <param-name>errorhandler</param-name>
    <param-value>ApplicationErrorController</param-value>
</context-param>
```

The source code is available at [Examples/ErrorHandling](https://github.com/Mithrandir0x/webframework/tree/master/Examples/ErrorHandling).

## "Hey! Why don't you use `<error-page>` to handle application errors?"

You may ask yourself why am I not using `<error-page>` from the `web.xml` and
leave it to Tomcat to manage the thing. The answer, though I think it's not the
best, I thought it could be nicer to handle everything inside the context of
the framework.

The other answer is that I may have overlooked this solution, and reinvented
the wheel. Again.
