Learn gradle. 

```groovy

group 'qbit-ex'
version '1.0-SNAPSHOT'

apply plugin: 'java'


compileJava {
    sourceCompatibility = 1.8
}

repositories {
    mavenCentral()
    mavenLocal()
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    compile group: 'io.advantageous.qbit', name: 'qbit-admin', version: 'VERSION'
    compile group: 'io.advantageous.qbit', name: 'qbit-vertx', version: 'VERSION'

}
```

[Look for the latest official release here of the QBit Microservice lib.](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22io.advantageous.qbit%22)

