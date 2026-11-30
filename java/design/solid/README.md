# SOLID principles: Order Checkout

A series that teaches the five **SOLID** principles of object-oriented design in Java, by refactoring one small order checkout, guide by guide:

- **S**ingle responsibility
- **O**pen/closed
- **L**iskov substitution
- **I**nterface segregation
- **D**ependency inversion

It finishes with a sixth guide on when applying them goes too far.

Most explanations of SOLID use shapes, animals and one-line definitions. You remember the acronym, but you can't tell when your own code breaks a principle. This series works the other way round. Each guide starts from working code and a reasonable change request. You make the change the obvious way, see what goes wrong, and only then learn the principle that fixes it.

---

## What you'll build

An **order checkout** for a small online tea shop. It works out an order's total, applies a discount code, takes payment, saves the order and emails the customer. In guide 01 it's one 68-line method. By the end, it's a set of small classes you can change, extend and test one at a time:

```
  guide 01   one method doing everything ──▶ six classes, one reason to change each
             a characterisation test that catches any change in behaviour

  guide 02   a discount if/else that grows with every offer ──▶ one class per discount

  guide 03   a gift card that breaks refunds ──▶ payment types you can swap safely

  guide 04   one payment interface with methods nobody needs all of ──▶ small role interfaces

  guide 05   a service that builds its own file store ──▶ one you can test without touching a file

  guide 06   all of the above, overdone ──▶ knowing when to stop, and sealed types
```

The checkout prints the same receipt through every refactor. It changes only when a guide's change request adds something new.

---

## Versions

| Thing | Version | Notes |
| --- | --- | --- |
| Java | **25** (LTS) | Any OpenJDK 25 build. [Eclipse Temurin](https://adoptium.net/temurin/releases/?version=25) is a good free choice |
| Maven | **3.9** or later | Builds the project, runs the tests and runs `Main` |
| JUnit | **6.0.3** | Tests. The `org.junit.jupiter` API is the same one JUnit 5 uses |
| Mockito | **5.23.0** | Stand-in objects for tests, from guide 05 |
| IDE | None needed | Any editor works. IntelliJ IDEA and VS Code both open a Maven project directly |

Nothing in the series needs `--enable-preview`. Every feature it uses is final in Java 25.

---

## What you need to know already

This series assumes you're comfortable with everyday Java:

- **Classes, objects and interfaces**, including how a class implements an interface.
- **Inheritance and abstract classes:** `extends`, `abstract`, overriding a method.
- **Polymorphism:** calling a method through an interface and getting the implementing class's version.
- **Collections and loops:** `List`, `Map`, the enhanced `for` loop.
- **Exceptions:** `try`/`catch`, and checked versus unchecked.
- **Records and enums.**
- **Lambda syntax**, such as `x -> x * 2`. Guide 02 uses one lambda, and nothing depends on it.

You **don't** need to know any design principles, design patterns, JUnit or Mockito. The series shows you the JUnit and Mockito it uses as it goes. You don't need any other series in this repository either.

---

## Before you start

### 1. Install JDK 25

You need the **JDK** (Java Development Kit), not just a Java runtime.

Any OpenJDK 25 build works. [Eclipse Temurin](https://adoptium.net/temurin/releases/?version=25) is a good free choice: pick your operating system and download the **JDK** installer. On Windows, the installer offers to **Add to PATH** and **Set JAVA_HOME**. Turn both on.

### 2. Install Maven

- **Windows:** download the binary zip from [maven.apache.org](https://maven.apache.org/download.cgi), unzip it somewhere permanent, and add its `bin` folder to your `PATH`.
- **macOS:** `brew install maven`.
- **Linux:** your package manager, for example `sudo apt install maven`.

### 3. Check they work

Open a **new** terminal, so it picks up the new `PATH`, and run:

```bash
mvn -v
```

You should see Maven 3.9 or later, **and Java version 25** on the second or third line, for example:

```
Apache Maven 3.9.12
Maven home: /usr/share/maven
Java version: 25.0.5.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-25-openjdk-amd64
```

If the Java version isn't 25, Maven has found another JDK. Set `JAVA_HOME` to your JDK 25 folder and open a new terminal.

### 4. The two project settings files

Guide 01's first step creates the project folder and asks you to copy in these two files. They're here so you can find them again.

`pom.xml`, the Maven project file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>shop</groupId>
    <artifactId>solid-checkout</artifactId>
    <version>1.0</version>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>6.0.3</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>5.23.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Lets Mockito load as an agent, so JDK 25 doesn't warn about it -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <version>3.9.0</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>properties</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.4</version>
                <configuration>
                    <argLine>-javaagent:${org.mockito:mockito-core:jar} -Xshare:off</argLine>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.6.2</version>
                <configuration>
                    <mainClass>shop.Main</mainClass>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

You don't need to understand the pom to follow the series. In short:

- **JUnit and Mockito** are only for tests (`<scope>test</scope>`).
- **The two plugins at the top** load Mockito the way JDK 25 expects, so the tests run without warnings.
- **The exec plugin** lets `mvn exec:java` run `shop.Main`.

`.mvn/jvm.config`, a one-line file in a folder called `.mvn`:

```
--sun-misc-unsafe-memory-access=allow
```

Maven itself runs on Java. Some versions of Maven use an old internal JDK feature that JDK 25 warns about every time Maven starts. This line tells JDK 25 to allow it quietly. It doesn't affect your code.

---

## Where things live

```
tutorials/
├── java/design/solid/              ← these guides
└── workspace/java-design/solid/    ← your project (git-ignored)
    ├── pom.xml
    ├── .mvn/jvm.config
    └── src/
        ├── main/java/shop/          ← the checkout
        └── test/java/shop/          ← the tests
```

Guide 01's first step creates the folder. You keep the same project for the whole series. Every class is in one package, `shop`.

**Running it.** From `workspace/java-design/solid/`:

```bash
mvn -q compile exec:java
```

That compiles the code and runs `Main`, which checks out one sample order. To run the tests:

```bash
mvn -q test
```

`-q` (quiet) hides Maven's progress messages, so you only see your program's output, or a test failure. With `-q`, a passing test run prints **nothing at all**. Leave off `-q` to see Maven's summary, including `Tests run: 1, Failures: 0`.

The checkout saves orders to `orders.txt`, in the project folder. It's safe to delete at any time.

---

## The guides

Follow them **in order**. Each one starts from the code the one before finished with.

| # | Guide | You'll learn |
| --- | --- | --- |
| 01 | [Single responsibility](01-single-responsibility.md) | Reasons to change, and who they come from. A characterisation test as a safety net. Splitting a long method into classes without changing what it does |
| 02 | Open/closed | Adding a feature without editing the code that uses it. One class per discount, and a lookup instead of an `if`/`else` chain |
| 03 | Liskov substitution | Why a subclass that throws where its parent didn't breaks working code. Contracts, and `extends` used only for reuse |
| 04 | Interface segregation | Interfaces that belong to the code calling them. Splitting a large interface into small role interfaces |
| 05 | Dependency inversion | Depending on interfaces, not concrete classes. Constructor injection. Testing with a hand-written fake, then with Mockito |
| 06 | When SOLID goes too far | Over-engineering and how to undo it. Sealed interfaces and pattern-matching `switch` as the alternative to open/closed |

Allow roughly an evening per guide.

---

## How each guide works

1. **What you'll learn**
2. **Concepts**: the *why*, before any code.
3. **Steps**: numbered, with the code to type and the output to expect.
4. **Your turn**: two exercises. **Spot it** shows you a short piece of unrelated code to diagnose. **Apply it** gives you a new change request on the checkout. Solutions are hidden in collapsible blocks.
5. **Checkpoint**: what you should see, and the files you should have.
6. **Common errors**: messages you're likely to hit, and what they really mean.
7. **Recap**, with interview questions and further reading.

Each guide after 01 starts with a **Starting code** block holding every file as the previous guide left it. You can begin any guide from an empty project.

Boxes like this are **sidebars**. They're useful background, but you can skip them on a first read:

> **Sidebar:** …

---

## Conventions

- **Output is exact.** Nothing in the checkout is random or depends on the time, so every output block shows exactly what you should see.
- **Money is in pence**, held as a `long` in the `Money` record. Floating-point types like `double` can't store most decimal amounts exactly, so `0.1 + 0.2` isn't `0.3`. Whole pence always add up.
- **Prices include VAT**, as UK shop prices do.
- **The `£` sign.** If your terminal shows `Â£` or `?` instead of `£`, it isn't using UTF-8. The tests aren't affected. On Windows, run `chcp 65001` in the terminal first, or use Windows Terminal.
- **Commands** are the same in PowerShell, Git Bash, macOS and Linux unless a guide says otherwise.
