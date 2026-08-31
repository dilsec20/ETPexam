# Unit 2: Lambda Operations

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Lambda Expression** | A concise way to represent an anonymous function (a function without a name). Syntax: `(parameters) -> body`. Enables functional programming in Java. |
| **map()** | A stream intermediate operation that transforms each element by applying a function. Returns a new stream with transformed elements. `stream.map(x -> x * 2)` |
| **Optional** | A container object that may or may not contain a non-null value. Used to avoid `NullPointerException`. Methods: `isPresent()`, `get()`, `orElse()`, `ifPresent()`. |
| **Lazy Processing** | Stream intermediate operations are not executed immediately. They are deferred until a terminal operation triggers the pipeline. This avoids unnecessary computation. |
| **collect()** | A terminal operation that accumulates stream elements into a mutable result container (List, Set, Map) using a `Collector`. |
| **Collectors** | A utility class providing factory methods for common collectors: `toList()`, `toSet()`, `toMap()`, `groupingBy()`, `partitioningBy()`, `joining()`. |
| **sorted()** | An intermediate operation that sorts stream elements using natural order or a custom `Comparator`. |
| **Functional Interface** | An interface with exactly one abstract method. Annotated with `@FunctionalInterface`. Used as the target type for lambda expressions. |
| **Predicate<T>** | A functional interface that takes an input and returns boolean. Method: `boolean test(T t)`. Used in `filter()`. |
| **Function<T, R>** | A functional interface that takes input of type T and returns result of type R. Method: `R apply(T t)`. Used in `map()`. |
| **Consumer<T>** | A functional interface that takes an input and returns nothing (void). Method: `void accept(T t)`. Used in `forEach()`. |
| **Supplier<T>** | A functional interface that takes no input and returns a result. Method: `T get()`. Used in `orElseGet()`, `Stream.generate()`. |
| **groupingBy()** | A `Collectors` method that groups stream elements by a classifier function into a `Map<K, List<V>>`. |
| **partitioningBy()** | A `Collectors` method that splits stream elements into two groups (true/false) based on a predicate. Returns `Map<Boolean, List<T>>`. |

---

## 2.1 Extracting Data from an Object Using map()

### What is map()?

`map()` is an intermediate operation that transforms each element of the stream by applying a function.

```java
import java.util.*;
import java.util.stream.*;

public class MapExample {
    public static void main(String[] args) {
        // Map: String to uppercase
        List<String> names = Arrays.asList("alice", "bob", "charlie");
        List<String> upperNames = names.stream()
            .map(String::toUpperCase)
            .collect(Collectors.toList());
        System.out.println(upperNames);  // [ALICE, BOB, CHARLIE]

        // Map: Integer to its square
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> squares = numbers.stream()
            .map(n -> n * n)
            .collect(Collectors.toList());
        System.out.println(squares);  // [1, 4, 9, 16, 25]

        // Map: Extract field from object
        List<Employee> employees = Arrays.asList(
            new Employee("Alice", 75000),
            new Employee("Bob", 55000),
            new Employee("Charlie", 90000)
        );
        List<String> empNames = employees.stream()
            .map(Employee::getName)
            .collect(Collectors.toList());
        System.out.println(empNames);  // [Alice, Bob, Charlie]

        // mapToInt, mapToDouble — for primitive streams
        double totalSalary = employees.stream()
            .mapToDouble(Employee::getSalary)
            .sum();
        System.out.println("Total: ₹" + totalSalary);
    }
}
```

### flatMap() — Flattening Nested Structures

```java
List<List<String>> nestedList = Arrays.asList(
    Arrays.asList("A", "B"),
    Arrays.asList("C", "D"),
    Arrays.asList("E", "F")
);

// flatMap: flattens nested lists into a single stream
List<String> flatList = nestedList.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());
System.out.println(flatList);  // [A, B, C, D, E, F]

// flatMap with String splitting
List<String> sentences = Arrays.asList("Hello World", "Java Streams");
List<String> words = sentences.stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .collect(Collectors.toList());
System.out.println(words);  // [Hello, World, Java, Streams]
```

> **Viva Q:** What is the difference between `map()` and `flatMap()`?
> `map()` transforms each element into exactly one new element (1-to-1). `flatMap()` transforms each element into zero or more elements by flattening nested structures (1-to-many). Example: `map()` on `[[1,2],[3,4]]` returns `[Stream, Stream]`, but `flatMap()` returns `[1, 2, 3, 4]`.

---

## 2.2 Types of Stream Operations

### Intermediate Operations (Lazy)

```java
List<Integer> numbers = Arrays.asList(5, 3, 8, 1, 9, 2, 7, 4, 6);

// filter — keep elements matching condition
numbers.stream().filter(n -> n > 5).forEach(System.out::println);  // 8, 9, 7, 6

// map — transform each element
numbers.stream().map(n -> n * 10).forEach(System.out::println);  // 50, 30, ...

// sorted — sort elements
numbers.stream().sorted().forEach(System.out::println);  // 1, 2, 3, 4, ...

// distinct — remove duplicates
Arrays.asList(1, 2, 2, 3, 3, 3).stream().distinct().forEach(System.out::println);  // 1, 2, 3

// limit — take first N elements
numbers.stream().limit(3).forEach(System.out::println);  // 5, 3, 8

// skip — skip first N elements
numbers.stream().skip(5).forEach(System.out::println);  // 2, 7, 4, 6

// peek — perform action without modifying (useful for debugging)
numbers.stream()
    .peek(n -> System.out.println("Before filter: " + n))
    .filter(n -> n > 5)
    .peek(n -> System.out.println("After filter: " + n))
    .collect(Collectors.toList());
```

### Terminal Operations (Eager)

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// forEach — perform action on each element
numbers.stream().forEach(System.out::println);

// collect — gather into collection
List<Integer> list = numbers.stream().collect(Collectors.toList());

// count — count elements
long count = numbers.stream().filter(n -> n > 3).count();  // 2

// reduce — combine into single value
int sum = numbers.stream().reduce(0, Integer::sum);  // 15

// min / max
Optional<Integer> min = numbers.stream().min(Integer::compareTo);  // 1
Optional<Integer> max = numbers.stream().max(Integer::compareTo);  // 5

// findFirst / findAny
Optional<Integer> first = numbers.stream().findFirst();  // 1

// anyMatch / allMatch / noneMatch
boolean anyOver3 = numbers.stream().anyMatch(n -> n > 3);   // true
boolean allOver0 = numbers.stream().allMatch(n -> n > 0);   // true
boolean noneNeg = numbers.stream().noneMatch(n -> n < 0);   // true

// toArray
Integer[] array = numbers.stream().toArray(Integer[]::new);
```

> **Viva Q:** What does `peek()` do and when should it be used?
> `peek()` is an intermediate operation that performs a given action on each element as it is consumed, without modifying the stream. It is primarily used for **debugging** — to inspect elements at a certain point in the pipeline. It should not be used for side effects in production code.

---

## 2.3 The Optional Class

### What is Optional?

`Optional<T>` is a container that may or may not hold a value. It prevents `NullPointerException` by providing explicit methods to handle absence.

```java
import java.util.Optional;

public class OptionalExample {
    public static void main(String[] args) {
        // Creating Optional
        Optional<String> present = Optional.of("Hello");      // Non-null value
        Optional<String> nullable = Optional.ofNullable(null); // May be null
        Optional<String> empty = Optional.empty();             // Empty optional

        // Checking and getting value
        System.out.println(present.isPresent());  // true
        System.out.println(empty.isPresent());    // false
        System.out.println(empty.isEmpty());      // true (Java 11+)

        // get() — throws NoSuchElementException if empty
        String value = present.get();  // "Hello"

        // orElse — default value if empty
        String result = empty.orElse("Default");  // "Default"

        // orElseGet — lazy default (supplier)
        String result2 = empty.orElseGet(() -> "Computed Default");

        // orElseThrow — throw exception if empty
        // String result3 = empty.orElseThrow(() -> new RuntimeException("No value!"));

        // ifPresent — execute action if present
        present.ifPresent(v -> System.out.println("Value: " + v));

        // map — transform if present
        Optional<Integer> length = present.map(String::length);
        System.out.println(length.orElse(0));  // 5

        // filter — test value
        Optional<String> filtered = present.filter(s -> s.startsWith("H"));
        System.out.println(filtered.isPresent());  // true

        // flatMap — when mapper returns Optional
        Optional<Optional<String>> nested = present.map(s -> Optional.of(s.toUpperCase()));
        Optional<String> flat = present.flatMap(s -> Optional.of(s.toUpperCase()));  // Flattened
    }
}
```

### Optional with Streams

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

// findFirst returns Optional
Optional<String> first = names.stream()
    .filter(n -> n.startsWith("B"))
    .findFirst();

String name = first.orElse("Not found");
System.out.println(name);  // Bob

// Chained with Optional
names.stream()
    .filter(n -> n.length() > 10)
    .findFirst()
    .ifPresentOrElse(
        n -> System.out.println("Found: " + n),
        () -> System.out.println("No long names found")
    );
```

> **Viva Q:** Why was Optional introduced in Java 8?
> `Optional` was introduced to explicitly represent the possibility of a missing value, reducing `NullPointerException`. Instead of returning `null` (which callers might forget to check), methods return `Optional<T>`, forcing callers to handle both present and absent cases using `orElse()`, `ifPresent()`, or `map()`.

---

## 2.4 Lazy Processing

### How Lazy Processing Works

Intermediate operations are **not executed** when they are defined. They are **deferred** until a terminal operation triggers the pipeline.

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Nothing happens here — all intermediate operations are lazy
Stream<Integer> stream = numbers.stream()
    .filter(n -> {
        System.out.println("Filtering: " + n);
        return n % 2 == 0;
    })
    .map(n -> {
        System.out.println("Mapping: " + n);
        return n * 10;
    });

System.out.println("Pipeline defined. Nothing executed yet.");

// Terminal operation triggers the pipeline
System.out.println("Calling collect()...");
List<Integer> result = stream.collect(Collectors.toList());
// Output:
// Pipeline defined. Nothing executed yet.
// Calling collect()...
// Filtering: 1
// Filtering: 2
// Mapping: 2
// Filtering: 3
// ... (processes element by element, not operation by operation)
```

### Short-Circuit Operations

Some terminal operations can **short-circuit** — stop processing early:

```java
// findFirst — stops after finding first match
Optional<Integer> firstEven = numbers.stream()
    .filter(n -> {
        System.out.println("Checking: " + n);
        return n % 2 == 0;
    })
    .findFirst();
// Output:
// Checking: 1
// Checking: 2  ← stops here because 2 is even
```

> **Viva Q:** What is Lazy Processing in Java Streams?
> Lazy processing means intermediate operations (filter, map, sorted) are not executed when called. They only execute when a terminal operation (collect, forEach, count) triggers the entire pipeline. This enables optimizations: (1) short-circuiting (stop early when possible), (2) loop fusion (combine multiple operations into one pass), (3) skip unnecessary work for elements filtered out upstream.

---

## 2.5 Sorting a Stream

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Eve", "Bob", "Diana");

// Natural order (ascending)
names.stream().sorted().forEach(System.out::println);
// Alice, Bob, Charlie, Diana, Eve

// Reverse order (descending)
names.stream()
    .sorted(Comparator.reverseOrder())
    .forEach(System.out::println);
// Eve, Diana, Charlie, Bob, Alice

// Custom comparator: by string length
names.stream()
    .sorted(Comparator.comparingInt(String::length))
    .forEach(System.out::println);
// Bob, Eve, Alice, Diana, Charlie

// Sorting objects by field
List<Employee> employees = getEmployees();

employees.stream()
    .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
    .forEach(System.out::println);  // Highest salary first

// Multi-level sorting: by department, then by salary
employees.stream()
    .sorted(Comparator.comparing(Employee::getDepartment)
        .thenComparing(Comparator.comparingDouble(Employee::getSalary).reversed()))
    .forEach(System.out::println);
```

---

## 2.6 Saving Results Using collect()

### Common Collectors

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "Alice", "Bob");

// toList — collect into ArrayList
List<String> list = names.stream().collect(Collectors.toList());

// toSet — collect into HashSet (removes duplicates)
Set<String> set = names.stream().collect(Collectors.toSet());
System.out.println(set);  // [Alice, Bob, Charlie]

// toUnmodifiableList (Java 10+)
List<String> immutable = names.stream().collect(Collectors.toUnmodifiableList());

// toMap — collect into Map
Map<String, Integer> nameLengths = names.stream()
    .distinct()
    .collect(Collectors.toMap(
        name -> name,           // key mapper
        String::length           // value mapper
    ));
System.out.println(nameLengths);  // {Alice=5, Bob=3, Charlie=7}

// joining — concatenate strings
String joined = names.stream()
    .distinct()
    .collect(Collectors.joining(", "));
System.out.println(joined);  // Alice, Bob, Charlie

String joinedWithPrefixSuffix = names.stream()
    .distinct()
    .collect(Collectors.joining(", ", "[", "]"));
System.out.println(joinedWithPrefixSuffix);  // [Alice, Bob, Charlie]

// counting
long count = names.stream().collect(Collectors.counting());

// summarizingInt/Double
DoubleSummaryStatistics stats = employees.stream()
    .collect(Collectors.summarizingDouble(Employee::getSalary));
System.out.println("Count: " + stats.getCount());
System.out.println("Sum: " + stats.getSum());
System.out.println("Min: " + stats.getMin());
System.out.println("Max: " + stats.getMax());
System.out.println("Average: " + stats.getAverage());
```

---

## 2.7 Grouping and Partitioning Data

### groupingBy()

```java
List<Employee> employees = Arrays.asList(
    new Employee("Alice", "IT", 75000),
    new Employee("Bob", "HR", 55000),
    new Employee("Charlie", "IT", 90000),
    new Employee("Diana", "Finance", 65000),
    new Employee("Eve", "HR", 60000)
);

// Group by department
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));
// {IT=[Alice, Charlie], HR=[Bob, Eve], Finance=[Diana]}

// Group by department with count
Map<String, Long> deptCount = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment, Collectors.counting()));
// {IT=2, HR=2, Finance=1}

// Group by department with average salary
Map<String, Double> deptAvgSalary = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ));
// {IT=82500.0, HR=57500.0, Finance=65000.0}

// Group by department, then collect names
Map<String, List<String>> deptNames = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(Employee::getName, Collectors.toList())
    ));
// {IT=[Alice, Charlie], HR=[Bob, Eve], Finance=[Diana]}
```

### partitioningBy()

```java
// Partition into two groups: true / false
Map<Boolean, List<Employee>> partition = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getSalary() > 70000));

List<Employee> highPaid = partition.get(true);    // [Alice, Charlie]
List<Employee> lowPaid = partition.get(false);     // [Bob, Diana, Eve]

// Partition with count
Map<Boolean, Long> partitionCount = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getSalary() > 70000,
        Collectors.counting()
    ));
// {true=2, false=3}
```

> **Viva Q:** What is the difference between `groupingBy()` and `partitioningBy()`?
> `groupingBy()` groups elements by a classifier function into multiple groups (Map<K, List<V>>). The key can be any value. `partitioningBy()` splits elements into exactly **two groups** (true/false) based on a predicate, returning Map<Boolean, List<T>>. Partitioning is a special case of grouping.

---

## 2.8 Practical Example: Lambda Operations on Student Records

```java
import java.util.*;
import java.util.stream.*;
import java.util.function.*;

class Student {
    private String name;
    private String branch;
    private double cgpa;
    private int semester;

    public Student(String name, String branch, double cgpa, int semester) {
        this.name = name; this.branch = branch; this.cgpa = cgpa; this.semester = semester;
    }
    public String getName() { return name; }
    public String getBranch() { return branch; }
    public double getCgpa() { return cgpa; }
    public int getSemester() { return semester; }
    public String toString() { return name + "(" + branch + ", CGPA:" + cgpa + ", Sem:" + semester + ")"; }
}

public class LambdaOperations {
    public static void main(String[] args) {
        List<Student> students = Arrays.asList(
            new Student("Alice", "CSE", 9.2, 6),
            new Student("Bob", "ECE", 7.8, 4),
            new Student("Charlie", "CSE", 8.5, 6),
            new Student("Diana", "ME", 8.0, 4),
            new Student("Eve", "CSE", 9.5, 8),
            new Student("Frank", "ECE", 7.2, 6),
            new Student("Grace", "CSE", 8.8, 4),
            new Student("Hank", "ME", 6.5, 8)
        );

        // 1. Functional interfaces demo
        Predicate<Student> isCSE = s -> s.getBranch().equals("CSE");
        Function<Student, String> getName = Student::getName;
        Consumer<Student> printStudent = s -> System.out.println("  " + s);
        Supplier<String> header = () -> "=== Student Report ===";

        System.out.println(header.get());

        // 2. Filter + forEach (using Predicate + Consumer)
        System.out.println("\nCSE Students:");
        students.stream().filter(isCSE).forEach(printStudent);

        // 3. Map: extract names of top students (CGPA > 8.5)
        System.out.println("\nTop Students (CGPA > 8.5):");
        List<String> topNames = students.stream()
            .filter(s -> s.getCgpa() > 8.5)
            .map(getName)
            .sorted()
            .collect(Collectors.toList());
        System.out.println(topNames);

        // 4. Optional: Find student with highest CGPA
        Optional<Student> topper = students.stream()
            .max(Comparator.comparingDouble(Student::getCgpa));
        topper.ifPresent(s -> System.out.println("\nTopper: " + s));

        // 5. groupingBy: Group by branch
        System.out.println("\nGrouped by Branch:");
        Map<String, List<Student>> byBranch = students.stream()
            .collect(Collectors.groupingBy(Student::getBranch));
        byBranch.forEach((branch, studs) -> {
            System.out.println(branch + ":");
            studs.forEach(printStudent);
        });

        // 6. partitioningBy: CGPA >= 8 vs < 8
        System.out.println("\nPartitioned by CGPA >= 8:");
        Map<Boolean, List<String>> partition = students.stream()
            .collect(Collectors.partitioningBy(
                s -> s.getCgpa() >= 8.0,
                Collectors.mapping(Student::getName, Collectors.toList())
            ));
        System.out.println("CGPA >= 8: " + partition.get(true));
        System.out.println("CGPA < 8: " + partition.get(false));

        // 7. Branch-wise average CGPA
        System.out.println("\nBranch-wise Average CGPA:");
        students.stream()
            .collect(Collectors.groupingBy(Student::getBranch,
                Collectors.averagingDouble(Student::getCgpa)))
            .forEach((branch, avg) ->
                System.out.printf("  %s: %.2f%n", branch, avg));

        // 8. Collecting into joined string
        String allNames = students.stream()
            .map(Student::getName)
            .collect(Collectors.joining(", "));
        System.out.println("\nAll Names: " + allNames);

        // 9. Reduce: sum of all CGPAs
        double cgpaSum = students.stream()
            .mapToDouble(Student::getCgpa)
            .reduce(0, Double::sum);
        System.out.println("\nTotal CGPA sum: " + cgpaSum);
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| map() | Transforms each element; `map(Employee::getName)` extracts names; `mapToDouble()` for primitives |
| flatMap() | Flattens nested structures; `flatMap(Collection::stream)` merges nested lists |
| Stream Operations | Intermediate (lazy): filter, map, sorted, distinct, limit, skip, peek; Terminal (eager): collect, forEach, reduce, count, min, max |
| Optional | Container for nullable values; `orElse()`, `ifPresent()`, `map()`; prevents NPE |
| Lazy Processing | Intermediate ops deferred until terminal op; enables short-circuiting and loop fusion |
| sorted() | Natural order, reverse, custom Comparator; `Comparator.comparing()`, `thenComparing()` |
| collect() | `toList()`, `toSet()`, `toMap()`, `joining()`, `counting()`, `summarizing()` |
| groupingBy() | Group elements by classifier into Map<K, List<V>>; supports downstream collectors |
| partitioningBy() | Split into two groups (true/false) based on Predicate; special case of grouping |
| Functional Interfaces | `Predicate<T>` (test), `Function<T,R>` (apply), `Consumer<T>` (accept), `Supplier<T>` (get) |
