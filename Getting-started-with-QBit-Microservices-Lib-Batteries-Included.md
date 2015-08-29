If you are new to QBit. It might make more sense to skim the overview. We suggest reading the landing page of the [QBit Microservices Lib's wiki](https://github.com/advantageous/qbit/wiki) for a background on QBit. This will let you see the forrest while the tutorials are inspecting the trees. There is also a lot of documents linked to off of the wiki landing page as well as in the footer section of the tutorials.

## In progress...

## Getting started with QBit Microservices Lib Batteries Included Part 2
[Home](https://github.com/MammatusTech/qbit-microservices-examples/wiki) [<<Part 1](Getting-started-with-QBit-Microservice-Lib), Part 2, [Part 3 >](Getting-started-with-QBit-Microservices-Health-Checks) -- [-example code-](https://github.com/MammatusTech/qbit-microservices-examples/tree/master/hello-world) [-qbit docs-](https://github.com/advantageous/qbit/wiki)

![Mammatus Tech](http://www.mammatustech.com/_/rsrc/1242100869097/config/app/images/customLogo/customLogo.gif?revision=6)

This is part two in this tutorial series. [Part 1](Getting-started-with-QBit-Microservice-Lib)


QBit is small and wicked fast, but it comes batteries included.

QBit comes with **Service Discovery**, **Health**, **Monitoring**, **Realtime service stats**, **Async**, **Reactive Async call management**, **Job Control**, **Event Bus**, built-in. QBit is very similar to the Typed Actor model but streamlined for Microservices and using idiomatic Java constructs. 

Already, even the simple Hello World example has runtime stats support, health monitoring that can be integrated with service discovery, and more. 

To expose end points to some of these services, we merely have to create an admin end point as follows:

#### Turning on the admin end point
```java
    public static void main(final String... args) {
        final ManagedServiceBuilder managedServiceBuilder =
                ManagedServiceBuilder.managedServiceBuilder().setRootURI("/root");

        /* Start the service. */
        managedServiceBuilder.addEndpointService(new HelloWorldService())
                .getEndpointServerBuilder()
                .build().startServer();

        /* Start the admin builder which exposes health end-points and meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

        System.out.println("Servers started");


    }
```


We just turn on the admin.

#### Turning on Admin Support
```java
        /* Start the admin builder which exposes health end-points and meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

```

## Health


By default when you use the `ManagedServiceBuilder` you get a health check on the same port as your main
web service port.

#### To see health for this service:

```sh
$ curl http://localhost:8080/__health
"ok"
```

Your web service port is settable by call `setPort` on the `ManagedServiceBuilder` or by passing in
the environment variable `PORT` or `WEB_PORT`. 

The health check is not a simple endpoint that returns `"ok"` with a status 200. It in fact it will ask check to see if all `ServiceQueue` services (internal and exposed) are still running. If a `ServiceQueue` or `ServiceServerEndpoint` does not check-in with the health system the health end point will return a 500 code with the message `"fail"`. Services can also mark themselves as unhealthy, and mark themselves as healthy again if they can recover. 

`ManagedServiceBuilder` is setup so that your microservice just runs as expected in EC2, Heroku or Docker.
`ManagedServiceBuilder` makes it easy to hook up your service to Heroku health checks, Load Balancer health checks, Nagios, Consul, etc.

This is on by default with or without the admin. It can be disabled. 


Before we show the stats, let's  hit the service a few times.

#### Hitting the service a few times so we can show stats
```sh
$ wrk -t 2 -d 2s -c 1000  http://localhost:8888/root/hello/hello
Running 2s test @ http://localhost:8888/root/hello/hello
  2 threads and 1000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.18ms    7.78ms 308.89ms   99.66%
    Req/Sec    41.64k     7.89k   55.16k    57.50%
  165635 requests in 2.02s, 14.53MB read
  Socket errors: connect 0, read 250, write 0, timeout 0
Requests/sec:  82109.35
Transfer/sec:      7.20MB

```

Recall that wrk is a load testing tool.

Now let's ask the admin to show some stats.

#### Show service stats and metrics

```sh
$ curl http://localhost:8080/__stats/instance 
```

#### Show service stats and metrics
```
{
    "MetricsKV": {
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.min": 177,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.max": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.max": 25,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.mean": 3817,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.mean": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.std": 11.805083,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.min": 18,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb": 380,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.mean": 61.2,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level": 500,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.max": 12,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds": 541,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.std": 142.82857,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.std": 172.70267,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.max": 426,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.median": 38,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.min": 37,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.median": 450,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.min": 257,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.median": 21,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count": 38,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.min": 34,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.max": 38,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.median": 12,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.std": 57.022804,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.mean": 21.1,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.std": 0,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.min": 12,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.std": 0,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.mean": 212,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.median": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.min": 40,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.std": 1.5779734,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.median": 270,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.median": 34,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count": 12,
        "HelloWorldService": 1,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.min": 200,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb": 46,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.mean": 270.3,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.max": 79,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.max": 541,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb": 25,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.mean": 273.9,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb": 3817,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.median": 3817,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.std": 50.7,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.max": 700,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.mean": 12,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.used.mb.median": 63,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.daemon.count.std": 0,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.min": 3817,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.mean": 34.1,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.min": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.median": 194,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb": 426,
        "hello.world.Richards-MacBook-Pro.local.jvm.up.time.seconds.min": 0,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.free.mb.max": 380,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.std": 0.3,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count": 34,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.heap.max.mb.max": 3817,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.non.heap.used.mb.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.count": 10,
        "hello.world.Richards-MacBook-Pro.local.jvm.os.load.level.mean": 460,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.peak.count.max": 35,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.started.count.mean": 37.9,
        "hello.world.Richards-MacBook-Pro.local.jvm.mem.total.mb.median": 257,
        "hello.world.Richards-MacBook-Pro.local.jvm.thread.count.std": 0.3
    },
    "MetricsMS": {
        "HelloWorldService.callTimeSample": [
            400
        ],
        "hello.world.Richards-MacBook-Pro.local.jvm.gc.collector.ps.scavengecollection.time": [
            7,
            48
        ]
    },
    "MetricsC": {
        "HelloWorldService.startBatchCount": 10634,
        "HelloWorldService.receiveCount": 265661,
        "hello.world.Richards-MacBook-Pro.local.jvm.gc.collector.ps.scavengecollection.count": 11
    },
    "version": 1
}
```

Local stats collection is on by default if you use the `ManagedServiceBuilder`. It can be disabled.



Returns "ok" if all registered health systems are healthy.

Or if same port endpoint health is disabled then:

#### See health over admin back-end port. 

```sh
$ curl http://localhost:7777/__admin/ok
```

Returns "true" if all registered health systems are healthy.

A node is a service, service bundle, queue, or server endpoint that is being monitored.
List all service nodes or endpoints.

#### Access the service:

```sh
$ curl http://localhost:8080/root/hello/hello
```


#### To see swagger file for this service:

```sh
$ curl http://localhost:7777/__admin/meta/
```

#### Show all nodes
```sh
$ curl http://localhost:7777/__admin/all-nodes/
```

#### List healthy nodes by name:

```sh
$ curl http://localhost:7777/__admin/healthy-nodes/
```

#### List complete node information:
```sh
$ curl http://localhost:7777/__admin/load-nodes/
```