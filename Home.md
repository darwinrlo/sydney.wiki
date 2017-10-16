# 1. Building a software project

If you are working on a software project, there are several things you'll want to do on a regular basis.

* Compile the source code, which is written in a high-level language, to a low-level language that can be executed.
* Run tests.
* Produce an artifact that you can give to a user.

These steps form the **build lifecycle**.

Typically, to perform these activities, you would want to use a tool that provides:

* A standard set of commands for performing the steps of the build lifecycle.
* A standard layout for the project directory.
* A declarative system for configuring the build lifecycle.

Having a standard set of commands and a standard directory layout makes it easier to build a project you're just getting started with. Having a declarative system for configuration makes it easier to configure and understand the build lifecycle of a project.

A tool that provides these features is called a **build tool.**

# 2. The build lifecycle in the Java ecosystem

* Java source files are compiled to .class files, which contain bytecodes that can be executed by the Java Virtual Machine.
* Unit tests are run using JUnit.
* The artifact that you would give to someone else is typically a Java Archive, or JAR for short. JARs can be configured to be executable by the Java application launcher.
* One of the build tools in the Java ecosystem is Apache Maven.

# 3. Basic Maven usage

These are several phases of Maven's build lifecycle.

* `clean` -- delete artifacts produced during the build lifecycle.
* `compile` -- compile source files into executable instructions.
* `test` -- run the tests.
* `package` -- produce artifacts you can give to other people.

To produce an artifact you might run the command:

```bash
mvn clean compile package
```

During development, in which you might only want to know if the tests pass, you might run:

```bash
mvn clean compile test
```

# 4. Libraries needed for testing

Some libraries are only needed to run tests. For example, you might use JUnit, which is a framework for writing and running unit tests, during testing, but you wouldn't include it in the final JAR that you would give to your users.

Using the ```scope``` element, you can tell Maven that a library is only needed during testing, and it will not include it in the final JAR.

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>${junit.jupiter.version}</version>
    <scope>test</scope>
</dependency>
```

# 5. Properties in the POM file

There is a section in the POM for properties, which are variables you can reference elsewhere in the POM. If the property's name is ```java.version```, you can reference it in the POM using ```${java.version}```.

In the below example, a property named ```java.version``` is defined and set to the value 1.9. It is referenced twice in the configuration for the Maven Compiler Plugin.

```xml
<properties>
    <java.version>1.9</java.version>
</properties>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.7.0</version>
            <configuration>
                <source>${java.version}</source>
                <target>${java.version}</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```

# 6. Tests

In a Maven project, tests are placed in ```src/test```. This is where the Surefire plugin, which is responsible for running tests, looks for tests.

A test takes the form of a method that is annotated using ```@Test```. The body of the method exercises functionality from the program and checks the result to see if they are as expected. JUnit provides several static methods in the ```org.junit.jupiter.api.Assertions``` class that help with writing these checks, which it calls **assertions**.

Tests are grouped together by putting them in the same class, typically referred to as a test suite. The test suite should be put into the same package as the classes it is intended to test.

The test suite and its methods do not require public access. They are typically given package visibility.

Test results are written to ```target/surefire-reports``` as both a text file and an XML file. The XML file can be transformed into an HTML file using a technology called XSLT.

# 7. Static imports

Consider a class, ```Foo```, which contains a static method, ```bar```.

```java
package lo.darwin;

public class Foo {
    public static void bar() {
        System.out.println("Hello.");
    }
}

```

A static method is not invoked on any particular instance of the class it is part of. In this example, the class ```Foo``` is imported, and ```Foo.bar``` is called.

```java
import lo.darwin.Foo;

public class Baz {
    public static void main(String[] args) {
        Foo.bar();
    }
}
```

Java gives you the ability to import static methods directly so you can call them without "qualifying" them with the class name. These are called **static imports**.

```java
import static lo.darwin.Foo.bar;

public class Baz {
    public static void main(String[] args) {
        bar();
    }
}
```