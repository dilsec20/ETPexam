# Unit 1: Collections, Streams, and Filters

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Collection** | A framework in Java that provides an architecture to store and manipulate a group of objects. Includes interfaces like `List`, `Set`, `Queue`, and `Map`. |
| **Stream** | A sequence of elements from a source (collection, array, I/O) that supports aggregate operations like `filter`, `map`, `reduce`. Streams do not store data — they process it lazily on demand. |
| **Builder Pattern** | A creational design pattern that constructs complex objects step by step. In Java, `StringBuilder`, `Stream.Builder`, and fluent APIs follow this pattern. |
| **Lambda Expression** | An anonymous function (short block of code) that can be passed as an argument to methods. Syntax: `(parameters) -> expression`. Introduced in Java 8. |
| **Pipeline** | A chain of stream operations: a source → zero or more intermediate operations → one terminal operation. Example: `list.stream().filter(...).map(...).collect(...)`. |
| **Intermediate Operation** | A stream operation that returns a new stream and is lazy (not executed until a terminal operation is called). Examples: `filter()`, `map()`, `sorted()`, `distinct()`. |
| **Terminal Operation** | A stream operation that produces a result or side effect and closes the stream. Examples: `collect()`, `forEach()`, `reduce()`, `count()`. |
| **Reduction** | The process of combining all elements of a stream into a single result using an operation like `reduce()`, `sum()`, `min()`, `max()`, `count()`. |
| **Parallel Stream** | A stream that divides its elements into multiple chunks and processes them concurrently using the Fork-Join framework for improved performance on multi-core processors. |
| **Filter** | An intermediate operation that tests each element against a predicate (boolean condition) and retains only elements that satisfy the condition. |
| **Map-Reduce** | A two-step framework: **Map** transforms each element (e.g., extract a field), **Reduce** combines all results into a single value (e.g., sum, count). |
| **Functional Interface** | An interface with exactly one abstract method. Used as the target type for lambda expressions. Examples: `Predicate`, `Function`, `Consumer`, `Supplier`. |

---

## 1.1 Describing the Builder Pattern

### What is the Builder Pattern?

The **Builder Pattern** is a creational design pattern that allows constructing complex objects **step by step**. Instead of a constructor with many parameters, you chain method calls.

### StringBuilder (Built-in Builder)

```java
// StringBuilder follows the Builder Pattern
StringBuilder sb = new StringBuilder();
sb.append("Hello")
  .append(" ")
  .append("World")
  .append("!");
String result = sb.toString();
System.out.println(result);  // Hello World!
```

### Custom Builder Pattern

```java
public class Student {
    private String name;
    private int age;
    private String course;
    private double gpa;

    // Private constructor — only accessible via Builder
    private Student(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.course = builder.course;
        this.gpa = builder.gpa;
    }

    // Static inner Builder class
    public static class Builder {
        private String name;
        private int age;
        private String course;
        private double gpa;

        public Builder(String name) {  // Required field
            this.name = name;
        }

        public Builder age(int age) {
            this.age = age;
            return this;  // Return this for chaining
        }

        public Builder course(String course) {
            this.course = course;
            return this;
        }

        public Builder gpa(double gpa) {
            this.gpa = gpa;
            return this;
        }

        public Student build() {
            return new Student(this);
        }
    }

    @Override
    public String toString() {
        return "Student{name='" + name + "', age=" + age + 
               ", course='" + course + "', gpa=" + gpa + "}";
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Student student = new Student.Builder("Alice")
            .age(20)
            .course("CSE")
            .gpa(3.8)
            .build();
        System.out.println(student);
        // Student{name='Alice', age=20, course='CSE', gpa=3.8}
    }
}
```

### Stream.Builder

```java
Stream<String> stream = Stream.<String>builder()
    .add("Java")
    .add("Python")
    .add("Kotlin")
    .build();

stream.forEach(System.out::println);
// Java
// Python
// Kotlin
```

> **Viva Q:** What is the Builder Pattern and why is it used?
> The Builder Pattern constructs complex objects step by step using a separate Builder object. It is used when: (1) a constructor would need too many parameters, (2) some parameters are optional, (3) you want immutable objects. It improves code readability with method chaining and prevents the "telescoping constructor" anti-pattern.

---

## 1.2 Iterating Through a Collection Using Lambda Syntax

### Traditional Iteration vs Lambda

```java
import java.util.*;

public class IterationExample {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "Diana");

        // ❌ Traditional: for loop
        for (int i = 0; i < names.size(); i++) {
            System.out.println(names.get(i));
        }

        // ❌ Traditional: enhanced for loop
        for (String name : names) {
            System.out.println(name);
        }

        // ✅ Lambda: forEach with lambda
        names.forEach(name -> System.out.println(name));

        // ✅ Lambda: forEach with method reference
        names.forEach(System.out::println);
    }
}
```

### Iterating Maps with Lambda

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 87);
scores.put("Charlie", 92);

// Lambda iteration
scores.forEach((name, score) -> 
    System.out.println(name + " scored " + score)
);
```

> **Viva Q:** What is a Method Reference in Java?
> A method reference is a shorthand for a lambda expression that calls an existing method. Syntax: `ClassName::methodName`. Types: (1) Static: `Math::sqrt`, (2) Instance of object: `System.out::println`, (3) Instance of type: `String::toUpperCase`, (4) Constructor: `ArrayList::new`.

---

## 1.3 Describing the Stream Interface

### What is a Stream?

A **Stream** in Java is a sequence of elements that supports sequential and parallel aggregate operations. Key characteristics:

- **Not a data structure** — does not store elements
- **Lazy** — intermediate operations are not executed until a terminal operation is invoked
- **Consumable** — a stream can only be traversed once
- **Optionally parallel** — can process elements concurrently

### Creating Streams

```java
import java.util.*;
import java.util.stream.*;

public class StreamCreation {
    public static void main(String[] args) {
        // 1. From a Collection
        List<String> list = Arrays.asList("A", "B", "C");
        Stream<String> streamFromList = list.stream();

        // 2. From an Array
        String[] array = {"X", "Y", "Z"};
        Stream<String> streamFromArray = Arrays.stream(array);

        // 3. Using Stream.of()
        Stream<String> streamOf = Stream.of("Hello", "World");

        // 4. Using Stream.builder()
        Stream<String> builtStream = Stream.<String>builder()
            .add("One").add("Two").add("Three").build();

        // 5. Using Stream.generate() — infinite stream
        Stream<Double> randoms = Stream.generate(Math::random).limit(5);

        // 6. Using Stream.iterate() — infinite stream
        Stream<Integer> evens = Stream.iterate(0, n -> n + 2).limit(10);

        // 7. IntStream, LongStream, DoubleStream (primitive streams)
        IntStream intStream = IntStream.range(1, 11);  // 1 to 10
        IntStream intStreamClosed = IntStream.rangeClosed(1, 10);  // 1 to 10
    }
}
```

### Stream Pipeline Structure

```
Source → Intermediate Operations → Terminal Operation
         (lazy, return Stream)     (triggers execution)

list.stream()          // Source
    .filter(...)       // Intermediate
    .map(...)          // Intermediate
    .sorted()          // Intermediate
    .collect(...)      // Terminal — triggers execution
```

> **Viva Q:** Can a Stream be reused after a terminal operation?
> No. Once a terminal operation is called on a stream, the stream is considered "consumed" and cannot be reused. Attempting to operate on a consumed stream throws `IllegalStateException`. You must create a new stream from the source.

---

## 1.4 Filtering a Collection Using Lambda Expressions

### filter() Method

`filter()` takes a `Predicate<T>` (a function that returns boolean) and keeps only elements that satisfy the condition:

```java
import java.util.*;
import java.util.stream.*;

public class FilterExample {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Filter even numbers
        List<Integer> evens = numbers.stream()
            .filter(n -> n % 2 == 0)
            .collect(Collectors.toList());
        System.out.println("Even: " + evens);  // [2, 4, 6, 8, 10]

        // Filter numbers greater than 5
        List<Integer> greaterThan5 = numbers.stream()
            .filter(n -> n > 5)
            .collect(Collectors.toList());
        System.out.println("Greater than 5: " + greaterThan5);  // [6, 7, 8, 9, 10]

        // Chained filters
        List<Integer> evenAndGreaterThan5 = numbers.stream()
            .filter(n -> n % 2 == 0)
            .filter(n -> n > 5)
            .collect(Collectors.toList());
        System.out.println("Even AND >5: " + evenAndGreaterThan5);  // [6, 8, 10]
    }
}
```

### Filtering Objects

```java
class Employee {
    String name;
    String department;
    double salary;

    Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }
}

List<Employee> employees = Arrays.asList(
    new Employee("Alice", "IT", 75000),
    new Employee("Bob", "HR", 55000),
    new Employee("Charlie", "IT", 90000),
    new Employee("Diana", "Finance", 65000)
);

// Filter IT employees with salary > 70000
List<Employee> highPaidIT = employees.stream()
    .filter(e -> e.department.equals("IT"))
    .filter(e -> e.salary > 70000)
    .collect(Collectors.toList());
```

> **Viva Q:** What is a Predicate in Java?
> `Predicate<T>` is a functional interface in `java.util.function` package that represents a boolean-valued function. It has one abstract method: `boolean test(T t)`. It is commonly used with `filter()`. Example: `Predicate<Integer> isEven = n -> n % 2 == 0;`

---

## 1.5 Chaining Multiple Methods Together

### Method Chaining with Streams

```java
List<String> names = Arrays.asList("Charlie", "alice", "Bob", "Diana", "alice", "Eve");

List<String> result = names.stream()
    .map(String::toLowerCase)        // Convert to lowercase
    .distinct()                      // Remove duplicates
    .sorted()                        // Sort alphabetically
    .map(s -> s.substring(0, 1).toUpperCase() + s.substring(1))  // Capitalize
    .collect(Collectors.toList());   // Collect to list

System.out.println(result);  // [Alice, Bob, Charlie, Diana, Eve]
```

### Complex Chaining Example

```java
List<Employee> employees = getEmployees();

// Find top 3 highest paid IT employees' names
List<String> topITNames = employees.stream()
    .filter(e -> e.department.equals("IT"))       // Filter IT dept
    .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())  // Sort by salary desc
    .limit(3)                                     // Take top 3
    .map(Employee::getName)                       // Extract names
    .collect(Collectors.toList());                // Collect
```

---

## 1.6 Defining Pipelines in Terms of Lambdas and Collections

### What is a Stream Pipeline?

A **pipeline** consists of three parts:

1. **Source** — A collection, array, or generator
2. **Intermediate operations** — Transform the stream (lazy)
3. **Terminal operation** — Produce a result (triggers execution)

```java
// Complete pipeline example
double averageSalary = employees.stream()       // Source
    .filter(e -> e.age > 25)                     // Intermediate: filter
    .mapToDouble(e -> e.salary)                  // Intermediate: map to double
    .average()                                   // Terminal: compute average
    .orElse(0.0);                                // Handle empty result

System.out.println("Average salary (age > 25): " + averageSalary);
```

### Intermediate vs Terminal Operations

| Intermediate (Lazy) | Terminal (Eager) |
|---------------------|-----------------|
| `filter()` | `collect()` |
| `map()` | `forEach()` |
| `flatMap()` | `reduce()` |
| `sorted()` | `count()` |
| `distinct()` | `min()`, `max()` |
| `limit()`, `skip()` | `findFirst()`, `findAny()` |
| `peek()` | `anyMatch()`, `allMatch()`, `noneMatch()` |

> **Viva Q:** What is the difference between Intermediate and Terminal operations in Streams?
> **Intermediate operations** (like `filter`, `map`, `sorted`) are lazy — they are not executed until a terminal operation is invoked. They return a new Stream. **Terminal operations** (like `collect`, `forEach`, `reduce`) are eager — they trigger the processing of the entire pipeline and produce a final result or side effect.

---

## 1.7 Parallel Stream Execution

### Creating a Parallel Stream

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Method 1: parallelStream() from collection
long count = numbers.parallelStream()
    .filter(n -> n % 2 == 0)
    .count();

// Method 2: Convert sequential stream to parallel
long sum = numbers.stream()
    .parallel()                    // Convert to parallel
    .mapToInt(Integer::intValue)
    .sum();

System.out.println("Even count: " + count);  // 5
System.out.println("Sum: " + sum);            // 55
```

### When to Use Parallel Streams

| Use Parallel When | Avoid Parallel When |
|-------------------|-------------------|
| Large data sets (10000+ elements) | Small collections |
| CPU-intensive operations | I/O-bound operations |
| Independent element processing | Order-dependent operations |
| Multi-core processor available | Shared mutable state |

```java
// Performance comparison
List<Integer> bigList = IntStream.rangeClosed(1, 10_000_000)
    .boxed().collect(Collectors.toList());

// Sequential
long start = System.currentTimeMillis();
long seqSum = bigList.stream().mapToLong(Integer::longValue).sum();
long seqTime = System.currentTimeMillis() - start;

// Parallel
start = System.currentTimeMillis();
long parSum = bigList.parallelStream().mapToLong(Integer::longValue).sum();
long parTime = System.currentTimeMillis() - start;

System.out.println("Sequential: " + seqTime + "ms");
System.out.println("Parallel: " + parTime + "ms");
```

> **Viva Q:** How does a parallel stream work internally?
> A parallel stream uses the **Fork-Join Framework** internally. It splits the data source into multiple chunks, processes each chunk on a separate thread from the common ForkJoinPool, and then merges the results. The number of threads defaults to the number of available CPU cores.

---

## 1.8 Defining Reduction

### What is Reduction?

**Reduction** is the process of combining all elements of a stream into a **single result** using an associative accumulation function.

### reduce() Method

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// reduce(identity, accumulator)
int sum = numbers.stream()
    .reduce(0, (a, b) -> a + b);
System.out.println("Sum: " + sum);  // 15

// reduce with method reference
int sum2 = numbers.stream()
    .reduce(0, Integer::sum);
System.out.println("Sum: " + sum2);  // 15

// reduce without identity (returns Optional)
Optional<Integer> product = numbers.stream()
    .reduce((a, b) -> a * b);
product.ifPresent(p -> System.out.println("Product: " + p));  // 120

// Find maximum
Optional<Integer> max = numbers.stream()
    .reduce(Integer::max);
System.out.println("Max: " + max.orElse(0));  // 5

// Concatenate strings
List<String> words = Arrays.asList("Hello", "World", "Java");
String sentence = words.stream()
    .reduce("", (a, b) -> a + " " + b).trim();
System.out.println(sentence);  // Hello World Java
```

### Specialized Reductions

```java
IntStream numbers = IntStream.rangeClosed(1, 10);

long count = numbers.count();           // 10
int sum = IntStream.rangeClosed(1, 10).sum();  // 55
OptionalInt min = IntStream.rangeClosed(1, 10).min();  // 1
OptionalInt max = IntStream.rangeClosed(1, 10).max();  // 10
OptionalDouble avg = IntStream.rangeClosed(1, 10).average();  // 5.5
```

> **Viva Q:** What is the difference between `reduce()` and `collect()` in Streams?
> `reduce()` combines stream elements into a single immutable value (sum, product, max). It uses an accumulator function. `collect()` is a mutable reduction — it accumulates elements into a mutable container (List, Set, Map, StringBuilder). Use `reduce()` for combining values, `collect()` for gathering into collections.

---

## 1.9 Process for Decomposing and Merging Work

### Map-Reduce Pattern

```
         Input Data
        /    |    \
       /     |     \
     Map   Map    Map        ← Transform (parallel)
      |      |      |
   Result Result Result
      \      |      /
       \     |     /
        \    |    /
         Reduce              ← Combine into one result
           |
       Final Result
```

### Map-Reduce Example

```java
List<Employee> employees = Arrays.asList(
    new Employee("Alice", "IT", 75000),
    new Employee("Bob", "HR", 55000),
    new Employee("Charlie", "IT", 90000),
    new Employee("Diana", "Finance", 65000),
    new Employee("Eve", "IT", 80000)
);

// Map-Reduce: Total salary of IT department
double totalITSalary = employees.stream()
    .filter(e -> e.department.equals("IT"))          // Filter
    .mapToDouble(e -> e.salary)                      // Map: extract salary
    .reduce(0, Double::sum);                         // Reduce: sum
System.out.println("Total IT Salary: " + totalITSalary);  // 245000.0

// Parallel Map-Reduce
double totalSalary = employees.parallelStream()
    .mapToDouble(e -> e.salary)                      // Map (parallel)
    .reduce(0, Double::sum);                         // Reduce (merge)
```

> **Viva Q:** What is Map-Reduce and how does it work with Java Streams?
> Map-Reduce is a two-phase pattern: **Map** transforms each element independently (e.g., extract a field), and **Reduce** combines all mapped results into a single value (e.g., sum). In Java Streams, `map()` or `mapToDouble()` performs the mapping, and `reduce()` or `sum()`/`count()` performs the reduction. With `parallelStream()`, the map phase runs on multiple threads, and results are merged.

---

## 1.10 Practical Example: Employee Analytics with Streams

```java
import java.util.*;
import java.util.stream.*;

class Employee {
    private String name;
    private String department;
    private double salary;
    private int age;

    public Employee(String name, String department, double salary, int age) {
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.age = age;
    }

    // Getters
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public double getSalary() { return salary; }
    public int getAge() { return age; }

    @Override
    public String toString() {
        return name + " (" + department + ", ₹" + salary + ")";
    }
}

public class EmployeeAnalytics {
    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
            new Employee("Alice", "IT", 75000, 28),
            new Employee("Bob", "HR", 55000, 35),
            new Employee("Charlie", "IT", 90000, 32),
            new Employee("Diana", "Finance", 65000, 29),
            new Employee("Eve", "IT", 80000, 26),
            new Employee("Frank", "HR", 60000, 40),
            new Employee("Grace", "Finance", 72000, 31),
            new Employee("Hank", "IT", 95000, 38)
        );

        // 1. Filter: IT employees
        System.out.println("=== IT Employees ===");
        employees.stream()
            .filter(e -> e.getDepartment().equals("IT"))
            .forEach(System.out::println);

        // 2. Map: Extract all names
        System.out.println("\n=== All Names ===");
        List<String> names = employees.stream()
            .map(Employee::getName)
            .collect(Collectors.toList());
        System.out.println(names);

        // 3. Sorted: By salary descending
        System.out.println("\n=== Sorted by Salary (Desc) ===");
        employees.stream()
            .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
            .forEach(System.out::println);

        // 4. Reduce: Total salary
        double totalSalary = employees.stream()
            .mapToDouble(Employee::getSalary)
            .sum();
        System.out.println("\nTotal Salary: ₹" + totalSalary);

        // 5. Average salary
        double avgSalary = employees.stream()
            .mapToDouble(Employee::getSalary)
            .average()
            .orElse(0.0);
        System.out.println("Average Salary: ₹" + avgSalary);

        // 6. Count: Employees older than 30
        long countOver30 = employees.stream()
            .filter(e -> e.getAge() > 30)
            .count();
        System.out.println("Employees over 30: " + countOver30);

        // 7. Highest paid employee
        Optional<Employee> highestPaid = employees.stream()
            .max(Comparator.comparingDouble(Employee::getSalary));
        highestPaid.ifPresent(e -> System.out.println("Highest Paid: " + e));

        // 8. Group by department
        System.out.println("\n=== Grouped by Department ===");
        Map<String, List<Employee>> byDept = employees.stream()
            .collect(Collectors.groupingBy(Employee::getDepartment));
        byDept.forEach((dept, emps) -> {
            System.out.println(dept + ": " + emps);
        });

        // 9. Department-wise average salary
        System.out.println("\n=== Dept Average Salary ===");
        Map<String, Double> deptAvgSalary = employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingDouble(Employee::getSalary)
            ));
        deptAvgSalary.forEach((dept, avg) -> 
            System.out.println(dept + ": ₹" + avg));

        // 10. Parallel stream: sum of all salaries
        double parallelSum = employees.parallelStream()
            .mapToDouble(Employee::getSalary)
            .sum();
        System.out.println("\nParallel Sum: ₹" + parallelSum);
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Builder Pattern | Constructs complex objects step-by-step with method chaining; `StringBuilder`, `Stream.Builder` |
| Lambda Iteration | `list.forEach(item -> ...)` replaces traditional for loops; cleaner syntax |
| Stream Interface | Lazy, non-storing, consumable sequence; created from collections, arrays, generators |
| filter() | `Predicate<T>` based; keeps elements matching the condition; intermediate operation |
| Method Chaining | Chain `filter()`, `map()`, `sorted()`, `distinct()`, `limit()` for complex pipelines |
| Pipeline | Source → Intermediate ops (lazy) → Terminal op (eager trigger) |
| Parallel Stream | `parallelStream()` or `.parallel()`; uses Fork-Join; best for large, CPU-intensive tasks |
| Reduction | `reduce()` combines elements into single value; `sum()`, `count()`, `max()`, `min()` are shortcuts |
| Map-Reduce | Map (transform) + Reduce (combine); foundation of parallel data processing |
