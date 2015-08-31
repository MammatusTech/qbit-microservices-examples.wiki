If you are new to QBit. It might make more sense to skim the overview. We suggest reading the landing page of the [QBit Microservices Lib's wiki](https://github.com/advantageous/qbit/wiki) for a background on QBit. This will let you see the forrest while the tutorials are inspecting the trees. There is also a lot of documents linked to off of the wiki landing page as well as in the footer section of the tutorials.


##In Progress

## QBit Microservices Java Lib RESTful - Part 3
[Home](https://github.com/MammatusTech/qbit-microservices-examples/wiki) [<<Part 1](Getting-started-with-QBit-Microservice-Lib), [<Part 2](Getting-started-with-QBit-Microservices-Lib-Batteries-Included), Part 4 -- [-example code-](https://github.com/MammatusTech/qbit-microservices-examples/tree/master/hello-world) [-qbit docs-](https://github.com/advantageous/qbit/wiki)

![Mammatus Tech](http://www.mammatustech.com/_/rsrc/1242100869097/config/app/images/customLogo/customLogo.gif?revision=6)

QBit provides three way to remotely talk to microservices, WebSocket, HTTP REST and the QBit event bus.
(Communication is also pluggable so it is easy to send QBit calls or events over a message bus, or other means.)

This tutorial is going to focus on QBit and its REST support. 
Here is an example program that we are going to examine.

#### REST API for Microservices
```java
package com.mammatustech.todo;

import io.advantageous.qbit.annotation.RequestMapping;
import io.advantageous.qbit.annotation.RequestMethod;
import io.advantageous.qbit.annotation.RequestParam;

import java.util.*;

@RequestMapping(value = "/todo-service", description = "Todo service")
public class TodoService {


    private final Map<String, Todo> todoMap = new TreeMap<>();


    @RequestMapping(value = "/todo", method = RequestMethod.POST,
            description = "add a todo item to the list", summary = "adds todo",
            returnDescription = "returns true if successful")
    public boolean add(final Todo todo) {

        todoMap.put(todo.getId(), todo);
        return true;
    }



    @RequestMapping(value = "/todo", method = RequestMethod.DELETE,
            description = "Deletes an item by id",  summary = "delete a todo item")
    public void remove(@RequestParam(value = "id", description = "id of Todo item to delete")
                           final String id) {

        todoMap.remove(id);
    }



    @RequestMapping(value = "/todo", method = RequestMethod.GET,
            description = "List all items in the system",  summary = "list items",
            returnDescription = "return list of all items in system")
    public List<Todo> list() {
        return new ArrayList<>(todoMap.values());
    }

}

```

Let's start with the `addTodo method`.

#### Add TODO
```java

    @RequestMapping(value = "/todo", method = RequestMethod.POST,
            description = "add a todo item to the list", summary = "adds todo",
            returnDescription = "returns true if successful")
    public boolean add(final Todo todo) {

        todoMap.put(todo.getId(), todo);
        return true;
    }

```

The `RequestMapping` is inspired from [Spring MVC's REST support](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html). In fact, if you use Spring's annotation, QBit can use it as is. 

#### `RequestMapping` annotation
```java

package io.advantageous.qbit.annotation;
...
/**
 * Used to map Service method to URIs in an HTTP like protocol.
 * @author Rick Hightower
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(value = {ElementType.METHOD, ElementType.TYPE})
public @interface RequestMapping {


    /**
     * Primary mapping expressed by this annotation.
     * For HTTP, this would be the URI. Or part of the URI after the parent URI context
     * be it ServletApp Context or some other parent context.
     *
     * @return a request mapping, URIs really
     */
    String[] value() default {};

    /**
     * HTTP request methods must be:
     * GET, or POST or WebSocket.
     *
     * @return or RequestMethods that are supported by this end point
     */
    RequestMethod[] method() default {RequestMethod.GET};

    /**
     * Used to document endpoint
     * @return description
     */
    String description() default "no description";


    /**
     * Used to document endpoint
     * @return description
     */
    String returnDescription() default "no return description";

    /**
     * Used to document endpoint
     * @return summary
     */
    String summary() default "no summary";
}
```

Both Boon and QBit have the same philosophy on annotations. You don't have to use our annotations.
You can create your own and as long as the class name and attributes match, we can use the annotations that you provide. This way if you decide to switch away from Boon or QBit, it is easier and you can keep your annotations. 

QBit added `description`, `summary` and `returnDescription` attributes to our `RequestMapping` annotation.
QBit does this to capture the meta-data and expose it for API-Gateway style client generation and documentation using tools like [Swagger](http://swagger.io/). QBit is not tied to Swagger. It has its own service meta-data format, but QBit converts its service meta-data to [Swagger format](https://github.com/swagger-api/swagger-spec/blob/master/versions/2.0.md) to get access to the wealth of Swagger tools and clients. Swagger, and tools like Swagger, makes documenting your API easy and accessible. QBit fully embraces generating service meta-data and Swagger because it embraces the concepts behind building [Microserivce API Gateways](http://microservices.io/patterns/apigateway.html), which is essential part of [Microservices Architecture](http://www.mammatustech.com/java-microservices-architecture) to support [web and mobile Microservices](http://www.mammatustech.com/Home/microservices-news/mobile-applications-the-biggest-driver-for-microservices-architecture).

The add method specifies the HTTP method as POST, and the URI is mapped to `"/todo"`

#### Add TODO
```java

    @RequestMapping(value = "/todo", method = RequestMethod.POST, ...)
    public boolean add(final Todo todo) {

        todoMap.put(todo.getId(), todo);
        return true;
    }

```

You can specify the HTTP methods `POST`, `GET`, `DELETE`, `PUT`, etc. Generally speaking you use `GET` to read, `POST` to create new, `PUT` to update or add to a list, and `DELETE` to destroy, delete or remove. It is a bad idea to use a GET to modify something (just in case a tool crawls your web service). 


The next method is a DELETE operation which removes a Todo item.



#### Remove TODO
```java
    @RequestMapping(value = "/todo", method = RequestMethod.DELETE ...)
    public void remove(@RequestParam(value = "id", description = "id of Todo item to delete")
                           final String id) {

        todoMap.remove(id);
    }

```


Notice that the `remove` method also takes an `id` of the Todo item, which we want to remove from the map.
The `@RequestParam` is also modeled after the one from Spring MVC as that is the one that most people are familiar with. It just pulls the `id` from a request parameter.

Notice that the method returns `void`. Whenever you provide a method that provides a `void`, it does not wait for the method to return to send a [HTTP response code `202` Accepted](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html). If you want the service to capture any exceptions that might occur and send the exception message, then return anything but `void` from a method call. Returning `void` means fire and forget which is very fast, but does not have a way to notify the client of errors. 

Let's show an example that would report errors. 

#### Remove TODO with error handling and a return
```java

    @RequestMapping(value = "/todo", method = RequestMethod.DELETE)
    public boolean remove(final @RequestParam("id") String id) {

        Todo remove = todoMap.remove(id);
        return remove!=null;

    }
```

If this operation for any reason throws an exception, then the client with get the exception message and an [HTTP response code of 500 Internal Server Error](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html).

Briefly, as you know you might have to call a downstream service to save the actual Todo item in Cassandra or a relational database. In this case, you would use a `Callback` as follows:

#### Callback version of remove
```java

    @RequestMapping(value = "/todo", method = RequestMethod.DELETE)
    public void remove(final Callback<Boolean> callback, 
                       final @RequestParam("id") String id) {

        Todo remove = todoMap.remove(id);
        callback.accept(remove!=null);

    }

```

A `Callback` allows you to response async to a request so that the method call does not block the IO threads. We will cover callbacks more later in the tutorial series. 

**Side Note**: To learn more about `Callback`s go to the QBit wiki and search for `Callback` in the Pages sidebar, to see some Cassandra async examples and SOLR examples of `Callback`s go to [reactively handling async callbacks with QBit Reactive Microservices](https://github.com/MammatusTech/qbit-microservices-examples/wiki/Reactor-tutorial--%7C-reactively-handling-async-calls-with-QBit-Reactive-Microservices).



Lastly in this example we have list todos.

#### List Todos
```java

    @RequestMapping(value = "/todo", method = RequestMethod.GET ... )
    public List<Todo> list() {
        return new ArrayList<>(todoMap.values());
    }

```

Since the `list` method is not modifying the Todo items but merely returning them, then we can return the entire list. 


## Using Callbacks

In general you use a Callback to handle multiple downstream services that may be doing additional processing or IO but in seperate services and then in a non-blocking way return the result to the original client. 

This service could be rewritten using `Callback`s as follows:



#### REST API with callback for Microservices

```java
package com.mammatustech.todo;

import io.advantageous.qbit.annotation.RequestMapping;
import io.advantageous.qbit.annotation.RequestMethod;
import io.advantageous.qbit.annotation.RequestParam;
import io.advantageous.qbit.reactive.Callback;

import java.util.*;


@RequestMapping("/todo-service")
public class TodoService {


    private final Map<String, Todo> todoMap = new TreeMap<>();


    @RequestMapping(value = "/todo", method = RequestMethod.POST)
    public void add(final Callback<Boolean> callback, final Todo todo) {
        todoMap.put(todo.getId(), todo);
        callback.accept(true);
    }


    @RequestMapping(value = "/todo", method = RequestMethod.DELETE)
    public void remove(final Callback<Boolean> callback, 
                       final @RequestParam("id") String id) {

        Todo remove = todoMap.remove(id);
        callback.accept(remove!=null);

    }

    @RequestMapping(value = "/todo", method = RequestMethod.GET)
    public void list(final Callback<ArrayList<Todo>> callback) {
        callback.accept(new ArrayList<>(todoMap.values()));
    }


}

```

Again callbacks would make more sense if we were talking to a downstream service that did additional IO as follows:

#### Callback
```java


    @RequestMapping(value = "/todo", method = RequestMethod.POST)
    public void add(final Callback<Boolean> callback, final Todo todo) {
        todoMap.put(todo.getId(), todo);
        todoRepo.add(callback, todo);
    }
```

Of course there are a lot more details to cover then this and we will cover them in due course. 

**Remember*: To learn more about `Callback`s go to the QBit wiki and search for `Callback` in the Pages sidebar, to see some Cassandra async examples and SOLR examples of `Callback`s go to [reactively handling async callbacks with QBit Reactive Microservices](https://github.com/MammatusTech/qbit-microservices-examples/wiki/Reactor-tutorial--%7C-reactively-handling-async-calls-with-QBit-Reactive-Microservices). Or just continue reading this tutorial series. 


## TODO Info how to run the example
