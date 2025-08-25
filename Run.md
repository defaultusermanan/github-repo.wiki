# How to Run the Project

Follow these steps to run the Java application included in this repository.

## Step 1: Build the Project

Ensure Maven is installed and run the following command to compile and package the project:
```bash
mvn package
```

This will create a JAR file in the `target` directory.

## Step 2: Run the Application

Use the `java` command to execute the application:
```bash
java -cp target/jb-hello-world-maven-0.1.0.jar hello.HelloWorld
```

## Expected Output

When the application runs successfully, you should see:
```
Hello world!
```