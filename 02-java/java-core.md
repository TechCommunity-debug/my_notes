# Java Core

- You cannot write a method outside a java class.

## What is Java?

- Java is a high-level programming language that was developed by James Gosling in the year 1982. It is based on the **_principles of object-oriented programming and can be used to develop large-scale applications_**.

---

## Why is Java a `platform independent` language?

- Java is `platform independent` because the `compiler` converts `source code` into `bytecode` instead of `machine code`. This bytecode can run on any operating system that has a `JVM`. The bytecode stays the same everywhere, and each platform has its own JVM that translates it into native instructions. So the **_code is platform independent_**, **_but the JVM is platform dependent_**.

---

## Why is Java not a pure object oriented language?

Java is not a purely object-oriented language:

1. **_because it supports primitive data types like int, char, and boolean, which are not objects_**.
2. It also **_supports static members_** that can be used without creating an object.

Java provides wrapper classes like Integer to treat primitives as objects when needed, but primitives were kept for performance reasons.

---

## How is Java different from C++?

Both are object-oriented languages, but they differ in several ways.

- C++ compiles directly to platform-specific machine code, while Java compiles to bytecode that runs on the JVM, which makes it platform independent.
- In C++, memory is managed manually, while Java has automatic garbage collection.
- C++ supports pointers and pointer arithmetic, while Java only has references, which makes it safer.
- C++ supports multiple inheritance of classes, while Java avoids it to prevent the diamond problem and uses interfaces instead.
- C++ also supports operator overloading, which Java does not.

---

## Pointers are used in C/C++. Why does Java not make use of pointers?

- Java doesn't support pointers mainly for safety, security, and simplicity. Pointers allow direct memory access and arithmetic, which leads to problems like dangling pointers, buffer overflows, and memory leaks, and it can let code read or corrupt memory it shouldn't touch.
- Pointers would also make automatic garbage collection difficult, because the JVM couldn't reliably track which objects are in use or move them to compact memory.
- Instead, Java uses references, which point to objects but hide the actual memory address and don't allow pointer arithmetic. This keeps the language safer and lets the JVM manage memory automatically.
- A reference is like a restricted, safe version of a pointer. Internally it may hold a memory address, but Java hides it from the programmer and doesn't allow pointer arithmetic or pointing to arbitrary memory. That gives us the benefit of indirect access without the risks, and it lets the JVM manage and move objects during garbage collection.

---

## Difference between Heap and Stack Memory in Java, and how Java utilizes this.

- Stack memory is used for method execution. Each thread has its own stack, and every method call creates a stack frame holding local variables and references. When the method finishes, the frame is removed automatically.
- Heap memory is shared across the JVM and stores all objects and arrays. It's managed by the garbage collector.
- In Java, when I write `int[] arr = new int[10]`, the reference `arr` lives on the stack, and the actual array lives on the heap.
- Too deep recursion causes `StackOverflowError`, and too many objects that can't be collected cause `OutOfMemoryError`.

---

## Tell us something about JIT compiler.

- `JIT` stands for `Just-In-Time compiler`, and it's a part of the JVM that improves runtime performance.
- When a Java program starts, the JVM interprets the bytecode. While running, it monitors which methods and loops are executed frequently, called `hot spots`.
- **_The JIT compiler compiles those hot spots into native machine code and caches it, so later executions run the native code directly instead of being interpreted_**.
- It also applies optimizations like method inlining and dead code elimination. This gives Java the portability of bytecode with performance close to compiled languages, though it means a short warm-up period after startup.

---

## What do you understand by an instance variable and a local variable?

- An `instance variable` is declared inside a class but outside any method, and every object gets its own copy. It's stored on the heap, gets a default value automatically, and lives as long as the object does.
- A `local variable` is declared inside a method, constructor, or block, and it's only accessible there. It's stored on the stack, has no default value so it must be initialized before use, and is destroyed when the method finishes.

---

## What are the default values assigned to variables and instances in Java?

- `Local variables` inside methods, constructors, or blocks have no default value in Java, and the compiler throws an error if you use them without initializing.
- `Instance and static variables` get default values automatically from the JVM when memory is allocated: `0` for numeric types, `false` for boolean, `'\u0000'` for char, and `null` for object references. This happens before the constructor runs, so even fields you never set in a constructor have these defaults.

---

## How is an infinite loop declared in Java?

- An infinite loop is a loop whose condition never becomes false, so it keeps running until it's stopped from inside, using break, return, or an exception, or from outside.
- In Java, the common ways to write one are `for (;;)`, `while (true)`, and `do { } while (true);`.
- We use them intentionally for things like server listeners, message consumers, or event loops, and we make sure there's a proper exit condition or shutdown mechanism. Unintentional infinite loops are bugs, usually caused by a missing update to the loop variable or a condition that never changes.

---

## The 4 pillars of OOP (Object-Oriented Programming) in Java

- Encapsulation
- Inheritance
- Polymorphism
- Abstraction

---

## What do you mean by data encapsulation?

- `Encapsulation` is an OOP principle where we bundle data and the methods that work on that data into a single unit, a class, and restrict direct access to the data. In Java, we do this by making fields private and providing public getters and setters.
- which lets us validate data and control how it is accessed or modified. This protects the object's state, keeps the implementation hidden from other classes, and lets us change internals later without affecting the code that uses the class.

---

## Abstract class vs interface

### Quick analogy

- **_Abstract class_**: Like a partially built house. You can live in rooms that are ready, but some parts still need customization.
- **_Interface_**: Like a blueprint or contract — “If you want to be a Flyable, you must implement `fly()`.” You don’t care how it’s done.

| Feature            | Abstract Class                             | Interface                                                                  |
| ------------------ | ------------------------------------------ | -------------------------------------------------------------------------- |
| Instantiation      | Cannot instantiate                         | Cannot instantiate                                                         |
| Methods            | Can have abstract & concrete methods       | Before Java 8: only abstract<br>Java 8+: can have default & static methods |
| Fields / Variables | Can have instance variables                | Only public static final constants                                         |
| Constructors       | Can have constructors                      | Cannot have constructors                                                   |
| Inheritance        | A class can extend only one abstract class | A class can implement multiple interfaces                                  |
| Use case           | Shared code + common behavior              | Define a contract / capability                                             |

---

## Diamond problem

- Java **_does NOT allow multiple inheritance with classes_**.
- A class can only extend one class in Java. So this problem does not occur in Java.

### The diamond problem in C++

The diamond problem happens when multiple inheritance causes ambiguity — that is, when a class inherits from two classes (or interfaces) that have a common ancestor, leading to confusion about which implementation should be used.

```text
      A
     / \
    B   C
     \ /
      D
```

Now, if A has a method (say, `display()`), and B and C both override it — when D calls `display()`, it’s unclear which one to use — from B or C?

C++ gives error as `Error: ambiguous call (from B::A or C::A?)`.

---

## What is the difference between checked and unchecked exceptions?

![Java exception tree](../assets/java-exceptions-hierarchy.png)

### Checked Exception

- `Checked exceptions` extend `Exception`, but not `RuntimeException`.
- The **_compiler forces you to handle or declare them_**.
- Examples are `IOException` and `SQLException`.
- Use them for recoverable conditions the caller should anticipate.
  - `FileNotFoundException` > Trying to open a file that doesn't exist.
  - `IOException` > Reading a file when an unexpected input/output error occurs.
  - `SQLException` > Database connection or SQL query failure.
  - `ClassNotFoundException` > Trying to load a JDBC driver or class that is not available.
  - `InterruptedException` > A thread waiting or sleeping gets interrupted.

### Unchecked Exception

- `Unchecked exceptions` extend `RuntimeException`.
- Examples are `NullPointerException` and `IllegalArgumentException`.
- They usually signal **_programming errors and don’t need to be declared_**.
  - `NullPointerException` > Trying to access a method on an object whose value is null.
  - `ArithmeticException` > Dividing a number by zero.
  - `ArrayIndexOutOfBoundsException` > Accessing an array index that doesn't exist.
  - `NumberFormatException` > Converting "abc" into an integer.
  - `ClassCastException` > Trying to convert an object into an incompatible type.
  - `IllegalArgumentException` > Passing an invalid argument to a method.

### Extra

| Feature              | Checked exceptions               | Unchecked exceptions                                                         |
| -------------------- | -------------------------------- | ---------------------------------------------------------------------------- |
| Handling             | Must use `try-catch` or `throws` | Handling is optional                                                         |
| What is not handled? | Compilation fails.               | Code compiles, but an uncaught exception can terminate execution at runtime. |

- It is recommended to handle unchecked exceptions even if handling them is optional to avoid termination of execution at run time.
- `try-catch` — Handle the exception yourself.
- `throws` — Pass responsibility to the caller (i.e. parent caller methods will handle it).

---

## When would you create a custom exception?

- Create a custom exception when you need to convey domain meaning, such as `InsufficientBalanceException`.

---

## What are the key Java 8 features you use regularly?

Java 8 introduced several useful features, including

- `Lambda expressions`
- `Stream API`
- `Functional interfaces`
- `Method references`
- `Optional`
- `default methods in interfaces`, and
- `java.time` API.

---

## Explain streams with an example.

I frequently use Streams to **_process collections in a clean and declarative way_**. For example, if I need to filter even numbers from a list, I use `stream()`, `filter()`, and `collect()` instead of writing a loop with an if condition.

- The Stream API supports **_intermediate operations_** such as `filter()`, `map()`, and `sorted()`,
- followed by **_terminal operations_** such as `collect()`, `count()`, or `forEach()`.
- **_Intermediate operations are generally `lazy`_**, and a stream is consumed by its terminal operation.
- I.e. until a terminal operation like `collect` is called till then intermediate operations like reduce will not be called.
- This approach makes collection-processing code more concise and readable.

### What is the difference between map and flatMap?

- `map()` transforms each element into another element.

```java
List<String> names = Arrays.asList("java", "python", "sql");

List<String> result = names.stream()
        .map(String::toUpperCase)
        .collect(Collectors.toList());

System.out.println(result);

// O/P: [JAVA, PYTHON, SQL]
```

- `flatMap()` **_transforms each element into a stream (or collection) and then flattens all those streams into one stream_**.
- `flatMap` flattens nested streams.

```java
List<List<String>> departments = Arrays.asList(
        Arrays.asList("Amit", "Rahul"),
        Arrays.asList("Priya", "Neha"),
        Arrays.asList("John", "David")
);

List<String> employees = departments.stream()
        .flatMap(List::stream)
        .collect(Collectors.toList());

System.out.println(employees);

// O/P: [Amit, Rahul, Priya, Neha, John, David]
```

### When should you avoid parallel streams?

- `Parallel streams` allow us to process collection elements `concurrently (in parallel)` using multiple threads.

Avoid when:

1. When the **_overhead of parallel processing is greater than its performance benefits_**. (overhead: extra work to coordinate the execution & combine the results and so on.)
2. When parallel execution can cause thread-safety issues.

Examples:

1. `Small collections`: Parallel processing overhead may be greater than the benefit.
2. `Simple operations`: For tasks such as multiplying numbers by 2, a normal stream is often sufficient.
3. `Shared mutable state`: Modifying shared variables or collections from multiple threads can cause race conditions and incorrect results.
4. `Blocking I/O operations`: Tasks that spend most of their time waiting for database queries or API responses may not benefit from the common Fork/Join pool.
5. `Order-dependent operations`: When processing requires a specific sequence or ordered side effects, parallel streams can make execution more complex.
6. `Poorly splittable data sources`: Parallel streams work best when the source can be divided efficiently into balanced tasks.

---

## Data structures in Java

- A data structure is a way to store, organize, and manage data so that operations like insertion, deletion, searching, and updating can be performed efficiently.
- Java provides built-in data structures through the `Collections Framework` and `arrays`.

- Array: Fixed-size collection of elements of the same type.
- Linked List: A dynamic data structure where elements (nodes) are linked using pointers.
- Stack: LIFO (Last In, First Out) data structure.
- Queue: FIFO (First In, First Out) data structure.
- Hash Table / HashMap: Key-Value pair data structure with fast lookup.
- Set: Stores unique elements.
- Tree: Hierarchical structure with nodes (root, children, leaves).
- Graph: Represents nodes (vertices) connected by edges.

---

## LinkedList vs ArrayList

| Feature            | ArrayList                | LinkedList                |
| ------------------ | ------------------------ | ------------------------- |
| Access time        | Fast (O(1))              | Slow (O(n))               |
| Insertion/deletion | Slow in middle/start     | Fast in middle/start      |
| Memory overhead    | Less                     | More (stores prev & next) |
| Iteration          | Slightly faster          | Slightly slower           |
| Good for           | Frequent access by index | Frequent insert/delete    |

---

## Can we store multiple keys in HashMap? How to store multiple values with same key?

- No duplicate keys.
- Duplicate values allowed.
- Since a HashMap allows only one value per key, to store multiple values, you can make the value a collection, like List, Set, or ArrayList.

---

## What is the contract between equals() and hashCode()?

The contract between `equals()` and `hashCode()` is that if two objects are equal according to `equals()`, they must have the same hash code. However, two objects with the same hash code do not necessarily have to be equal.

> [!NOTE]
> The contract between `equals()` and `hashCode()` was created to ensure that hash-based Java collections can identify equal objects correctly and store, find, and remove them efficiently.

### Notes

`hashCode()` — Find where to look (in hash-based Java collections).

- It helps Java locate the bucket where an object should be stored or searched for. This makes searching efficient.

`equals()` — Check whether objects are equal.

- After locating the relevant bucket, Java uses equality checks to determine whether an existing object is logically equal to the new object.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Employee e)) return false;
    return id == e.id && Objects.equals(name, e.name);
}

@Override
public int hashCode() {
    return Objects.hash(id, name);
}
```

---

## Can you tell the difference between `equals()` method and `equality operator (==)` in Java?

- `==` is an operator that compares what two variables hold. For primitives it compares values, and for objects it compares references, so it checks whether both point to the same object in memory.
- `equals()` is a method from the Object class that checks logical equality. By default it behaves like `==`, but classes like String and the wrapper classes override it to compare content.
- In my own classes, I override `equals()` along with `hashCode()` so that objects work correctly in collections like `HashMap` and `HashSet`. For strings and other objects, I always use `equals()` to compare content.

---

## Updating dependencies in Java (Using Maven)

Maven uses the `pom.xml` file to manage dependencies.

Below cmd shows which dependencies have newer versions available:

```bash
mvn versions:display-dependency-updates
```

To update a dependency, change its version in `pom.xml`.

Then run:

```bash
mvn clean install -U
```

---

## How do you identify vulnerable dependencies in a Java project?

We use tools like:

- OWASP Dependency-Check
- Snyk
- GitHub Dependabot
- SonarQube.

For Maven projects, we can use `OWASP Dependency-Check`:

```bash
mvn org.owasp:dependency-check-maven:check -DnvdApiKey="YOUR_NVD_API_KEY_HERE"
```

It generates an **_HTML report_** containing:

- Vulnerable dependency name.
- CVE ID.
- Severity (Critical, High, Medium, Low).
- Vulnerability description.
- References to security advisories.

---

## What is the difference between direct and transitive dependencies?

- `Direct dependency`: A library that we explicitly add to our `pom.xml`.
- `Transitive dependency`: A library automatically included because another dependency requires it.
