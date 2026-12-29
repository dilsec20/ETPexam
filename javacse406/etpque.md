# CSE406: Advanced Java Programming — ETP Question Paper & Solutions

> **Instructions:**
> 1. Attempt only the question allocated by the neutral examiner from the questions given below. Attempting any other question may lead to cancellation of the examination.
> 2. Submit the question paper along with the answer sheet to the invigilator before leaving the examination hall/lab.
> 3. Fill in all required details on the exam sheet (Registration No., Signature, Question No., Neutral Examiner Name & UID, Invigilator Name & UID).

## Table of Contents

- [Q1. Library Task Scheduler using ExecutorService and Callable](#q1-library-task-scheduler-using-executorservice-and-callable)
- [Q2. Product Inventory Management using Builder Pattern and Streams](#q2-product-inventory-management-using-builder-pattern-and-streams)
- [Q3. Course Registration System using JDBC](#q3-course-registration-system-using-jdbc)
- [Q4. Number Statistics using Streams and Parallel Processing](#q4-number-statistics-using-streams-and-parallel-processing)
- [Q5. Student Grade Calculator using Java Swing and Event Handling](#q5-student-grade-calculator-using-java-swing-and-event-handling)
- [Q6. Parallel Matrix Row Sum using RecursiveTask](#q6-parallel-matrix-row-sum-using-recursivetask)
- [Q7. Online Feedback Form using JSP](#q7-online-feedback-form-using-jsp)
- [Q8. Employee Attendance Analyzer using Lambda Expressions and Streams](#q8-employee-attendance-analyzer-using-lambda-expressions-and-streams)
- [Q9. Text File Search and Backup using NIO.2](#q9-text-file-search-and-backup-using-nio2)
- [Q10. Bank Account Management using JDBC](#q10-bank-account-management-using-jdbc)

---

## Q1. Library Task Scheduler using ExecutorService and Callable

**Problem Statement:**
Develop a Java application to execute library-related tasks concurrently.

**Requirements:**
1. Create a `Runnable` task that displays the details of a book being processed.
2. Create a `Callable` task that calculates and returns the fine for a given number of overdue days (use a fixed fine of ₹5 per day).
3. Use an `ExecutorService` with a fixed thread pool to submit at least three tasks.
4. Retrieve the fine calculation result using a `Future` object.
5. Display the task details, returned fine, and completion messages.
6. Shut down the `ExecutorService` after all tasks are completed.

### Solution (`LibraryTaskScheduler.java`)

```java
import java.util.concurrent.*;

class BookProcessingTask implements Runnable {
    private final int bookId;
    private final String title;
    private final String author;

    public BookProcessingTask(int bookId, String title, String author) {
        this.bookId = bookId;
        this.title = title;
        this.author = author;
    }

    @Override
    public void run() {
        String threadName = Thread.currentThread().getName();
        System.out.println("[" + threadName + "] Processing Book -> ID: " + bookId
                + ", Title: \"" + title + "\", Author: " + author);
        try {
            Thread.sleep(500); // Simulate processing time
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            System.out.println("[" + threadName + "] Task interrupted for book ID: " + bookId);
            return;
        }
        System.out.println("[" + threadName + "] Completed processing Book ID: " + bookId);
    }
}

class FineCalculationTask implements Callable<Integer> {
    private static final int FINE_PER_DAY = 5;
    private final String memberName;
    private final int overdueDays;

    public FineCalculationTask(String memberName, int overdueDays) {
        this.memberName = memberName;
        this.overdueDays = overdueDays;
    }

    @Override
    public Integer call() throws Exception {
        String threadName = Thread.currentThread().getName();
        System.out.println("[" + threadName + "] Calculating fine for " + memberName
                + " (" + overdueDays + " overdue days)...");
        Thread.sleep(600); // Simulate calculation time
        int totalFine = overdueDays * FINE_PER_DAY;
        System.out.println("[" + threadName + "] Fine calculation completed for " + memberName);
        return totalFine;
    }
}

public class LibraryTaskScheduler {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        try {
            Runnable bookTask1 = new BookProcessingTask(101, "Effective Java", "Joshua Bloch");
            Runnable bookTask2 = new BookProcessingTask(102, "Clean Code", "Robert C. Martin");
            Callable<Integer> fineTask1 = new FineCalculationTask("Aarav Sharma", 7);
            Callable<Integer> fineTask2 = new FineCalculationTask("Diya Patel", 4);

            // Submit Runnable and Callable tasks
            Future<?> f1 = executor.submit(bookTask1);
            Future<?> f2 = executor.submit(bookTask2);
            Future<Integer> fineFuture1 = executor.submit(fineTask1);
            Future<Integer> fineFuture2 = executor.submit(fineTask2);

            // Retrieve Callable results using Future
            Integer fine1 = fineFuture1.get();
            Integer fine2 = fineFuture2.get();

            // Wait for Runnable tasks to complete
            f1.get();
            f2.get();

            System.out.println("\n--- Returned Callable Results ---");
            System.out.println("Fine for Aarav Sharma (7 days @ Rs.5/day): Rs." + fine1);
            System.out.println("Fine for Diya Patel (4 days @ Rs.5/day): Rs." + fine2);
            System.out.println("All library tasks completed successfully.");

        } catch (InterruptedException | ExecutionException e) {
            System.out.println("Error executing tasks: " + e.getMessage());
            Thread.currentThread().interrupt();
        } finally {
            executor.shutdown();
            try {
                if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                    executor.shutdownNow();
                }
            } catch (InterruptedException e) {
                executor.shutdownNow();
                Thread.currentThread().interrupt();
            }
            System.out.println("ExecutorService has been shut down.");
        }
    }
}
```

### How to Run
```bash
javac LibraryTaskScheduler.java
java LibraryTaskScheduler
```

### Sample Output
```text
[pool-1-thread-1] Processing Book -> ID: 101, Title: "Effective Java", Author: Joshua Bloch
[pool-1-thread-2] Processing Book -> ID: 102, Title: "Clean Code", Author: Robert C. Martin
[pool-1-thread-3] Calculating fine for Aarav Sharma (7 overdue days)...
[pool-1-thread-1] Completed processing Book ID: 101
[pool-1-thread-1] Calculating fine for Diya Patel (4 overdue days)...
[pool-1-thread-2] Completed processing Book ID: 102
[pool-1-thread-3] Fine calculation completed for Aarav Sharma
[pool-1-thread-1] Fine calculation completed for Diya Patel

--- Returned Callable Results ---
Fine for Aarav Sharma (7 days @ Rs.5/day): Rs.35
Fine for Diya Patel (4 days @ Rs.5/day): Rs.20
All library tasks completed successfully.
ExecutorService has been shut down.
```

---

## Q2. Product Inventory Management using Builder Pattern and Streams

**Problem Statement:**
Develop a Java application to manage product records using the Builder design pattern and Java Stream API.

**Requirements:**
1. Create a `Product` class containing Product ID, Name, Category, and Price.
2. Implement the Builder pattern to create `Product` objects.
3. Store at least six product records in an `ArrayList`.
4. Use a Stream pipeline to filter products whose price is greater than ₹2,000.
5. Use `map()` to extract product names and `sorted()` to arrange them alphabetically.
6. Use `Collectors.groupingBy()` to group products by category.

### Solution (`ProductInventoryManagement.java`)

```java
import java.util.*;
import java.util.stream.Collectors;

class Product {
    private final int productId;
    private final String name;
    private final String category;
    private final double price;

    private Product(Builder builder) {
        this.productId = builder.productId;
        this.name = builder.name;
        this.category = builder.category;
        this.price = builder.price;
    }

    public int getProductId() { return productId; }
    public String getName() { return name; }
    public String getCategory() { return category; }
    public double getPrice() { return price; }

    @Override
    public String toString() {
        return String.format("Product{ID=%d, Name='%s', Category='%s', Price=Rs.%.2f}",
                productId, name, category, price);
    }

    // Static inner Builder class
    public static class Builder {
        private int productId;
        private String name;
        private String category;
        private double price;

        public Builder setProductId(int productId) {
            this.productId = productId;
            return this;
        }

        public Builder setName(String name) {
            this.name = name;
            return this;
        }

        public Builder setCategory(String category) {
            this.category = category;
            return this;
        }

        public Builder setPrice(double price) {
            this.price = price;
            return this;
        }

        public Product build() {
            return new Product(this);
        }
    }
}

public class ProductInventoryManagement {
    public static void main(String[] args) {
        List<Product> products = new ArrayList<>();

        products.add(new Product.Builder().setProductId(1).setName("Laptop Stand").setCategory("Accessories").setPrice(1850).build());
        products.add(new Product.Builder().setProductId(2).setName("Mechanical Keyboard").setCategory("Electronics").setPrice(4500).build());
        products.add(new Product.Builder().setProductId(3).setName("Wireless Mouse").setCategory("Electronics").setPrice(1200).build());
        products.add(new Product.Builder().setProductId(4).setName("Office Chair").setCategory("Furniture").setPrice(7999).build());
        products.add(new Product.Builder().setProductId(5).setName("Desk Lamp").setCategory("Furniture").setPrice(2400).build());
        products.add(new Product.Builder().setProductId(6).setName("External SSD").setCategory("Electronics").setPrice(6200).build());
        products.add(new Product.Builder().setProductId(7).setName("Backpack").setCategory("Accessories").setPrice(2100).build());

        // 1. Display all products
        System.out.println("=== All Products ===");
        products.forEach(System.out::println);

        // 2. Filter products with price > 2000
        System.out.println("\n=== Products with Price > Rs.2,000 ===");
        List<Product> expensiveProducts = products.stream()
                .filter(p -> p.getPrice() > 2000)
                .collect(Collectors.toList());
        expensiveProducts.forEach(System.out::println);

        // 3. Extract product names using map() and sort alphabetically
        System.out.println("\n=== Sorted Product Names (Price > Rs.2,000) ===");
        List<String> sortedNames = expensiveProducts.stream()
                .map(Product::getName)
                .sorted()
                .collect(Collectors.toList());
        sortedNames.forEach(System.out::println);

        // 4. Group products by category
        System.out.println("\n=== Products Grouped by Category ===");
        Map<String, List<Product>> groupedByCategory = products.stream()
                .collect(Collectors.groupingBy(Product::getCategory));

        groupedByCategory.forEach((category, list) -> {
            System.out.println("Category: " + category);
            list.forEach(p -> System.out.println("  - " + p));
        });
    }
}
```

### How to Run
```bash
javac ProductInventoryManagement.java
java ProductInventoryManagement
```

---

## Q3. Course Registration System using JDBC

**Problem Statement:**
Develop a Java application to manage student course registration details using JDBC and MySQL.

**Requirements:**
1. Create a `CourseRegistration` table containing Registration ID, Student Name, Course Name, and Semester.
2. Establish a database connection using an appropriate JDBC driver.
3. Insert at least two course-registration records into the table.
4. Retrieve and display all registration records using a `SELECT` query.
5. Update the course name of a registration using its Registration ID.
6. Delete a registration record using its Registration ID and display suitable success or error messages.

### SQL Setup
```sql
CREATE DATABASE IF NOT EXISTS university_db;
USE university_db;

CREATE TABLE IF NOT EXISTS CourseRegistration (
    reg_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    course_name VARCHAR(100) NOT NULL,
    semester INT NOT NULL
);
```

### Solution (`CourseRegistrationJDBC.java`)

```java
import java.sql.*;

public class CourseRegistrationJDBC {
    private static final String URL = "jdbc:mysql://localhost:3306/university_db";
    private static final String USER = "root";
    private static final String PASSWORD = "your_password"; // Replace with your MySQL password

    public static void main(String[] args) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            System.out.println("MySQL JDBC Driver not found: " + e.getMessage());
            return;
        }

        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD)) {
            System.out.println("Connected to MySQL database successfully!\n");

            // 1. Ensure table exists
            createTable(conn);

            // 2. Insert at least two records
            insertRecord(conn, 1001, "Rohan Verma", "Java Programming", 4);
            insertRecord(conn, 1002, "Sneha Nair", "Database Systems", 4);
            insertRecord(conn, 1003, "Kabir Singh", "Computer Networks", 5);

            // 3. Select and display all records
            System.out.println("\n--- All Course Registrations (After INSERT) ---");
            displayAllRecords(conn);

            // 4. Update course name by Registration ID
            System.out.println("\n--- Updating Course Name for Reg ID 1001 ---");
            updateCourseName(conn, 1001, "Advanced Java Programming");

            System.out.println("\n--- All Course Registrations (After UPDATE) ---");
            displayAllRecords(conn);

            // 5. Delete a record by Registration ID
            System.out.println("\n--- Deleting Record for Reg ID 1003 ---");
            deleteRecord(conn, 1003);

            System.out.println("\n--- Deleting Non-Existent Record (Reg ID 9999) ---");
            deleteRecord(conn, 9999);

            System.out.println("\n--- Final Course Registrations (After DELETE) ---");
            displayAllRecords(conn);

        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }

    private static void createTable(Connection conn) throws SQLException {
        String sql = "CREATE TABLE IF NOT EXISTS CourseRegistration ("
                + "reg_id INT PRIMARY KEY, "
                + "student_name VARCHAR(100) NOT NULL, "
                + "course_name VARCHAR(100) NOT NULL, "
                + "semester INT NOT NULL)";
        try (Statement stmt = conn.createStatement()) {
            stmt.executeUpdate(sql);
        }
    }

    private static void insertRecord(Connection conn, int regId, String studentName,
                                     String courseName, int semester) {
        String sql = "INSERT INTO CourseRegistration (reg_id, student_name, course_name, semester) "
                + "VALUES (?, ?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, regId);
            ps.setString(2, studentName);
            ps.setString(3, courseName);
            ps.setInt(4, semester);
            int rows = ps.executeUpdate();
            if (rows > 0) {
                System.out.println("Inserted record for Reg ID: " + regId);
            }
        } catch (SQLException e) {
            System.out.println("Failed to insert Reg ID " + regId + ": " + e.getMessage());
        }
    }

    private static void displayAllRecords(Connection conn) throws SQLException {
        String sql = "SELECT reg_id, student_name, course_name, semester FROM CourseRegistration";
        try (Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            boolean found = false;
            while (rs.next()) {
                found = true;
                System.out.printf("Reg ID: %d | Student: %-15s | Course: %-28s | Semester: %d%n",
                        rs.getInt("reg_id"),
                        rs.getString("student_name"),
                        rs.getString("course_name"),
                        rs.getInt("semester"));
            }
            if (!found) {
                System.out.println("No registration records found.");
            }
        }
    }

    private static void updateCourseName(Connection conn, int regId, String newCourseName)
            throws SQLException {
        String sql = "UPDATE CourseRegistration SET course_name = ? WHERE reg_id = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, newCourseName);
            ps.setInt(2, regId);
            int rows = ps.executeUpdate();
            if (rows > 0) {
                System.out.println("SUCCESS: Updated course name for Reg ID " + regId + " to '" + newCourseName + "'.");
            } else {
                System.out.println("ERROR: No record found with Reg ID " + regId + ".");
            }
        }
    }

    private static void deleteRecord(Connection conn, int regId) throws SQLException {
        String sql = "DELETE FROM CourseRegistration WHERE reg_id = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, regId);
            int rows = ps.executeUpdate();
            if (rows > 0) {
                System.out.println("SUCCESS: Deleted record with Reg ID " + regId + ".");
            } else {
                System.out.println("ERROR: Record with Reg ID " + regId + " not found. Delete failed.");
            }
        }
    }
}
```

### How to Run
```bash
javac CourseRegistrationJDBC.java
# Windows:
java -cp ".;mysql-connector-j-8.x.x.jar" CourseRegistrationJDBC
# Linux/macOS:
java -cp ".:mysql-connector-j-8.x.x.jar" CourseRegistrationJDBC
```

---

## Q4. Number Statistics using Streams and Parallel Processing

**Problem Statement:**
Develop a Java application to perform statistical operations on a collection of integers.

**Requirements:**
1. Create an `ArrayList` containing at least 12 integers.
2. Use the Stream API to display all odd numbers from the list.
3. Use `filter()` and `map()` to calculate the cubes of all odd numbers.
4. Use `reduce()` to calculate the sum of the cubes.
5. Use a parallel stream to calculate the maximum value in the original list.
6. Display the original list, odd numbers, cubes, sum of cubes, and maximum value.

### Solution (`NumberStatistics.java`)

```java
import java.util.*;
import java.util.stream.Collectors;

public class NumberStatistics {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>(Arrays.asList(
                12, 7, 4, 15, 9, 22, 3, 18, 11, 6, 25, 8, 5, 14
        ));

        // 1. Original list
        System.out.println("Original List: " + numbers);

        // 2. Filter and display odd numbers
        List<Integer> oddNumbers = numbers.stream()
                .filter(n -> n % 2 != 0)
                .collect(Collectors.toList());
        System.out.println("Odd Numbers: " + oddNumbers);

        // 3. Calculate cubes of all odd numbers using filter() and map()
        List<Integer> oddCubes = numbers.stream()
                .filter(n -> n % 2 != 0)
                .map(n -> n * n * n)
                .collect(Collectors.toList());
        System.out.println("Cubes of Odd Numbers: " + oddCubes);

        // 4. Calculate sum of cubes using reduce()
        int sumOfCubes = oddCubes.stream()
                .reduce(0, Integer::sum);
        System.out.println("Sum of Cubes of Odd Numbers: " + sumOfCubes);

        // 5. Calculate maximum value using a parallel stream
        Optional<Integer> maxValue = numbers.parallelStream()
                .reduce(Integer::max);

        System.out.println("Maximum Value (Parallel Stream): " + maxValue.orElseThrow());
    }
}
```

### How to Run
```bash
javac NumberStatistics.java
java NumberStatistics
```

### Sample Output
```text
Original List: [12, 7, 4, 15, 9, 22, 3, 18, 11, 6, 25, 8, 5, 14]
Odd Numbers: [7, 15, 9, 3, 11, 25, 5]
Cubes of Odd Numbers: [343, 3375, 729, 27, 1331, 15625, 125]
Sum of Cubes of Odd Numbers: 21555
Maximum Value (Parallel Stream): 25
```

---

## Q5. Student Grade Calculator using Java Swing and Event Handling

**Problem Statement:**
Develop a graphical student grade calculator using Java Swing.

**Requirements:**
1. Create a `JFrame` containing text fields to accept a student's name and marks in three subjects.
2. Add buttons labelled `Calculate`, `Clear`, and `Exit`.
3. Use a suitable layout manager to arrange the components.
4. Handle button clicks using `ActionListener`.
5. Calculate the total and average marks, and display the grade based on the average.
6. Validate the input and display an appropriate message if marks are invalid or outside the range 0–100.

### Solution (`StudentGradeCalculator.java`)

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class StudentGradeCalculator extends JFrame implements ActionListener {
    private final JTextField nameField;
    private final JTextField sub1Field;
    private final JTextField sub2Field;
    private final JTextField sub3Field;
    private final JLabel resultLabel;
    private final JButton calculateBtn;
    private final JButton clearBtn;
    private final JButton exitBtn;

    public StudentGradeCalculator() {
        setTitle("Student Grade Calculator");
        setSize(450, 350);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setLayout(new BorderLayout(10, 10));

        // Form panel using GridLayout
        JPanel formPanel = new JPanel(new GridLayout(4, 2, 10, 10));
        formPanel.setBorder(BorderFactory.createEmptyBorder(15, 20, 10, 20));

        formPanel.add(new JLabel("Student Name:"));
        nameField = new JTextField();
        formPanel.add(nameField);

        formPanel.add(new JLabel("Subject 1 Marks (0-100):"));
        sub1Field = new JTextField();
        formPanel.add(sub1Field);

        formPanel.add(new JLabel("Subject 2 Marks (0-100):"));
        sub2Field = new JTextField();
        formPanel.add(sub2Field);

        formPanel.add(new JLabel("Subject 3 Marks (0-100):"));
        sub3Field = new JTextField();
        formPanel.add(sub3Field);

        add(formPanel, BorderLayout.NORTH);

        // Result panel
        resultLabel = new JLabel("Enter marks and click Calculate.", SwingConstants.CENTER);
        resultLabel.setFont(new Font("SansSerif", Font.BOLD, 13));
        resultLabel.setBorder(BorderFactory.createEmptyBorder(10, 15, 10, 15));
        add(resultLabel, BorderLayout.CENTER);

        // Button panel using FlowLayout
        JPanel buttonPanel = new JPanel(new FlowLayout(FlowLayout.CENTER, 15, 10));
        calculateBtn = new JButton("Calculate");
        clearBtn = new JButton("Clear");
        exitBtn = new JButton("Exit");

        calculateBtn.addActionListener(this);
        clearBtn.addActionListener(this);
        exitBtn.addActionListener(this);

        buttonPanel.add(calculateBtn);
        buttonPanel.add(clearBtn);
        buttonPanel.add(exitBtn);

        add(buttonPanel, BorderLayout.SOUTH);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (e.getSource() == calculateBtn) {
            calculateGrade();
        } else if (e.getSource() == clearBtn) {
            nameField.setText("");
            sub1Field.setText("");
            sub2Field.setText("");
            sub3Field.setText("");
            resultLabel.setText("Enter marks and click Calculate.");
            nameField.requestFocus();
        } else if (e.getSource() == exitBtn) {
            System.exit(0);
        }
    }

    private void calculateGrade() {
        String name = nameField.getText().trim();
        if (name.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please enter the student's name.",
                    "Validation Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        try {
            double m1 = Double.parseDouble(sub1Field.getText().trim());
            double m2 = Double.parseDouble(sub2Field.getText().trim());
            double m3 = Double.parseDouble(sub3Field.getText().trim());

            if (!isValidMark(m1) || !isValidMark(m2) || !isValidMark(m3)) {
                JOptionPane.showMessageDialog(this,
                        "Marks must be between 0 and 100 for all subjects.",
                        "Invalid Range", JOptionPane.WARNING_MESSAGE);
                return;
            }

            double total = m1 + m2 + m3;
            double average = total / 3.0;
            String grade;

            if (average >= 90) {
                grade = "A+";
            } else if (average >= 80) {
                grade = "A";
            } else if (average >= 70) {
                grade = "B";
            } else if (average >= 60) {
                grade = "C";
            } else if (average >= 50) {
                grade = "D";
            } else {
                grade = "F";
            }

            String message = String.format(
                    "<html><div style='text-align:center;'>"
                            + "Student: <b>%s</b><br>"
                            + "Total: <b>%.2f / 300</b> | Average: <b>%.2f%%</b><br>"
                            + "Grade: <b>%s</b>"
                            + "</div></html>",
                    name, total, average, grade
            );
            resultLabel.setText(message);

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this,
                    "Please enter valid numeric values for all three subject marks.",
                    "Input Error", JOptionPane.ERROR_MESSAGE);
        }
    }

    private boolean isValidMark(double mark) {
        return mark >= 0 && mark <= 100;
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new StudentGradeCalculator().setVisible(true));
    }
}
```

### How to Run
```bash
javac StudentGradeCalculator.java
java StudentGradeCalculator
```

---

## Q6. Parallel Matrix Row Sum using RecursiveTask

**Problem Statement:**
Develop a Java application to calculate the sum of elements in a one-dimensional array using the Fork/Join framework.

**Requirements:**
1. Create an integer array containing at least 20 elements.
2. Implement a class extending `RecursiveTask` to calculate the sum of a specified range of the array.
3. Divide the range into smaller tasks when it contains more than a defined threshold.
4. Use `compute()`, `fork()`, and `join()` to perform the recursive calculation.
5. Create a `ForkJoinPool` and submit the main task for execution.
6. Calculate the sum sequentially as well and display both results for comparison.

### Solution (`ParallelArraySum.java`)

```java
import java.util.Arrays;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 5;
    private final int[] array;
    private final int start;
    private final int end;

    public SumTask(int[] array, int start, int end) {
        this.array = array;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {
        int length = end - start;
        if (length <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) {
                sum += array[i];
            }
            System.out.println("[" + Thread.currentThread().getName()
                    + "] Computed range [" + start + ", " + (end - 1) + "] = " + sum);
            return sum;
        }

        int mid = start + length / 2;
        System.out.println("[" + Thread.currentThread().getName()
                + "] Splitting range [" + start + ", " + (end - 1) + "] -> ["
                + start + ", " + (mid - 1) + "] and [" + mid + ", " + (end - 1) + "]");

        SumTask leftTask = new SumTask(array, start, mid);
        SumTask rightTask = new SumTask(array, mid, end);

        leftTask.fork();                   // Execute left subtask asynchronously
        long rightResult = rightTask.compute(); // Compute right subtask directly
        long leftResult = leftTask.join();      // Wait for left subtask result

        return leftResult + rightResult;
    }
}

public class ParallelArraySum {
    public static void main(String[] args) {
        int[] numbers = {
                10, 20, 30, 40, 50,
                15, 25, 35, 45, 55,
                12, 22, 32, 42, 52,
                18, 28, 38, 48, 58,
                5, 10, 15, 20
        };

        System.out.println("Array (" + numbers.length + " elements): " + Arrays.toString(numbers));
        System.out.println("\n--- Fork/Join Execution ---");

        ForkJoinPool pool = new ForkJoinPool();
        SumTask mainTask = new SumTask(numbers, 0, numbers.length);
        long parallelSum = pool.invoke(mainTask);
        pool.shutdown();

        // Sequential sum for comparison
        long sequentialSum = 0;
        for (int num : numbers) {
            sequentialSum += num;
        }

        System.out.println("\n--- Comparison ---");
        System.out.println("Parallel Sum (Fork/Join): " + parallelSum);
        System.out.println("Sequential Sum:           " + sequentialSum);
        System.out.println("Results Match:            " + (parallelSum == sequentialSum));
    }
}
```

### How to Run
```bash
javac ParallelArraySum.java
java ParallelArraySum
```

---

## Q7. Online Feedback Form using JSP

**Problem Statement:**
Develop a simple online feedback application using JSP.

**Requirements:**
1. Create a JSP page containing a form to accept Student Name, Course, Rating, and Feedback.
2. Submit the form using the `POST` method.
3. Retrieve the submitted values using the JSP implicit `request` object.
4. Display the submitted feedback on a separate JSP page.
5. Use JSP expression tags (`<%= ... %>`) to display at least two submitted values.
6. Display a suitable confirmation message after successful submission.

### Directory Structure (Apache Tomcat `webapps/feedbackApp/`)
```text
feedbackApp/
├── feedbackForm.jsp
└── displayFeedback.jsp
```

### File 1: `feedbackForm.jsp`

```jsp
<%@ page contentType="text/html; charset=UTF-8" language="java" %>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Online Feedback Form</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        form { max-width: 450px; padding: 20px; border: 1px solid #ccc; border-radius: 6px; }
        label { display: block; margin-top: 12px; font-weight: bold; }
        input, select, textarea { width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; }
        button { margin-top: 15px; padding: 10px 18px; cursor: pointer; }
    </style>
</head>
<body>
    <h2>Online Student Feedback Form</h2>
    <form action="displayFeedback.jsp" method="POST">
        <label for="studentName">Student Name:</label>
        <input type="text" id="studentName" name="studentName" required>

        <label for="course">Course:</label>
        <input type="text" id="course" name="course" required>

        <label for="rating">Rating (1-5):</label>
        <select id="rating" name="rating" required>
            <option value="">-- Select Rating --</option>
            <option value="5">5 - Excellent</option>
            <option value="4">4 - Very Good</option>
            <option value="3">3 - Good</option>
            <option value="2">2 - Fair</option>
            <option value="1">1 - Poor</option>
        </select>

        <label for="feedback">Feedback:</label>
        <textarea id="feedback" name="feedback" rows="4" required></textarea>

        <button type="submit">Submit Feedback</button>
    </form>
</body>
</html>
```

### File 2: `displayFeedback.jsp`

```jsp
<%@ page contentType="text/html; charset=UTF-8" language="java" %>
<%
    request.setCharacterEncoding("UTF-8");
    String studentName = request.getParameter("studentName");
    String course = request.getParameter("course");
    String rating = request.getParameter("rating");
    String feedback = request.getParameter("feedback");
%>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Feedback Submitted</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .card { max-width: 500px; padding: 20px; border: 1px solid #4caf50; border-radius: 6px; background: #f4fbf4; }
        .row { margin: 8px 0; }
    </style>
</head>
<body>
    <div class="card">
        <h2>Thank You! Feedback Submitted Successfully.</h2>
        <p>Your feedback has been recorded with the following details:</p>
        <div class="row"><strong>Student Name:</strong> <%= studentName %></div>
        <div class="row"><strong>Course:</strong> <%= course %></div>
        <div class="row"><strong>Rating:</strong> <%= rating %> / 5</div>
        <div class="row"><strong>Feedback:</strong> <%= feedback %></div>
        <p><a href="feedbackForm.jsp">Submit Another Feedback</a></p>
    </div>
</body>
</html>
```

### How to Deploy & Run on Apache Tomcat
1. Create a folder named `feedbackApp` inside `<TOMCAT_HOME>/webapps/`.
2. Copy both `feedbackForm.jsp` and `displayFeedback.jsp` into `<TOMCAT_HOME>/webapps/feedbackApp/`.
3. Start Tomcat (`bin/startup.bat` on Windows or `bin/startup.sh` on Linux/macOS).
4. Open a browser and navigate to: `http://localhost:8080/feedbackApp/feedbackForm.jsp`
5. Fill out the form and click **Submit Feedback** to view the confirmation on `displayFeedback.jsp`.

---

## Q8. Employee Attendance Analyzer using Lambda Expressions and Streams

**Problem Statement:**
Develop a Java application to store and analyze employee attendance records.

**Requirements:**
1. Create an `Employee` class containing Employee ID, Name, Department, and Days Present.
2. Store at least six employee records in an `ArrayList`.
3. Use a Lambda expression to display the details of all employees.
4. Use the Stream API to filter employees who were present for more than 20 days.
5. Use `map()` to extract employee names and `sorted()` to arrange the names alphabetically.
6. Calculate and display the average number of days present using an appropriate Stream operation.

### Solution (`EmployeeAttendanceAnalyzer.java`)

```java
import java.util.*;
import java.util.stream.Collectors;

class Employee {
    private final int empId;
    private final String name;
    private final String department;
    private final int daysPresent;

    public Employee(int empId, String name, String department, int daysPresent) {
        this.empId = empId;
        this.name = name;
        this.department = department;
        this.daysPresent = daysPresent;
    }

    public int getEmpId() { return empId; }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public int getDaysPresent() { return daysPresent; }

    @Override
    public String toString() {
        return String.format("Employee{ID=%d, Name='%s', Dept='%s', DaysPresent=%d}",
                empId, name, department, daysPresent);
    }
}

public class EmployeeAttendanceAnalyzer {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee(101, "Ananya Rao", "IT", 24));
        employees.add(new Employee(102, "Vikram Mehta", "HR", 18));
        employees.add(new Employee(103, "Priya Desai", "Finance", 22));
        employees.add(new Employee(104, "Rahul Kumar", "IT", 26));
        employees.add(new Employee(105, "Meera Joshi", "Marketing", 19));
        employees.add(new Employee(106, "Siddharth Sen", "Operations", 21));

        // 1. Display all employees using a Lambda expression
        System.out.println("=== All Employees ===");
        employees.forEach(emp -> System.out.println(emp));

        // 2. Filter employees present for more than 20 days
        System.out.println("\n=== Employees Present > 20 Days ===");
        List<Employee> regularEmployees = employees.stream()
                .filter(emp -> emp.getDaysPresent() > 20)
                .collect(Collectors.toList());
        regularEmployees.forEach(emp -> System.out.println(emp));

        // 3. Extract names using map() and sort alphabetically
        System.out.println("\n=== Sorted Names (Present > 20 Days) ===");
        List<String> sortedNames = regularEmployees.stream()
                .map(Employee::getName)
                .sorted()
                .collect(Collectors.toList());
        sortedNames.forEach(System.out::println);

        // 4. Calculate average number of days present
        double averageDays = employees.stream()
                .mapToInt(Employee::getDaysPresent)
                .average()
                .orElse(0.0);

        System.out.printf("%nAverage Days Present (All Employees): %.2f days%n", averageDays);
    }
}
```

### How to Run
```bash
javac EmployeeAttendanceAnalyzer.java
java EmployeeAttendanceAnalyzer
```

---

## Q9. Text File Search and Backup using NIO.2

**Problem Statement:**
Develop a Java application to search and back up text files using the NIO.2 API.

**Requirements:**
1. Accept a directory path, filename, and search word from the user.
2. Use the `Path` and `Files` classes to create a text file and write at least five lines into it.
3. Read the file contents and display them on the console.
4. Use the Stream API to count the number of lines containing the specified search word (case-insensitive).
5. Copy the original file to a backup file using the `Files` class.
6. Display the backup file path and file size, and handle possible file-related exceptions.

### Solution (`TextFileSearchAndBackup.java`)

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.*;
import java.util.stream.Stream;

public class TextFileSearchAndBackup {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        try {
            System.out.print("Enter directory path: ");
            String dirInput = scanner.nextLine().trim();

            System.out.print("Enter file name (e.g., notes.txt): ");
            String fileName = scanner.nextLine().trim();

            System.out.print("Enter search word: ");
            String searchWord = scanner.nextLine().trim();

            Path directory = Paths.get(dirInput);
            if (!Files.exists(directory)) {
                Files.createDirectories(directory);
                System.out.println("Created directory: " + directory.toAbsolutePath());
            }

            Path filePath = directory.resolve(fileName);

            // Write at least five lines into the file
            List<String> linesToWrite = Arrays.asList(
                    "Java NIO.2 provides modern file I/O capabilities.",
                    "Streams in Java make data processing concise and expressive.",
                    "Working with Path and Files simplifies file management.",
                    "Always handle IOException carefully in Java applications.",
                    "Backing up important text files prevents accidental data loss."
            );

            Files.write(filePath, linesToWrite, StandardCharsets.UTF_8,
                    StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING);
            System.out.println("\nFile created and written successfully: " + filePath.toAbsolutePath());

            // Read and display file contents
            System.out.println("\n--- File Contents ---");
            List<String> readLines = Files.readAllLines(filePath, StandardCharsets.UTF_8);
            readLines.forEach(System.out::println);

            // Count lines containing the search word (case-insensitive) using Stream API
            String target = searchWord.toLowerCase();
            long matchCount;
            try (Stream<String> lineStream = Files.lines(filePath, StandardCharsets.UTF_8)) {
                matchCount = lineStream
                        .filter(line -> line.toLowerCase().contains(target))
                        .count();
            }
            System.out.println("\nLines containing '" + searchWord + "' (case-insensitive): " + matchCount);

            // Create backup file using Files.copy()
            String backupName = "backup_" + fileName;
            Path backupPath = directory.resolve(backupName);
            Files.copy(filePath, backupPath, StandardCopyOption.REPLACE_EXISTING);

            long backupSize = Files.size(backupPath);
            System.out.println("\n--- Backup Details ---");
            System.out.println("Backup File Path: " + backupPath.toAbsolutePath());
            System.out.println("Backup File Size: " + backupSize + " bytes");

        } catch (InvalidPathException e) {
            System.out.println("Invalid path entered: " + e.getMessage());
        } catch (NoSuchFileException e) {
            System.out.println("File not found: " + e.getMessage());
        } catch (AccessDeniedException e) {
            System.out.println("Access denied to path: " + e.getMessage());
        } catch (IOException e) {
            System.out.println("I/O error occurred: " + e.getMessage());
        } finally {
            scanner.close();
        }
    }
}
```

### How to Run
```bash
javac TextFileSearchAndBackup.java
java TextFileSearchAndBackup
```

---

## Q10. Bank Account Management using JDBC

**Problem Statement:**
Develop a Java application to manage bank account records in a MySQL database.

**Requirements:**
1. Create an `Account` table containing Account Number, Customer Name, Account Type, and Balance.
2. Connect the Java application to MySQL using JDBC.
3. Insert at least two account records into the database.
4. Retrieve and display all account records using a `SELECT` query.
5. Update the balance of an account using its Account Number.
6. Display the updated account details and appropriate messages for successful or unsuccessful operations.

### SQL Setup
```sql
CREATE DATABASE IF NOT EXISTS bank_db;
USE bank_db;

CREATE TABLE IF NOT EXISTS Account (
    account_number INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    account_type VARCHAR(50) NOT NULL,
    balance DOUBLE NOT NULL
);
```

### Solution (`BankAccountJDBC.java`)

```java
import java.sql.*;

public class BankAccountJDBC {
    private static final String URL = "jdbc:mysql://localhost:3306/bank_db";
    private static final String USER = "root";
    private static final String PASSWORD = "your_password"; // Replace with your MySQL password

    public static void main(String[] args) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            System.out.println("MySQL JDBC Driver not found: " + e.getMessage());
            return;
        }

        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD)) {
            System.out.println("Connected to bank_db successfully!\n");

            // 1. Create table if not exists
            createAccountTable(conn);

            // 2. Insert at least two account records
            insertAccount(conn, 5001, "Arjun Malhotra", "Savings", 25000.00);
            insertAccount(conn, 5002, "Neha Kapoor", "Current", 75000.50);

            // 3. Display all accounts
            System.out.println("\n--- All Bank Accounts (Before Update) ---");
            displayAllAccounts(conn);

            // 4. Update balance by Account Number
            System.out.println("\n--- Updating Balance for Account 5001 ---");
            updateBalance(conn, 5001, 32500.75);

            // Demonstrate error handling for invalid account number
            System.out.println("\n--- Attempting Update for Non-Existent Account 9999 ---");
            updateBalance(conn, 9999, 10000.00);

            // 5. Display updated account details
            System.out.println("\n--- Updated Details for Account 5001 ---");
            displayAccountByNumber(conn, 5001);

            System.out.println("\n--- All Bank Accounts (After Update) ---");
            displayAllAccounts(conn);

        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }

    private static void createAccountTable(Connection conn) throws SQLException {
        String sql = "CREATE TABLE IF NOT EXISTS Account ("
                + "account_number INT PRIMARY KEY, "
                + "customer_name VARCHAR(100) NOT NULL, "
                + "account_type VARCHAR(50) NOT NULL, "
                + "balance DOUBLE NOT NULL)";
        try (Statement stmt = conn.createStatement()) {
            stmt.executeUpdate(sql);
        }
    }

    private static void insertAccount(Connection conn, int accNo, String customerName,
                                      String accountType, double balance) {
        String sql = "INSERT INTO Account (account_number, customer_name, account_type, balance) "
                + "VALUES (?, ?, ?, ?)";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, accNo);
            ps.setString(2, customerName);
            ps.setString(3, accountType);
            ps.setDouble(4, balance);
            int rows = ps.executeUpdate();
            if (rows > 0) {
                System.out.println("SUCCESS: Account " + accNo + " created for " + customerName + ".");
            }
        } catch (SQLException e) {
            System.out.println("ERROR: Failed to insert account " + accNo + ": " + e.getMessage());
        }
    }

    private static void displayAllAccounts(Connection conn) throws SQLException {
        String sql = "SELECT account_number, customer_name, account_type, balance FROM Account";
        try (Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            boolean found = false;
            while (rs.next()) {
                found = true;
                System.out.printf("Account No: %d | Customer: %-18s | Type: %-10s | Balance: Rs.%.2f%n",
                        rs.getInt("account_number"),
                        rs.getString("customer_name"),
                        rs.getString("account_type"),
                        rs.getDouble("balance"));
            }
            if (!found) {
                System.out.println("No bank accounts found.");
            }
        }
    }

    private static void updateBalance(Connection conn, int accNo, double newBalance)
            throws SQLException {
        String sql = "UPDATE Account SET balance = ? WHERE account_number = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, newBalance);
            ps.setInt(2, accNo);
            int rows = ps.executeUpdate();
            if (rows > 0) {
                System.out.printf("SUCCESS: Balance for Account %d updated to Rs.%.2f%n", accNo, newBalance);
            } else {
                System.out.println("ERROR: Account number " + accNo + " not found. Update failed.");
            }
        }
    }

    private static void displayAccountByNumber(Connection conn, int accNo) throws SQLException {
        String sql = "SELECT account_number, customer_name, account_type, balance "
                + "FROM Account WHERE account_number = ?";
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, accNo);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    System.out.printf("Account No: %d | Customer: %s | Type: %s | Balance: Rs.%.2f%n",
                            rs.getInt("account_number"),
                            rs.getString("customer_name"),
                            rs.getString("account_type"),
                            rs.getDouble("balance"));
                } else {
                    System.out.println("Account " + accNo + " not found.");
                }
            }
        }
    }
}
```

### How to Run
```bash
javac BankAccountJDBC.java
# Windows:
java -cp ".;mysql-connector-j-8.x.x.jar" BankAccountJDBC
# Linux/macOS:
java -cp ".:mysql-connector-j-8.x.x.jar" BankAccountJDBC
```

---
*-- End of Question Paper & Solutions --*
