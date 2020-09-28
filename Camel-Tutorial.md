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
