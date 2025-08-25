# Getting Started

Follow these steps to set up and run the Java project included in this repository.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)**: Version 6 or later.
- **Maven**: A build automation tool for Java projects.

## Setting Up the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/defaultusermanan/github-repo.git
   cd github-repo/java-hello-world-with-maven-master
   ```

2. Create the directory structure:
   ```bash
   mkdir -p src/main/java/hello
   ```

3. Add the Java classes:

   - `src/main/java/hello/HelloWorld.java`
     ```java
     package hello;
     public class HelloWorld {
         public static void main(String[] args) {
             Greeter greeter = new Greeter();
             System.out.println(greeter.sayHello());
         }
     }
     ```

   - `src/main/java/hello/Greeter.java`
     ```java
     package hello;
     public class Greeter {
         public String sayHello() {
             return "Hello world!";
         }
     }
     ```

4. Add the Maven project definition (`pom.xml`) at the root of the project:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
       <modelVersion>4.0.0</modelVersion>
       <groupId>org.springframework</groupId>
       <artifactId>jb-hello-world-maven</artifactId>
       <packaging>jar</packaging>
       <version>0.1.0</version>

       <build>
           <plugins>
               <plugin>
                   <groupId>org.apache.maven.plugins</groupId>
                   <artifactId>maven-shade-plugin</artifactId>
                   <version>2.1</version>
                   <executions>
                       <execution>
                           <phase>package</phase>
                           <goals>
                               <goal>shade</goal>
                           </goals>
                           <configuration>
                               <transformers>
                                   <transformer
                                       implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                       <mainClass>hello.HelloWorld</mainClass>
                                   </transformer>
                               </transformers>
                           </configuration>
                       </execution>
                   </executions>
               </plugin>
           </plugins>
       </build>
   </project>
   ```

## Building the Project

Run the following command to compile the project:
```bash
mvn compile
```

To package the project into a JAR file:
```bash
mvn package
```

## Running the Application

After building the project, you can run the application using:
```bash
java -cp target/jb-hello-world-maven-0.1.0.jar hello.HelloWorld
```

You should see the output:
```
Hello world!
```