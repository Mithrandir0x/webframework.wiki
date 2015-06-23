
## What is a Service?

A Service is an object to be shared among many web controllers, whose role is
to provide a management interface to access a resource with its own state.

A service is a unique instance per servlet dispatcher, so multiple servlet
dispatchers won't share the same service instances.

## Anatomy of a Service

Like the Web Controller, some requirements must be met in order to create a Service:

- The class must extend `ServiceController`.
- The class must be annotated with `@Service`.
- The class must not have a constructor, or if it is necessary, it must be a 
**no-argument constructor**.

This way, the class is indicating to the Web Framework that it will fulfill its
role as a Service, and it will control its initialization and destruction when
the application shuts down.

An example of a service:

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

### Extending from `ServiceController`

Although I would have gone with `ServiceController` as an interface, it is nice
to have the servlet context from a service perspective, as it allows performing
I/O operations at servlet container level, for instance.

## Requiring other services from a service

A service may require other services the same way a web controller does require
a service. To do so, it is only required to define a **public field** from the
service's class.

Although it is allowed this to do to certain degree, you must be warned of the
possible problems you may found doing so:

- It may happen that during service initialization, the required services from
a service may not be initialized yet, and calling a service method without being
initialized will result in unexpected behaviour.
- Also at service tear down, it is not recommended to make use of other services,
as they may be already teared down, and you should expect an anomalous behaviour.
- Having nested service dependencies is not recommended from an application 
design perspective, as it will make maintenance a bit harder.

## Registering the Service

To register a service to be used by the Web Framework, it has to be declared in
the `web.xml`, inside the context parameter `services`.

To add multiple services, they have to be separated by comma.

```xml
<context-param>
    <param-name>services</param-name>
    <param-value>
        CounterService,
        HelloWorldService,
        SpicyStatelessStuffService
    </param-value>
</context-param>
```

## Life cycle of the Service

When the servlet dispatcher initializes, the first thing it will do is check which
services are available, and instantiate each of them.

After instantiating the services, the servlet dispatcher will analyze each of
the services available, and inject their service dependencies. At this moment,
**the services are not initialized yet**.

Next, the servlet dispatcher will initialize each of the services.

Finally, when web controller are being initialized, it will inject in each of
them the services the web controllers require.

As the current implementation is quite sloppy, to make things a bit easier, the
order of the service intstantiation, and initialization will be the same as the
one indicated in the context parameter `services`. This way, it is easier to
solve dependancy problems arisen by the service's initialization.
