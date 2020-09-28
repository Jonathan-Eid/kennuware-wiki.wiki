### **Prerequisites**

* Install [Java 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
* Install [Maven](https://maven.apache.org/download.cgi)
* Knowledge of Spring Boot

## **Download the starter repository**

```
git clone https://github.com/code-not-found/apache-camel.git
```
### This repo contains two projects, we will be using the apache-camel-rest project however.
```
cd apache-camel/apache-camel-rest
```


## **Configuration**

### Let's take a look at some of our dependencies in our _pom.xml_

```
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-spring-boot-starter</artifactId>
      <version>${apache-camel-version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-servlet-starter</artifactId>
      <version>${apache-camel-version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-jackson-starter</artifactId>
      <version>${apache-camel-version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-swagger-java-starter</artifactId>
      <version>${apache-camel-version}</version>
    </dependency>
```

Apache provides a camel-spring-boot-starter for the core Camel framework. Each additional component requires it's own additional import

camel-servlet-starter will be used to start the REST API server

camel-swagger-java-starter will define our REST methods

camel-jackson-start will handle serialization/deserialization between JSON and POJO

### Add dependency

We will be adding Twilio integration so add the Camel component as a dependency into the _pom.xml_

```
  <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-twilio-starter</artifactId>
      <version>${apache-camel-version}</version>
  </dependency>
```

### Set properties

#### _src/main/resources/application.yml_

```
camel:
  component:
    servlet:
      mapping:
        context-path: /parts-inc/sales/api/*
```

The previous developer already configured the servlet component to define the route path for the REST API server.

We need to define configuration for our Twilio component, on the same indent level as the servlet config, add: 

```
    twilio:
      account-sid: <TWILIO SID>
      username: <TWILIO USERNAME>
      password: <TWILIO PASSWORD>
```

Your _application.yml_ file should now look like

```
camel:
  component:
    servlet:
      mapping:
        context-path: /parts-inc/sales/api/*
    twilio:
      account-sid: <TWILIO SID>
      username: <TWILIO USERNAME>
      password: <TWILIO PASSWORD>

```



