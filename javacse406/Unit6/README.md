# Unit 6: Concurrency, Localization, and Multi-Threading

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Thread** | A lightweight unit of execution within a process. A Java program can run multiple threads concurrently. |
| **Multi-Threading** | The ability to execute multiple threads simultaneously within a single process, enabling concurrent task execution. |
| **Thread Lifecycle** | The states a thread transitions through: NEW → RUNNABLE → RUNNING → BLOCKED/WAITING → TERMINATED. |
| **Runnable** | A functional interface with `void run()` method. Used to define a task that a thread can execute. Does not return a result. |
| **Callable** | A functional interface with `V call()` method. Like Runnable but can return a result and throw checked exceptions. |
| **ExecutorService** | A framework for managing and executing threads from a thread pool. Decouples task submission from execution details. |
| **Future** | An object representing the result of an asynchronous computation. Use `get()` to retrieve the result (blocks until ready). |
| **Fork-Join Framework** | A framework for parallel processing that recursively breaks a task into smaller subtasks (fork), executes them, and combines results (join). |
| **RecursiveTask** | A ForkJoinTask subclass that returns a result. Override `compute()` to define the fork-join logic. |
| **RecursiveAction** | A ForkJoinTask subclass that does not return a result (void). Used for tasks with side effects. |
| **Synchronization** | The mechanism of controlling access to shared resources by multiple threads to prevent data inconsistency. Uses `synchronized` keyword. |
| **Locale** | A class representing a specific geographical, political, or cultural region. Defined by language and country codes (e.g., `en_US`, `hi_IN`). |
| **ResourceBundle** | A class that loads locale-specific resources (strings, messages) from properties files. Enables internationalization (i18n). |
| **Internationalization (i18n)** | The process of designing software so it can be adapted to different languages and regions without code changes. |
| **Localization (L10n)** | The process of adapting an internationalized application for a specific locale by providing locale-specific resources. |

---

## 6.1 Overview of Multi-Threading

### What is Multi-Threading?

Multi-threading allows a Java program to execute multiple threads concurrently, utilizing CPU cores efficiently.

```
Single Thread:     Task A ──────→ Task B ──────→ Task C ──────→

Multi-Thread:      Task A ──────→
                   Task B ──────→     (parallel execution)
                   Task C ──────→
```

### Thread Lifecycle

```
      ┌──────────┐
      │   NEW    │  (Thread created, not started)
      └────┬─────┘
           │ start()
      ┌────▼─────┐
      │ RUNNABLE │  (Ready to run, waiting for CPU)
      └────┬─────┘
           │ CPU assigned
      ┌────▼─────┐
      │ RUNNING  │  (Executing run() method)
      └──┬───┬───┘
         │   │
    sleep/│   │ run() completes
    wait  │   │
  ┌──────▼┐  │
  │BLOCKED│  │
  │/WAIT  │  │
  └──────┬┘  │
         │   │
    notify/  │
    timeout  │
         │   │
      ┌──▼───▼───┐
      │TERMINATED│  (Thread finished)
      └──────────┘
```

---

## 6.2 Creating Threads

### Method 1: Extending Thread Class

```java
class MyThread extends Thread {
    private String taskName;

    public MyThread(String taskName) {
        this.taskName = taskName;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(taskName + " - Count: " + i +
                " [" + Thread.currentThread().getName() + "]");
            try {
                Thread.sleep(500);  // Pause 500ms
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

public class ThreadExample {
    public static void main(String[] args) {
        MyThread t1 = new MyThread("Task-A");
        MyThread t2 = new MyThread("Task-B");
        t1.start();  // Start thread (calls run())
        t2.start();  // Both run concurrently
    }
}
```

### Method 2: Implementing Runnable Interface

```java
class MyRunnable implements Runnable {
    private String taskName;

    public MyRunnable(String taskName) {
        this.taskName = taskName;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(taskName + " - " + i);
            try { Thread.sleep(300); } catch (InterruptedException e) { }
        }
    }
}

public class RunnableExample {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyRunnable("Download"));
        Thread t2 = new Thread(new MyRunnable("Upload"));
        t1.start();
        t2.start();

        // Lambda (preferred for simple tasks)
        Thread t3 = new Thread(() -> {
            System.out.println("Lambda thread running!");
        });
        t3.start();
    }
}
```

### Thread vs Runnable

| Feature | extends Thread | implements Runnable |
|---------|---------------|-------------------|
| Inheritance | Cannot extend other class | Can extend other class |
| Reusability | Less reusable | More reusable |
| Resource sharing | Harder | Easier |
| Preferred | No | Yes (preferred) |

> **Viva Q:** Why is implementing Runnable preferred over extending Thread?
> (1) Java supports single inheritance — extending `Thread` prevents extending any other class. Implementing `Runnable` allows the class to extend another class. (2) `Runnable` separates the task from the thread mechanism, promoting better design. (3) Same Runnable instance can be shared by multiple threads for resource sharing.

---

## 6.3 Thread Synchronization

### The Problem — Race Condition

```java
class Counter {
    private int count = 0;

    public void increment() {
        count++;  // NOT atomic: read → increment → write
    }

    public int getCount() { return count; }
}

// Without synchronization — race condition!
Counter counter = new Counter();
Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });
Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });
t1.start(); t2.start();
t1.join(); t2.join();
System.out.println("Count: " + counter.getCount());  // May NOT be 20000!
```

### The Solution — Synchronized

```java
class SyncCounter {
    private int count = 0;

    // Synchronized method — only one thread at a time
    public synchronized void increment() {
        count++;
    }

    // Synchronized block — more granular
    public void incrementBlock() {
        synchronized (this) {
            count++;
        }
    }

    public int getCount() { return count; }
}
```

### Thread Methods

| Method | Description |
|--------|-------------|
| `start()` | Start thread execution |
| `run()` | Define thread task (do NOT call directly) |
| `sleep(ms)` | Pause thread for specified milliseconds |
| `join()` | Wait for thread to finish |
| `yield()` | Hint to scheduler to give up CPU |
| `isAlive()` | Check if thread is still running |
| `setPriority(n)` | Set thread priority (1-10) |
| `setDaemon(true)` | Mark as daemon thread |
| `interrupt()` | Interrupt a sleeping/waiting thread |

> **Viva Q:** What is synchronization and why is it needed?
> Synchronization controls the access of multiple threads to shared resources. Without it, concurrent threads can read/write shared data simultaneously, causing **race conditions** (inconsistent or corrupt data). The `synchronized` keyword ensures only one thread executes a critical section at a time.

---

## 6.4 ExecutorService and Thread Pools

### What is ExecutorService?

`ExecutorService` manages a pool of threads, handling thread creation, scheduling, and lifecycle.

```java
import java.util.concurrent.*;

public class ExecutorExample {
    public static void main(String[] args) throws Exception {
        // Fixed thread pool — reuses a fixed number of threads
        ExecutorService executor = Executors.newFixedThreadPool(3);

        // Submit Runnable tasks
        for (int i = 1; i <= 5; i++) {
            final int taskId = i;
            executor.submit(() -> {
                System.out.println("Task " + taskId + " running on " +
                    Thread.currentThread().getName());
                try { Thread.sleep(1000); } catch (InterruptedException e) { }
            });
        }

        // Submit Callable task (returns result)
        Future<Integer> future = executor.submit(() -> {
            Thread.sleep(2000);
            return 42;
        });

        System.out.println("Waiting for result...");
        Integer result = future.get();  // Blocks until result is ready
        System.out.println("Result: " + result);

        // Shutdown
        executor.shutdown();  // No new tasks; finish existing
        executor.awaitTermination(10, TimeUnit.SECONDS);
        System.out.println("All tasks completed.");
    }
}
```

### Types of Thread Pools

```java
// Fixed size — exact number of threads
ExecutorService fixed = Executors.newFixedThreadPool(4);

// Cached — creates threads as needed, reuses idle ones
ExecutorService cached = Executors.newCachedThreadPool();

// Single thread — one thread, tasks execute sequentially
ExecutorService single = Executors.newSingleThreadExecutor();

// Scheduled — schedule tasks with delay or period
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(2);
scheduled.schedule(() -> System.out.println("Delayed"), 3, TimeUnit.SECONDS);
scheduled.scheduleAtFixedRate(() -> System.out.println("Periodic"), 0, 2, TimeUnit.SECONDS);
```

### Callable and Future

```java
import java.util.concurrent.*;
import java.util.*;

public class CallableExample {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        // Submit multiple Callable tasks
        List<Future<String>> futures = new ArrayList<>();
        for (int i = 1; i <= 5; i++) {
            final int taskId = i;
            Future<String> future = executor.submit(() -> {
                Thread.sleep(1000);
                return "Result from Task " + taskId;
            });
            futures.add(future);
        }

        // Collect results
        for (Future<String> f : futures) {
            System.out.println(f.get());  // Blocks until result ready
        }

        // invokeAll — submit all and wait for all
        List<Callable<Integer>> tasks = Arrays.asList(
            () -> { Thread.sleep(1000); return 10; },
            () -> { Thread.sleep(500); return 20; },
            () -> { Thread.sleep(1500); return 30; }
        );
        List<Future<Integer>> results = executor.invokeAll(tasks);
        int total = results.stream().mapToInt(f -> {
            try { return f.get(); } catch (Exception e) { return 0; }
        }).sum();
        System.out.println("Total: " + total);  // 60

        executor.shutdown();
    }
}
```

> **Viva Q:** What is the difference between Runnable and Callable?
> `Runnable` has `void run()` — cannot return a result or throw checked exceptions. `Callable<V>` has `V call()` — can return a result and throw checked exceptions. Use `Callable` with `ExecutorService.submit()` which returns a `Future<V>` to retrieve the result.

---

## 6.5 Fork-Join Framework

### What is Fork-Join?

The Fork-Join framework recursively breaks a large task into smaller subtasks, processes them in parallel, and combines the results.

```
             Large Task
            /          \
         Fork           Fork
        /    \         /    \
   SubTask  SubTask SubTask SubTask
      |        |       |       |
    Result   Result  Result  Result
       \      /         \     /
        Join              Join
          \              /
           Final Result
```

### RecursiveTask (Returns Result)

```java
import java.util.concurrent.*;

public class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 1000;
    private long[] array;
    private int start, end;

    public SumTask(long[] array, int start, int end) {
        this.array = array;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        int length = end - start;

        // Base case: small enough to compute directly
        if (length <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) {
                sum += array[i];
            }
            return sum;
        }

        // Fork: split into two subtasks
        int mid = start + length / 2;
        SumTask leftTask = new SumTask(array, start, mid);
        SumTask rightTask = new SumTask(array, mid, end);

        leftTask.fork();  // Execute left in another thread
        long rightResult = rightTask.compute();  // Execute right in current thread
        long leftResult = leftTask.join();       // Wait for left to finish

        return leftResult + rightResult;  // Combine results
    }

    public static void main(String[] args) {
        int size = 10_000_000;
        long[] array = new long[size];
        for (int i = 0; i < size; i++) array[i] = i + 1;

        ForkJoinPool pool = new ForkJoinPool();
        SumTask task = new SumTask(array, 0, size);

        long start = System.currentTimeMillis();
        long result = pool.invoke(task);
        long time = System.currentTimeMillis() - start;

        System.out.println("Sum: " + result);
        System.out.println("Time: " + time + "ms");
        System.out.println("Parallelism: " + pool.getParallelism());
    }
}
```

### RecursiveAction (No Return Value)

```java
import java.util.concurrent.*;

public class SortAction extends RecursiveAction {
    private int[] array;
    private int start, end;
    private static final int THRESHOLD = 1000;

    public SortAction(int[] array, int start, int end) {
        this.array = array; this.start = start; this.end = end;
    }

    @Override
    protected void compute() {
        if (end - start <= THRESHOLD) {
            java.util.Arrays.sort(array, start, end);  // Direct sort
        } else {
            int mid = (start + end) / 2;
            SortAction left = new SortAction(array, start, mid);
            SortAction right = new SortAction(array, mid, end);
            invokeAll(left, right);  // Fork both and wait
            merge(array, start, mid, end);
        }
    }

    private void merge(int[] arr, int start, int mid, int end) {
        int[] temp = java.util.Arrays.copyOfRange(arr, start, end);
        int i = 0, j = mid - start, k = start;
        while (i < mid - start && j < end - start) {
            arr[k++] = temp[i] <= temp[j] ? temp[i++] : temp[j++];
        }
        while (i < mid - start) arr[k++] = temp[i++];
        while (j < end - start) arr[k++] = temp[j++];
    }
}
```

> **Viva Q:** What is the Fork-Join Framework and when should it be used?
> Fork-Join is a framework for parallel processing of divide-and-conquer tasks. **Fork** splits a task into subtasks; **Join** combines their results. Use it when: (1) the task can be recursively divided, (2) subtasks are independent, (3) the dataset is large enough to benefit from parallelism. It uses work-stealing: idle threads steal tasks from busy threads.

---

## 6.6 Localization and Internationalization

### Setting Locale

```java
import java.util.Locale;

public class LocaleExample {
    public static void main(String[] args) {
        // Get default locale
        Locale defaultLocale = Locale.getDefault();
        System.out.println("Default: " + defaultLocale);  // en_IN

        // Predefined locales
        Locale us = Locale.US;           // en_US
        Locale france = Locale.FRANCE;   // fr_FR
        Locale japan = Locale.JAPAN;     // ja_JP

        // Create custom locale
        Locale india = new Locale("hi", "IN");  // Hindi, India
        Locale hindi = Locale.forLanguageTag("hi-IN");  // Java 7+

        // Locale information
        System.out.println("Language: " + india.getLanguage());        // hi
        System.out.println("Country: " + india.getCountry());          // IN
        System.out.println("Display Language: " + india.getDisplayLanguage());  // Hindi
        System.out.println("Display Country: " + india.getDisplayCountry());    // India

        // Set default locale
        Locale.setDefault(new Locale("hi", "IN"));
    }
}
```

### ResourceBundle — Loading Locale-Specific Resources

**Step 1: Create Properties Files**

```properties
# messages.properties (default — English)
greeting=Hello
farewell=Goodbye
welcome=Welcome, {0}!
```

```properties
# messages_hi_IN.properties (Hindi)
greeting=नमस्ते
farewell=अलविदा
welcome=स्वागत है, {0}!
```

```properties
# messages_fr_FR.properties (French)
greeting=Bonjour
farewell=Au revoir
welcome=Bienvenue, {0}!
```

**Step 2: Load and Use ResourceBundle**

```java
import java.util.*;
import java.text.MessageFormat;

public class I18NExample {
    public static void main(String[] args) {
        // Load bundle for different locales
        Locale english = Locale.US;
        Locale hindi = new Locale("hi", "IN");
        Locale french = Locale.FRANCE;

        ResourceBundle enBundle = ResourceBundle.getBundle("messages", english);
        ResourceBundle hiBundle = ResourceBundle.getBundle("messages", hindi);
        ResourceBundle frBundle = ResourceBundle.getBundle("messages", french);

        // Use bundles
        System.out.println("English: " + enBundle.getString("greeting"));  // Hello
        System.out.println("Hindi: " + hiBundle.getString("greeting"));    // नमस्ते
        System.out.println("French: " + frBundle.getString("greeting"));   // Bonjour

        // MessageFormat for parameterized messages
        String pattern = enBundle.getString("welcome");
        String message = MessageFormat.format(pattern, "Alice");
        System.out.println(message);  // Welcome, Alice!

        // List all keys
        Enumeration<String> keys = enBundle.getKeys();
        while (keys.hasMoreElements()) {
            String key = keys.nextElement();
            System.out.println(key + " = " + enBundle.getString(key));
        }
    }
}
```

### Number and Currency Formatting

```java
import java.text.NumberFormat;
import java.util.Locale;

public class NumberFormatExample {
    public static void main(String[] args) {
        double amount = 1234567.89;

        // Number formatting by locale
        System.out.println("US: " + NumberFormat.getInstance(Locale.US).format(amount));
        // 1,234,567.89

        System.out.println("Germany: " + NumberFormat.getInstance(Locale.GERMANY).format(amount));
        // 1.234.567,89

        System.out.println("India: " + NumberFormat.getInstance(new Locale("en", "IN")).format(amount));
        // 12,34,567.89

        // Currency formatting
        System.out.println("USD: " + NumberFormat.getCurrencyInstance(Locale.US).format(amount));
        // $1,234,567.89

        System.out.println("EUR: " + NumberFormat.getCurrencyInstance(Locale.FRANCE).format(amount));
        // 1 234 567,89 €

        System.out.println("INR: " + NumberFormat.getCurrencyInstance(new Locale("en", "IN")).format(amount));
        // ₹12,34,567.89
    }
}
```

> **Viva Q:** What is the difference between Internationalization (i18n) and Localization (L10n)?
> **Internationalization (i18n)** is the process of designing an application so it CAN be adapted to different languages and regions — using ResourceBundle, Locale, and parameterized messages in code. **Localization (L10n)** is the process of actually ADAPTING the application for a specific locale — creating properties files with translated strings, formatting numbers/dates per locale. i18n is done by developers; L10n is done by translators.

---

## 6.7 Practical Example: Multi-Threaded Download Simulator

```java
import java.util.concurrent.*;
import java.util.*;

public class DownloadSimulator {

    // Callable task: simulates downloading a file
    static class DownloadTask implements Callable<String> {
        private String fileName;
        private int fileSize;  // in MB

        public DownloadTask(String fileName, int fileSize) {
            this.fileName = fileName;
            this.fileSize = fileSize;
        }

        @Override
        public String call() throws Exception {
            System.out.println("⬇ Starting download: " + fileName +
                " (" + fileSize + " MB) on " + Thread.currentThread().getName());

            // Simulate download time (100ms per MB)
            for (int i = 0; i <= 100; i += 20) {
                Thread.sleep(fileSize * 20L);
                System.out.println("  " + fileName + ": " + i + "% complete");
            }

            return fileName + " downloaded successfully (" + fileSize + " MB)";
        }
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== Multi-Threaded Download Manager ===\n");

        // Create thread pool with 3 threads
        ExecutorService executor = Executors.newFixedThreadPool(3);

        // Create download tasks
        List<Callable<String>> downloads = Arrays.asList(
            new DownloadTask("movie.mp4", 5),
            new DownloadTask("song.mp3", 1),
            new DownloadTask("document.pdf", 2),
            new DownloadTask("image.png", 1),
            new DownloadTask("archive.zip", 3)
        );

        long startTime = System.currentTimeMillis();

        // Submit all tasks and get futures
        List<Future<String>> futures = executor.invokeAll(downloads);

        // Print results
        System.out.println("\n=== Download Results ===");
        for (Future<String> future : futures) {
            System.out.println("✅ " + future.get());
        }

        long totalTime = System.currentTimeMillis() - startTime;
        System.out.println("\nTotal time: " + totalTime + "ms");
        System.out.println("(Sequential would take: " + (5+1+2+1+3) * 2000L + "ms)");

        executor.shutdown();
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Thread | Lightweight execution unit; states: NEW → RUNNABLE → RUNNING → BLOCKED → TERMINATED |
| Creating Threads | `extends Thread` (less flexible) or `implements Runnable` (preferred); use lambda for simple tasks |
| Synchronization | `synchronized` keyword prevents race conditions on shared data; locks ensure mutual exclusion |
| Thread Methods | `start()`, `sleep(ms)`, `join()`, `yield()`, `isAlive()`, `interrupt()` |
| ExecutorService | Thread pool management; `newFixedThreadPool()`, `newCachedThreadPool()`, `newSingleThreadExecutor()` |
| Callable & Future | `Callable<V>` returns result via `Future.get()`; unlike `Runnable` (void) |
| Fork-Join | Divide-and-conquer parallelism; `RecursiveTask` (returns result), `RecursiveAction` (void); work-stealing |
| Locale | `new Locale("en", "US")`; `Locale.getDefault()`; language + country identification |
| ResourceBundle | Properties files per locale; `getBundle("messages", locale)`; `getString(key)` |
| i18n vs L10n | i18n = design for multiple locales (developer); L10n = adapt for a specific locale (translator) |
| Number Formatting | `NumberFormat.getInstance(locale)`; `getCurrencyInstance(locale)` for currency |
