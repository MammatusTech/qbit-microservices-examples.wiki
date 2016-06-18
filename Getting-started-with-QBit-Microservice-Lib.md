If you are new to QBit. It might make more sense to skim the overview. We suggest reading the landing page of the [QBit Microservices Lib's wiki](https://github.com/advantageous/qbit/wiki) for a background on QBit. This will let you see the forrest while the tutorials are inspecting the trees. There is also a lot of documents linked to off of the wiki landing page as well as in the footer section of the tutorials.

## Getting started with QBit Microservice Lib Part 1
![Mammatus Tech](http://www.mammatustech.com/_/rsrc/1242100869097/config/app/images/customLogo/customLogo.gif?revision=6)




[Home](https://github.com/MammatusTech/qbit-microservices-examples/wiki) [< Part 1](Getting-started-with-QBit-Microservice-Lib) [Part 2 >](Getting-started-with-QBit-Microservices-Lib-Batteries-Included) [Part 3 >>](Getting-started-with-QBit-Microservices-Health-Checks) -- [-example code-](https://github.com/MammatusTech/qbit-microservices-examples/tree/master/hello-world) [-qbit docs-](https://github.com/advantageous/qbit/wiki)

QBit is a reactive programming lib for building microservices - JSON, HTTP, WebSocket, and REST. QBit uses reactive programming to build elastic REST, and WebSockets based cloud friendly, web services. QBit is SOA evolved for mobile and cloud computing. QBit is a small lightweight lib that provides support for ServiceDiscovery, Health, reactive StatService, typed events, and Java idiomatic reactive programming for Microservices.

QBit is small and wicked fast. 

![QBit is wicked fast](https://camo.githubusercontent.com/5d9e7c879fd12ab129f0e9a4d3d6334a7e4e794d/68747470733a2f2f646f63732e676f6f676c652e636f6d2f7370726561647368656574732f642f316b6433676a79797a314d79544a764e4c4a2d42433059496b7a49552d3859594c4c7278706a556c305442512f70756263686172743f6f69643d37383139353930383926666f726d61743d696d616765)

Learn gradle. 

#### Setup gradle build file
```groovy
group 'qbit-ex'
version '1.0-SNAPSHOT'

apply plugin: 'java'

apply plugin: 'application'


mainClassName = "com.mammatustech.HelloWorldService"


compileJava {
    sourceCompatibility = 1.8
}

repositories {
    mavenCentral()
    mavenLocal()
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    compile 'io.advantageous.qbit:qbit-admin:1.10.0.RELEASE'
    compile 'io.advantageous.qbit:qbit-vertx:1.10.0.RELEASE'
}

task wrapper(type: Wrapper) {
    gradleVersion = '2.14'
}

```

[Look for the latest official release here of the QBit Microservice lib.](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22io.advantageous.qbit%22)

#### Java code for hello world QBit

```java

@RequestMapping("/hello")
public class HelloWorldService {


    @RequestMapping("/hello")
    public String hello() {
        return "hello " + System.currentTimeMillis();
    }

    public static void main(final String... args) {
        final ManagedServiceBuilder managedServiceBuilder =
                managedServiceBuilder()
                        .setRootURI("/root");


        managedServiceBuilder.getContextMetaBuilder().setTitle("Hello World");


        /* Start the service. */
        managedServiceBuilder.addEndpointService(new HelloWorldService())
                .getEndpointServerBuilder()
                .build().startServer();

        /* Start the admin builder which exposes health end-points and meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

        System.out.println("Servers started");


    }

}
```

Run the app.

#### Run the app
```java
$ gradle run
```

#### Hit the app with curl

```sh
$ curl http://localhost:8080/root/hello/hello
"hello 1440742489358"
```

#### Hit the app a lot with wrk

```sh
$ $ wrk -d 5s -t 2 -c 1000 http://localhost:8080/root/hello/hello
Running 5s test @ http://localhost:8080/root/hello/hello
  2 threads and 1000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     7.61ms    3.63ms 100.14ms   94.50%
    Req/Sec    37.61k     8.21k   44.38k    90.00%
  374118 requests in 5.03s, 32.82MB read
  Socket errors: connect 0, read 913, write 2, timeout 0
Requests/sec:  74415.93
Transfer/sec:      6.53MB
```
[Find out more about wrk](https://github.com/wg/wrk).

[Find out more about QBit](https://github.com/MammatusTech/qbit-microservices-examples/wiki).

## Conclusion
You can find more information reading the tutorials and looking at the wiki. 
If you are new to QBit, please take some time to skim the [overview to QBit Microservices](https://github.com/advantageous/qbit/wiki). After you skim the overview, look into [QBit batteries included microservice lib](Getting-started-with-QBit-Microservices-Lib-Batteries-Included) to get a feel for how QBit supports the full ethos of [Microservices Architecture](http://www.mammatustech.com/java-microservices-architecture) (as it supports monitoring, health checks, service discovery, api gateways, etc.). Check out the introduction to [QBit reactive programming model](Reactor-tutorial--%7C-reactively-handling-async-calls-with-QBit-Reactive-Microservices) to get a feel for the depth of QBit and how QBit supports coordinating async callbacks. To get a real feel for what it means to be an idiomatic Java lib for microservices read about the [Event Bus](https://github.com/advantageous/qbit/wiki/%5BDetailed-Tutorial%5D-Using-QBit's-Event-Bus-System-(The-Employee-example)) and [Type event bus](https://github.com/advantageous/qbit/wiki/%5BDetailed-Tutorial%5D-Using-event-channels-and-strongly-typed-event-bus-with-QBit-(The-employee-example)). Keep in mind that QBit is pluggable and you can plug in additional event busses ([Kafka](http://kafka.apache.org/),  [Aeron](https://github.com/real-logic/Aeron), etc.) as well as plugin different protocol parsers (Thrift, Message Pack) or JSON parsers (Jackon, GSON), etc.), but still keep the same idiomatic Java programming model. This is just the start of your QBit journey. There is much to explore. 

