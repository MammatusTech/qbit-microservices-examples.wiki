# Microservices Monitoring

## TBD
[Home](https://github.com/MammatusTech/qbit-microservices-examples/wiki) [<<Part 1](Getting-started-with-QBit-Microservice-Lib), [<Part 2](Getting-started-with-QBit-Microservices-Lib-Batteries-Included), Part 3 -- [-example code-](https://github.com/MammatusTech/qbit-microservices-examples/tree/master/hello-world) [-qbit docs-](https://github.com/advantageous/qbit/wiki)

![Mammatus Tech](http://www.mammatustech.com/_/rsrc/1242100869097/config/app/images/customLogo/customLogo.gif?revision=6)


There has been a lot written on the subject of [Microservices Monitoring](http://www.mammatustech.com/Home/reactive-microservices-monitoring). Monitoring is a bit of an overloaded term. There is service health monitoring, which can be done with tools like Mesosphere/Marathon, Nomad, Consul, etc. There is also KPI monitoring, which are done with tools like Grafana, Graphite, InfluxDB, StatsD, etc. Then there is also log monitoring and search with tools like the ELK stack (elastic-search, LogStash and Kibana) where you can easily trace logs down to the requests or client ID in a request header. And, then there is system monitoring (JVM, slow query logs, network traffic, etc.), with tools like SystemD, and more. You will want all of this when you are doing Microservices Development. The more insight you have into your system, the easier it will be to debug. Microservices imply async distributed development. Doing async distributed development without monitoring is like running with scissors. 

To summarize Microservices Monitoring is:
* KPI Monitoring (e.g., StatsD, Grafana, Graphite, InfluxDB, etc.)
* Health Monitoring (e.g., Consul, Nomad, Mesosphere/Marathon, Heroku, etc.)
* Log monitoring (e.g., ELK stack, Splunk, etc.)


QBit has support for ELK/Splunk by providing support for [MDC](http://rick-hightower.blogspot.com/2015/11/qbit-microservices-lib-mdc-logging.html). QBit has support for systems that can monitor health like Mesosphere/Marathon, Heroku, Consul, Nomad, etc. by having an internal health system that ***service actors*** all check in with that then gets rolled up to other systems like Mesosphere/Marathon, Heroku, Consul, Nomad, etc.

This tutorial we are going to cover KPI monitoring which is sometimes called Metrics Monitoring or Stats Monitoring. KPI stands for Key Performance Indicators. 

At the heart of the QBit KPI system is the Metrics collector. QBit uses the [Metrik interface](https://github.com/advantageous/metrik) for tracking Microservice KPIs.

#### Interface for tracking KPIs
```java
public interface MetricsCollector {

    default void increment(final String name) {
        recordCount(name, 1);
    }

    default void recordCount(String name, long count) {
    }

    default void recordLevel(String name, long level) {
    }

    default void recordTiming(String name, long duration) {
    }

}
```

