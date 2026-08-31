# CSE406: Advanced Java Programming — Practicals

> All practicals from the syllabus with complete code, explanations, and expected output.

---

## Practical 1: Collection Streams

**Aim:** Program to implement Collection Streams.

```java
import java.util.*;
import java.util.stream.*;

public class CollectionStreams {
    public static void main(String[] args) {
        List<String> names = Arrays.asList(
            "Alice", "Bob", "Charlie", "Diana", "Eve", "Frank", "Alice", "Bob"
        );

        // 1. Filter names starting with 'A'
        System.out.println("=== Names starting with 'A' ===");
        names.stream()
            .filter(n -> n.startsWith("A"))
            .forEach(System.out::println);
        // Alice, Alice

        // 2. Convert to uppercase
        System.out.println("\n=== Uppercase ===");
        List<String> upper = names.stream()
            .map(String::toUpperCase)
            .collect(Collectors.toList());
        System.out.println(upper);

        // 3. Remove duplicates and sort
        System.out.println("\n=== Unique + Sorted ===");
        names.stream()
            .distinct()
            .sorted()
            .forEach(System.out::println);

        // 4. Count elements
        long count = names.stream().distinct().count();
        System.out.println("\nUnique count: " + count);

        // 5. Find first name with length > 4
        Optional<String> longName = names.stream()
            .filter(n -> n.length() > 4)
            .findFirst();
        longName.ifPresent(n -> System.out.println("First long name: " + n));

        // 6. Check conditions
        boolean anyStartsWithZ = names.stream().anyMatch(n -> n.startsWith("Z"));
        boolean allNonEmpty = names.stream().allMatch(n -> !n.isEmpty());
        System.out.println("Any starts with Z: " + anyStartsWithZ);
        System.out.println("All non-empty: " + allNonEmpty);

        // 7. Numbers: sum, average, min, max
        List<Integer> numbers = Arrays.asList(15, 22, 8, 45, 31, 12, 9, 38);
        IntSummaryStatistics stats = numbers.stream()
            .mapToInt(Integer::intValue)
            .summaryStatistics();
        System.out.println("\n=== Number Statistics ===");
        System.out.println("Sum: " + stats.getSum());
        System.out.println("Average: " + stats.getAverage());
        System.out.println("Min: " + stats.getMin());
        System.out.println("Max: " + stats.getMax());
        System.out.println("Count: " + stats.getCount());
    }
}
```

**Expected Output:**
```
=== Names starting with 'A' ===
Alice
Alice
=== Uppercase ===
[ALICE, BOB, CHARLIE, DIANA, EVE, FRANK, ALICE, BOB]
=== Unique + Sorted ===
Alice Bob Charlie Diana Eve Frank
Unique count: 6
First long name: Alice
Any starts with Z: false
All non-empty: true
=== Number Statistics ===
Sum: 180  Average: 22.5  Min: 8  Max: 45  Count: 8
```

---

## Practical 2: Streams API

**Aim:** Program to implement Streams API with advanced operations.

```java
import java.util.*;
import java.util.stream.*;

class Employee {
    String name, department;
    double salary;
    int age;

    Employee(String name, String department, double salary, int age) {
        this.name = name; this.department = department;
        this.salary = salary; this.age = age;
    }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public double getSalary() { return salary; }
    public int getAge() { return age; }
    public String toString() { return name + "(" + department + ", ₹" + salary + ")"; }
}

public class StreamsAPI {
    public static void main(String[] args) {
        List<Employee> employees = Arrays.asList(
            new Employee("Alice", "IT", 75000, 28),
            new Employee("Bob", "HR", 55000, 35),
            new Employee("Charlie", "IT", 90000, 32),
            new Employee("Diana", "Finance", 65000, 29),
            new Employee("Eve", "IT", 80000, 26),
            new Employee("Frank", "HR", 60000, 40),
            new Employee("Grace", "Finance", 72000, 31)
        );

        // 1. Group by department
        System.out.println("=== Grouped by Department ===");
        Map<String, List<Employee>> byDept = employees.stream()
            .collect(Collectors.groupingBy(Employee::getDepartment));
        byDept.forEach((dept, emps) -> System.out.println(dept + ": " + emps));

        // 2. Department-wise average salary
        System.out.println("\n=== Dept Average Salary ===");
        employees.stream()
            .collect(Collectors.groupingBy(Employee::getDepartment,
                Collectors.averagingDouble(Employee::getSalary)))
            .forEach((dept, avg) -> System.out.printf("%s: ₹%.2f%n", dept, avg));

        // 3. Partition: salary >= 70000
        System.out.println("\n=== Partition by Salary >= 70000 ===");
        Map<Boolean, List<String>> partition = employees.stream()
            .collect(Collectors.partitioningBy(e -> e.salary >= 70000,
                Collectors.mapping(Employee::getName, Collectors.toList())));
        System.out.println("High: " + partition.get(true));
        System.out.println("Low: " + partition.get(false));

        // 4. Top 3 highest paid
        System.out.println("\n=== Top 3 Highest Paid ===");
        employees.stream()
            .sorted(Comparator.comparingDouble(Employee::getSalary).reversed())
            .limit(3)
            .forEach(System.out::println);

        // 5. Total salary using reduce
        double totalSalary = employees.stream()
            .mapToDouble(Employee::getSalary)
            .reduce(0, Double::sum);
        System.out.println("\nTotal Salary: ₹" + totalSalary);

        // 6. Joining names
        String allNames = employees.stream()
            .map(Employee::getName)
            .collect(Collectors.joining(", ", "[", "]"));
        System.out.println("All Names: " + allNames);

        // 7. Parallel stream performance
        long start = System.currentTimeMillis();
        double parallelSum = employees.parallelStream()
            .mapToDouble(Employee::getSalary).sum();
        System.out.println("Parallel Sum: ₹" + parallelSum +
            " (" + (System.currentTimeMillis() - start) + "ms)");
    }
}
```

**Expected Output:** Grouped employees by department, average salaries, partitioned by salary threshold, top 3 highest paid, total salary, joined names.

---

## Practical 3: Lambda Operations

**Aim:** Program to implement Lambda operations.

```java
import java.util.*;
import java.util.function.*;

public class LambdaOperations {
    public static void main(String[] args) {
        // 1. Predicate — boolean test
        Predicate<Integer> isEven = n -> n % 2 == 0;
        Predicate<Integer> isPositive = n -> n > 0;
        Predicate<Integer> isEvenAndPositive = isEven.and(isPositive);

        System.out.println("=== Predicate ===");
        System.out.println("4 is even: " + isEven.test(4));          // true
        System.out.println("-3 is positive: " + isPositive.test(-3)); // false
        System.out.println("4 is even & positive: " + isEvenAndPositive.test(4)); // true

        // 2. Function — transform
        Function<String, Integer> strLength = String::length;
        Function<String, String> toUpper = String::toUpperCase;
        Function<String, String> addGreeting = s -> "Hello, " + s + "!";
        Function<String, String> greetUpper = toUpper.andThen(addGreeting);

        System.out.println("\n=== Function ===");
        System.out.println("Length of 'Java': " + strLength.apply("Java")); // 4
        System.out.println("Greet: " + greetUpper.apply("alice"));  // Hello, ALICE!

        // 3. Consumer — accept (no return)
        Consumer<String> printer = System.out::println;
        Consumer<String> shouter = s -> System.out.println(s.toUpperCase() + "!!!");
        Consumer<String> printAndShout = printer.andThen(shouter);

        System.out.println("\n=== Consumer ===");
        printAndShout.accept("hello");
        // hello
        // HELLO!!!

        // 4. Supplier — supply (no input)
        Supplier<Double> randomSupplier = Math::random;
        Supplier<List<String>> listSupplier = ArrayList::new;

        System.out.println("\n=== Supplier ===");
        System.out.println("Random: " + randomSupplier.get());
        List<String> newList = listSupplier.get();
        newList.add("Item");
        System.out.println("List: " + newList);

        // 5. UnaryOperator — same type in and out
        UnaryOperator<String> trimAndUpper = s -> s.trim().toUpperCase();
        System.out.println("\n=== UnaryOperator ===");
        System.out.println(trimAndUpper.apply("  hello world  ")); // HELLO WORLD

        // 6. BinaryOperator — two same types, one result
        BinaryOperator<Integer> max = Integer::max;
        BinaryOperator<String> concat = (a, b) -> a + " " + b;
        System.out.println("\n=== BinaryOperator ===");
        System.out.println("Max(3,7): " + max.apply(3, 7));        // 7
        System.out.println("Concat: " + concat.apply("Hello", "World")); // Hello World

        // 7. Using lambdas with collections
        System.out.println("\n=== Lambdas with Collections ===");
        List<Integer> numbers = Arrays.asList(5, 2, 8, 1, 9, 3, 7);

        // Sort with lambda
        numbers.sort((a, b) -> a - b);
        System.out.println("Sorted: " + numbers);

        // removeIf with predicate
        List<Integer> mutable = new ArrayList<>(numbers);
        mutable.removeIf(n -> n < 5);
        System.out.println("After removeIf(< 5): " + mutable);

        // replaceAll with UnaryOperator
        List<String> words = new ArrayList<>(Arrays.asList("hello", "world", "java"));
        words.replaceAll(String::toUpperCase);
        System.out.println("After replaceAll: " + words);
    }
}
```

**Expected Output:** Demonstrates all major functional interfaces with practical examples.

---

## Practical 4: Graphical User Interface

**Aim:** Programs to create Graphical User Interface.

```java
import javax.swing.*;
import java.awt.*;

public class CalculatorGUI extends JFrame {
    private JTextField display;
    private double firstNumber = 0;
    private String operator = "";
    private boolean startNewNumber = true;

    public CalculatorGUI() {
        setTitle("Calculator");
        setSize(300, 400);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout(5, 5));

        // Display
        display = new JTextField("0");
        display.setFont(new Font("Arial", Font.BOLD, 28));
        display.setHorizontalAlignment(JTextField.RIGHT);
        display.setEditable(false);
        display.setBackground(Color.WHITE);
        add(display, BorderLayout.NORTH);

        // Button panel
        JPanel buttonPanel = new JPanel(new GridLayout(5, 4, 3, 3));
        String[] buttons = {
            "C", "±", "%", "÷",
            "7", "8", "9", "×",
            "4", "5", "6", "-",
            "1", "2", "3", "+",
            "0", ".", "⌫", "="
        };

        for (String text : buttons) {
            JButton button = new JButton(text);
            button.setFont(new Font("Arial", Font.PLAIN, 20));

            if (text.matches("[0-9.]")) {
                button.setBackground(Color.WHITE);
            } else if (text.equals("=")) {
                button.setBackground(new Color(50, 150, 250));
                button.setForeground(Color.WHITE);
            } else {
                button.setBackground(new Color(220, 220, 220));
            }

            button.addActionListener(e -> handleButton(text));
            buttonPanel.add(button);
        }

        add(buttonPanel, BorderLayout.CENTER);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void handleButton(String text) {
        switch (text) {
            case "C":
                display.setText("0");
                firstNumber = 0;
                operator = "";
                startNewNumber = true;
                break;
            case "⌫":
                String current = display.getText();
                if (current.length() > 1) {
                    display.setText(current.substring(0, current.length() - 1));
                } else {
                    display.setText("0");
                    startNewNumber = true;
                }
                break;
            case "+": case "-": case "×": case "÷": case "%":
                firstNumber = Double.parseDouble(display.getText());
                operator = text;
                startNewNumber = true;
                break;
            case "=":
                double secondNumber = Double.parseDouble(display.getText());
                double result = calculate(firstNumber, secondNumber, operator);
                display.setText(formatResult(result));
                startNewNumber = true;
                break;
            case "±":
                double val = Double.parseDouble(display.getText()) * -1;
                display.setText(formatResult(val));
                break;
            default: // Number or dot
                if (startNewNumber) {
                    display.setText(text);
                    startNewNumber = false;
                } else {
                    display.setText(display.getText() + text);
                }
        }
    }

    private double calculate(double a, double b, String op) {
        return switch (op) {
            case "+" -> a + b;
            case "-" -> a - b;
            case "×" -> a * b;
            case "÷" -> b != 0 ? a / b : 0;
            case "%" -> a % b;
            default -> b;
        };
    }

    private String formatResult(double result) {
        if (result == (int) result) return String.valueOf((int) result);
        return String.valueOf(result);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(CalculatorGUI::new);
    }
}
```

**Expected Output:** A functional calculator with number buttons, operators (+, -, ×, ÷), clear, backspace, and equals functionality.

---

## Practical 5: Event Handling with Listener Interfaces

**Aim:** Program to handle events using listener interfaces.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class EventListenerDemo extends JFrame
        implements ActionListener, MouseListener, KeyListener {

    private JLabel statusLabel;
    private JTextArea logArea;
    private JTextField inputField;
    private int clickCount = 0;

    public EventListenerDemo() {
        setTitle("Event Listener Demo");
        setSize(500, 400);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout(5, 5));

        // Top panel with buttons
        JPanel topPanel = new JPanel(new FlowLayout());
        JButton btn1 = new JButton("Button 1");
        JButton btn2 = new JButton("Button 2");
        JButton clearBtn = new JButton("Clear Log");
        btn1.addActionListener(this);
        btn2.addActionListener(this);
        clearBtn.addActionListener(this);
        topPanel.add(btn1); topPanel.add(btn2); topPanel.add(clearBtn);

        // Input field for key events
        inputField = new JTextField(20);
        inputField.addKeyListener(this);
        topPanel.add(new JLabel("Type:")); topPanel.add(inputField);

        // Status label for mouse events
        statusLabel = new JLabel("Move mouse over this area", SwingConstants.CENTER);
        statusLabel.setOpaque(true);
        statusLabel.setBackground(Color.LIGHT_GRAY);
        statusLabel.setPreferredSize(new Dimension(500, 60));
        statusLabel.addMouseListener(this);

        // Log area
        logArea = new JTextArea(10, 40);
        logArea.setEditable(false);

        add(topPanel, BorderLayout.NORTH);
        add(statusLabel, BorderLayout.CENTER);
        add(new JScrollPane(logArea), BorderLayout.SOUTH);
        setVisible(true);
    }

    // ActionListener
    @Override
    public void actionPerformed(ActionEvent e) {
        String cmd = e.getActionCommand();
        if (cmd.equals("Clear Log")) {
            logArea.setText("");
        } else {
            log("ActionEvent: '" + cmd + "' clicked");
        }
    }

    // MouseListener
    @Override public void mouseClicked(MouseEvent e) {
        clickCount++;
        log("MouseClicked at (" + e.getX() + ", " + e.getY() + ") Count: " + clickCount);
    }
    @Override public void mousePressed(MouseEvent e) { statusLabel.setText("Mouse Pressed"); }
    @Override public void mouseReleased(MouseEvent e) { statusLabel.setText("Mouse Released"); }
    @Override public void mouseEntered(MouseEvent e) {
        statusLabel.setBackground(Color.YELLOW);
        statusLabel.setText("Mouse Entered");
    }
    @Override public void mouseExited(MouseEvent e) {
        statusLabel.setBackground(Color.LIGHT_GRAY);
        statusLabel.setText("Mouse Exited");
    }

    // KeyListener
    @Override public void keyTyped(KeyEvent e) { log("KeyTyped: '" + e.getKeyChar() + "'"); }
    @Override public void keyPressed(KeyEvent e) {
        log("KeyPressed: " + KeyEvent.getKeyText(e.getKeyCode()));
    }
    @Override public void keyReleased(KeyEvent e) { }

    private void log(String message) {
        logArea.append(message + "\n");
        logArea.setCaretPosition(logArea.getDocument().getLength());
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(EventListenerDemo::new);
    }
}
```

**Expected Output:** A window with buttons (ActionListener), a mouse-sensitive area (MouseListener), and a text field (KeyListener) that logs all events.

---

## Practical 6: Event Handling with Adapter Classes

**Aim:** Program to handle events using Adapter classes.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class AdapterClassDemo extends JFrame {
    private JLabel statusLabel;
    private JPanel drawPanel;
    private int lastX, lastY;

    public AdapterClassDemo() {
        setTitle("Adapter Class Demo — Drawing App");
        setSize(600, 450);
        setDefaultCloseOperation(EXIT_ON_CLOSE);

        statusLabel = new JLabel("Click and drag to draw. Right-click to clear.");
        add(statusLabel, BorderLayout.SOUTH);

        drawPanel = new JPanel() {
            @Override
            protected void paintComponent(Graphics g) {
                super.paintComponent(g);
            }
        };
        drawPanel.setBackground(Color.WHITE);
        add(drawPanel, BorderLayout.CENTER);

        // MouseAdapter — only override what we need
        drawPanel.addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                if (SwingUtilities.isRightMouseButton(e)) {
                    // Right click — clear
                    drawPanel.getGraphics().clearRect(0, 0, drawPanel.getWidth(), drawPanel.getHeight());
                    statusLabel.setText("Canvas cleared");
                } else {
                    lastX = e.getX();
                    lastY = e.getY();
                    statusLabel.setText("Drawing started at (" + lastX + ", " + lastY + ")");
                }
            }

            @Override
            public void mouseReleased(MouseEvent e) {
                statusLabel.setText("Drawing stopped");
            }
        });

        // MouseMotionAdapter — only override mouseDragged
        drawPanel.addMouseMotionListener(new MouseMotionAdapter() {
            @Override
            public void mouseDragged(MouseEvent e) {
                Graphics g = drawPanel.getGraphics();
                g.setColor(Color.BLUE);
                g.drawLine(lastX, lastY, e.getX(), e.getY());
                lastX = e.getX();
                lastY = e.getY();
                statusLabel.setText("Drawing at (" + lastX + ", " + lastY + ")");
            }
        });

        // KeyAdapter — only override keyPressed
        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                if (e.getKeyCode() == KeyEvent.VK_ESCAPE) {
                    statusLabel.setText("ESC pressed — clearing canvas");
                    drawPanel.getGraphics().clearRect(0, 0, drawPanel.getWidth(), drawPanel.getHeight());
                }
            }
        });

        // WindowAdapter — only override windowClosing
        addWindowListener(new WindowAdapter() {
            @Override
            public void windowClosing(WindowEvent e) {
                System.out.println("Window closing...");
            }
        });

        setFocusable(true);
        setLocationRelativeTo(null);
        setVisible(true);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(AdapterClassDemo::new);
    }
}
```

**Expected Output:** A drawing app where left-click+drag draws lines, right-click clears the canvas, ESC clears the canvas. Uses MouseAdapter, MouseMotionAdapter, KeyAdapter, and WindowAdapter.

---

## Practical 7: File I/O

**Aim:** Program to implement File I/O using NIO.2.

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.*;
import java.util.stream.*;

public class FileIODemo {
    public static void main(String[] args) throws IOException {
        Path dir = Paths.get("nio_demo");
        Path file = dir.resolve("students.txt");

        // 1. Create directory
        if (!Files.exists(dir)) {
            Files.createDirectory(dir);
            System.out.println("Directory created: " + dir);
        }

        // 2. Write to file
        List<String> students = Arrays.asList(
            "1,Alice,CSE,9.2",
            "2,Bob,ECE,7.8",
            "3,Charlie,CSE,8.5",
            "4,Diana,ME,8.0",
            "5,Eve,CSE,9.5"
        );
        Files.write(file, students);
        System.out.println("Written " + students.size() + " records to " + file);

        // 3. Read all lines
        System.out.println("\n=== All Students ===");
        List<String> lines = Files.readAllLines(file);
        lines.forEach(System.out::println);

        // 4. Read as Stream and process
        System.out.println("\n=== CSE Students with CGPA > 8 ===");
        try (Stream<String> stream = Files.lines(file)) {
            stream.map(line -> line.split(","))
                .filter(parts -> parts[2].equals("CSE"))
                .filter(parts -> Double.parseDouble(parts[3]) > 8.0)
                .forEach(parts -> System.out.println(parts[1] + " - CGPA: " + parts[3]));
        }

        // 5. Append to file
        Files.writeString(file, "\n6,Frank,ECE,7.2", StandardOpenOption.APPEND);
        System.out.println("\nAppended new record");

        // 6. Copy file
        Path backup = dir.resolve("students_backup.txt");
        Files.copy(file, backup, StandardCopyOption.REPLACE_EXISTING);
        System.out.println("Backup created: " + backup);

        // 7. File attributes
        System.out.println("\n=== File Info ===");
        System.out.println("Size: " + Files.size(file) + " bytes");
        System.out.println("Last Modified: " + Files.getLastModifiedTime(file));
        System.out.println("Is Regular File: " + Files.isRegularFile(file));

        // 8. List directory contents
        System.out.println("\n=== Directory Contents ===");
        try (Stream<Path> paths = Files.list(dir)) {
            paths.forEach(p -> System.out.println("  " + p.getFileName()));
        }

        // 9. Word count using streams
        long wordCount = Files.lines(file)
            .flatMap(line -> Arrays.stream(line.split(",")))
            .count();
        System.out.println("\nTotal fields: " + wordCount);

        // Cleanup (optional)
        // Files.deleteIfExists(backup);
        // Files.deleteIfExists(file);
        // Files.deleteIfExists(dir);
    }
}
```

**Expected Output:** Creates directory, writes/reads student records, filters CSE students, copies file, shows file info.

---

## Practical 8: JDBC API

**Aim:** Program to implement JDBC API (CRUD operations).

```java
import java.sql.*;
import java.util.*;

public class JDBCDemo {
    static final String URL = "jdbc:mysql://localhost:3306/college";
    static final String USER = "root";
    static final String PASS = "password";

    public static void main(String[] args) {
        try {
            // 1. Create table
            createTable();

            // 2. Insert records
            insertStudent("Alice", "CSE", 9.2);
            insertStudent("Bob", "ECE", 7.8);
            insertStudent("Charlie", "CSE", 8.5);
            insertStudent("Diana", "ME", 8.0);
            System.out.println("4 students inserted.\n");

            // 3. Read all
            System.out.println("=== All Students ===");
            readAllStudents();

            // 4. Update
            updateStudent(1, "Alice Smith", 9.5);
            System.out.println("\nUpdated student ID 1.\n");

            // 5. Read by department
            System.out.println("=== CSE Students ===");
            readByDepartment("CSE");

            // 6. Delete
            deleteStudent(2);
            System.out.println("\nDeleted student ID 2.\n");

            // 7. Final list
            System.out.println("=== Final List ===");
            readAllStudents();

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    static void createTable() throws SQLException {
        String sql = """
            CREATE TABLE IF NOT EXISTS students (
                id INT AUTO_INCREMENT PRIMARY KEY,
                name VARCHAR(100) NOT NULL,
                department VARCHAR(50),
                cgpa DOUBLE
            )""";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             Statement stmt = conn.createStatement()) {
            stmt.executeUpdate(sql);
            stmt.executeUpdate("DELETE FROM students");  // Clear for demo
        }
    }

    static void insertStudent(String name, String dept, double cgpa) throws SQLException {
        String sql = "INSERT INTO students (name, department, cgpa) VALUES (?, ?, ?)";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, name);
            pstmt.setString(2, dept);
            pstmt.setDouble(3, cgpa);
            pstmt.executeUpdate();
        }
    }

    static void readAllStudents() throws SQLException {
        String sql = "SELECT * FROM students ORDER BY id";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            System.out.printf("%-5s %-20s %-10s %-6s%n", "ID", "Name", "Dept", "CGPA");
            System.out.println("-".repeat(45));
            while (rs.next()) {
                System.out.printf("%-5d %-20s %-10s %-6.1f%n",
                    rs.getInt("id"), rs.getString("name"),
                    rs.getString("department"), rs.getDouble("cgpa"));
            }
        }
    }

    static void readByDepartment(String dept) throws SQLException {
        String sql = "SELECT * FROM students WHERE department = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, dept);
            try (ResultSet rs = pstmt.executeQuery()) {
                while (rs.next()) {
                    System.out.println(rs.getString("name") + " - CGPA: " + rs.getDouble("cgpa"));
                }
            }
        }
    }

    static void updateStudent(int id, String name, double cgpa) throws SQLException {
        String sql = "UPDATE students SET name = ?, cgpa = ? WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, name);
            pstmt.setDouble(2, cgpa);
            pstmt.setInt(3, id);
            pstmt.executeUpdate();
        }
    }

    static void deleteStudent(int id) throws SQLException {
        String sql = "DELETE FROM students WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setInt(1, id);
            pstmt.executeUpdate();
        }
    }
}
```

**Expected Output:** Creates table, inserts 4 students, reads all, updates one, reads by department, deletes one, shows final list.

---

## Practical 9: JSP API

**Aim:** Program to implement JSP API.

```jsp
<%-- index.jsp — Student Form --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<html>
<head><title>JSP Student Form</title></head>
<body>
    <h2>Student Registration</h2>
    <form action="process.jsp" method="post">
        Name: <input type="text" name="name" required><br><br>
        Age: <input type="number" name="age" required><br><br>
        Course:
        <select name="course">
            <option>CSE</option>
            <option>ECE</option>
            <option>ME</option>
        </select><br><br>
        <input type="submit" value="Register">
    </form>

    <hr>
    <h3>Server Info</h3>
    <p>Session ID: <%= session.getId() %></p>
    <p>Server Time: <%= new java.util.Date() %></p>
</body>
</html>
```

```jsp
<%-- process.jsp — Process Form Data --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<%@ page import="java.util.Date, java.text.SimpleDateFormat" %>
<html>
<head><title>Registration Result</title></head>
<body>
    <%
        String name = request.getParameter("name");
        int age = Integer.parseInt(request.getParameter("age"));
        String course = request.getParameter("course");
        String regTime = new SimpleDateFormat("dd-MMM-yyyy HH:mm:ss").format(new Date());

        // Store in session
        session.setAttribute("studentName", name);
        session.setAttribute("studentCourse", course);

        // Track visit count in application scope
        Integer visits = (Integer) application.getAttribute("totalRegistrations");
        if (visits == null) visits = 0;
        application.setAttribute("totalRegistrations", ++visits);
    %>

    <h2>Registration Successful!</h2>
    <table border="1" cellpadding="8">
        <tr><td>Name</td><td><%= name %></td></tr>
        <tr><td>Age</td><td><%= age %></td></tr>
        <tr><td>Course</td><td><%= course %></td></tr>
        <tr><td>Registration Time</td><td><%= regTime %></td></tr>
        <tr><td>Session ID</td><td><%= session.getId() %></td></tr>
        <tr><td>Total Registrations</td><td><%= visits %></td></tr>
    </table>

    <br>
    <a href="index.jsp">Register Another Student</a>
</body>
</html>
```

**Expected Output:** A form that accepts student data, processes it using JSP scripting elements, displays results with session and application scope data.

---

## Practical 10: Web Services with JSP

**Aim:** Program to create web-services using JSP/Servlet.

```java
// StudentServlet.java — Simple REST-like Servlet
import javax.servlet.*;
import javax.servlet.http.*;
import javax.servlet.annotation.WebServlet;
import java.io.*;
import java.util.*;

@WebServlet("/api/students")
public class StudentServlet extends HttpServlet {
    private static List<Map<String, String>> students = new ArrayList<>();

    static {
        students.add(Map.of("id", "1", "name", "Alice", "course", "CSE"));
        students.add(Map.of("id", "2", "name", "Bob", "course", "ECE"));
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        resp.setContentType("application/json");
        resp.setCharacterEncoding("UTF-8");

        StringBuilder json = new StringBuilder("[");
        for (int i = 0; i < students.size(); i++) {
            Map<String, String> s = students.get(i);
            json.append("{\"id\":\"").append(s.get("id"))
                .append("\",\"name\":\"").append(s.get("name"))
                .append("\",\"course\":\"").append(s.get("course")).append("\"}");
            if (i < students.size() - 1) json.append(",");
        }
        json.append("]");

        resp.getWriter().write(json.toString());
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String name = req.getParameter("name");
        String course = req.getParameter("course");
        String id = String.valueOf(students.size() + 1);
        students.add(Map.of("id", id, "name", name, "course", course));

        resp.setContentType("application/json");
        resp.getWriter().write("{\"status\":\"created\",\"id\":\"" + id + "\"}");
    }
}
```

**Expected Output:** A servlet that returns JSON data for GET requests and accepts POST to add new students.

---

## Practical 11: Date-Time API

**Aim:** Program to implement Date-Time API.

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;

public class DateTimeDemo {
    public static void main(String[] args) {
        // 1. Current date, time, datetime
        LocalDate today = LocalDate.now();
        LocalTime now = LocalTime.now();
        LocalDateTime dateTime = LocalDateTime.now();
        System.out.println("Date: " + today);
        System.out.println("Time: " + now);
        System.out.println("DateTime: " + dateTime);

        // 2. Creating specific dates
        LocalDate birthday = LocalDate.of(2000, Month.MARCH, 15);
        LocalDate examDate = LocalDate.parse("2026-12-15");
        System.out.println("\nBirthday: " + birthday);
        System.out.println("Exam Date: " + examDate);

        // 3. Date arithmetic
        LocalDate nextWeek = today.plusWeeks(1);
        LocalDate lastMonth = today.minusMonths(1);
        System.out.println("\nNext week: " + nextWeek);
        System.out.println("Last month: " + lastMonth);

        // 4. Period — difference between dates
        Period age = Period.between(birthday, today);
        System.out.println("\nAge: " + age.getYears() + " years, " +
            age.getMonths() + " months, " + age.getDays() + " days");

        long daysToExam = ChronoUnit.DAYS.between(today, examDate);
        System.out.println("Days to exam: " + daysToExam);

        // 5. Duration — difference between times
        LocalTime classStart = LocalTime.of(9, 0);
        LocalTime classEnd = LocalTime.of(10, 30);
        Duration classDuration = Duration.between(classStart, classEnd);
        System.out.println("\nClass duration: " + classDuration.toMinutes() + " minutes");

        // 6. Timezones
        ZonedDateTime indiaTime = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
        ZonedDateTime nyTime = indiaTime.withZoneSameInstant(ZoneId.of("America/New_York"));
        ZonedDateTime tokyoTime = indiaTime.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));
        System.out.println("\nIndia: " + indiaTime.format(DateTimeFormatter.ofPattern("HH:mm z")));
        System.out.println("New York: " + nyTime.format(DateTimeFormatter.ofPattern("HH:mm z")));
        System.out.println("Tokyo: " + tokyoTime.format(DateTimeFormatter.ofPattern("HH:mm z")));

        // 7. Formatting
        DateTimeFormatter fmt1 = DateTimeFormatter.ofPattern("dd-MMM-yyyy");
        DateTimeFormatter fmt2 = DateTimeFormatter.ofPattern("EEEE, MMMM dd, yyyy");
        DateTimeFormatter fmt3 = DateTimeFormatter.ofPattern("dd/MM/yyyy hh:mm a");
        System.out.println("\nFormatted: " + today.format(fmt1));
        System.out.println("Formatted: " + today.format(fmt2));
        System.out.println("Formatted: " + dateTime.format(fmt3));

        // 8. Parsing
        LocalDate parsed = LocalDate.parse("25-Dec-2026", fmt1);
        System.out.println("Parsed: " + parsed);

        // 9. Instant (timestamp)
        Instant timestamp = Instant.now();
        System.out.println("\nTimestamp: " + timestamp);
        System.out.println("Epoch seconds: " + timestamp.getEpochSecond());
    }
}
```

**Expected Output:** Displays current date/time, calculates age, duration, timezone conversions, and formatted date strings.

---

## Practical 12: Executor Service and Fork-Join Framework

**Aim:** Program to implement Executor service and Fork-Join Framework.

```java
import java.util.concurrent.*;
import java.util.*;

public class ExecutorForkJoinDemo {
    // =================== Part 1: ExecutorService ===================
    static void executorServiceDemo() throws Exception {
        System.out.println("=== ExecutorService Demo ===\n");
        ExecutorService executor = Executors.newFixedThreadPool(3);

        // Submit Callable tasks
        List<Future<String>> futures = new ArrayList<>();
        String[] tasks = {"Download File", "Process Data", "Generate Report",
                          "Send Email", "Backup Database"};

        for (String task : tasks) {
            Future<String> future = executor.submit(() -> {
                System.out.println("Starting: " + task + " on " +
                    Thread.currentThread().getName());
                Thread.sleep((long)(Math.random() * 2000));
                return task + " — COMPLETED";
            });
            futures.add(future);
        }

        // Collect results
        for (Future<String> f : futures) {
            System.out.println("✅ " + f.get());
        }

        executor.shutdown();
        executor.awaitTermination(10, TimeUnit.SECONDS);
        System.out.println("All tasks completed.\n");
    }

    // =================== Part 2: Fork-Join Framework ===================
    static class ArraySumTask extends RecursiveTask<Long> {
        private int[] array;
        private int start, end;
        private static final int THRESHOLD = 100;

        ArraySumTask(int[] array, int start, int end) {
            this.array = array; this.start = start; this.end = end;
        }

        @Override
        protected Long compute() {
            if (end - start <= THRESHOLD) {
                long sum = 0;
                for (int i = start; i < end; i++) sum += array[i];
                return sum;
            }
            int mid = (start + end) / 2;
            ArraySumTask left = new ArraySumTask(array, start, mid);
            ArraySumTask right = new ArraySumTask(array, mid, end);
            left.fork();
            long rightResult = right.compute();
            long leftResult = left.join();
            return leftResult + rightResult;
        }
    }

    static void forkJoinDemo() {
        System.out.println("=== Fork-Join Framework Demo ===\n");
        int size = 1_000_000;
        int[] array = new int[size];
        Random rand = new Random();
        for (int i = 0; i < size; i++) array[i] = rand.nextInt(100);

        // Sequential sum
        long start = System.currentTimeMillis();
        long seqSum = 0;
        for (int n : array) seqSum += n;
        long seqTime = System.currentTimeMillis() - start;

        // Fork-Join sum
        ForkJoinPool pool = new ForkJoinPool();
        start = System.currentTimeMillis();
        long fjSum = pool.invoke(new ArraySumTask(array, 0, size));
        long fjTime = System.currentTimeMillis() - start;

        System.out.println("Sequential Sum: " + seqSum + " (" + seqTime + "ms)");
        System.out.println("Fork-Join Sum:  " + fjSum + " (" + fjTime + "ms)");
        System.out.println("Parallelism: " + pool.getParallelism() + " threads");
    }

    public static void main(String[] args) throws Exception {
        executorServiceDemo();
        forkJoinDemo();
    }
}
```

**Expected Output:** ExecutorService runs 5 tasks on 3 threads; Fork-Join computes array sum with parallel decomposition.

---

## Practical 13: Multi-Threading

**Aim:** Program to implement multi-threading.

```java
// Producer-Consumer Problem using Multi-Threading
import java.util.LinkedList;
import java.util.Queue;

public class MultiThreadingDemo {
    static final int CAPACITY = 5;
    static Queue<Integer> buffer = new LinkedList<>();

    // Producer thread
    static class Producer extends Thread {
        public void run() {
            int item = 0;
            try {
                while (item < 10) {
                    synchronized (buffer) {
                        while (buffer.size() == CAPACITY) {
                            System.out.println("Buffer FULL. Producer waiting...");
                            buffer.wait();
                        }
                        item++;
                        buffer.add(item);
                        System.out.println("Produced: " + item +
                            " | Buffer size: " + buffer.size());
                        buffer.notifyAll();
                    }
                    Thread.sleep(200);
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

    // Consumer thread
    static class Consumer extends Thread {
        private String name;
        public Consumer(String name) { this.name = name; }

        public void run() {
            try {
                while (true) {
                    synchronized (buffer) {
                        while (buffer.isEmpty()) {
                            System.out.println(name + ": Buffer EMPTY. Waiting...");
                            buffer.wait();
                        }
                        int item = buffer.poll();
                        System.out.println(name + " consumed: " + item +
                            " | Buffer size: " + buffer.size());
                        buffer.notifyAll();
                    }
                    Thread.sleep(500);
                }
            } catch (InterruptedException e) {
                // Thread interrupted — exit
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Producer-Consumer with Multi-Threading ===\n");

        Producer producer = new Producer();
        Consumer consumer1 = new Consumer("Consumer-1");
        Consumer consumer2 = new Consumer("Consumer-2");

        consumer1.setDaemon(true);
        consumer2.setDaemon(true);

        producer.start();
        consumer1.start();
        consumer2.start();

        producer.join();  // Wait for producer to finish
        Thread.sleep(3000);  // Let consumers finish remaining items
        System.out.println("\nProduction complete. Program ending.");
    }
}
```

**Expected Output:** Producer adds items to a bounded buffer; two consumers remove items. Demonstrates wait(), notify(), synchronization.

---

## Practical 14: Internationalization (Localization)

**Aim:** Program to implement Internationalization.

```java
import java.util.*;
import java.text.*;
import java.time.*;
import java.time.format.DateTimeFormatter;

public class I18NDemo {
    public static void main(String[] args) {
        System.out.println("=== Internationalization (i18n) Demo ===\n");

        // 1. Available Locales
        Locale english = Locale.US;
        Locale hindi = new Locale("hi", "IN");
        Locale french = Locale.FRANCE;
        Locale japanese = Locale.JAPAN;

        Locale[] locales = {english, hindi, french, japanese};

        // 2. Greetings from Resource Bundle
        System.out.println("--- Greetings ---");
        for (Locale locale : locales) {
            // In real app: ResourceBundle.getBundle("messages", locale)
            String greeting = getGreeting(locale);
            System.out.printf("%-20s: %s%n", locale.getDisplayName(), greeting);
        }

        // 3. Number Formatting
        double amount = 1234567.89;
        System.out.println("\n--- Number Formatting ---");
        for (Locale locale : locales) {
            NumberFormat nf = NumberFormat.getInstance(locale);
            System.out.printf("%-20s: %s%n", locale.getDisplayName(), nf.format(amount));
        }

        // 4. Currency Formatting
        System.out.println("\n--- Currency Formatting ---");
        for (Locale locale : locales) {
            NumberFormat cf = NumberFormat.getCurrencyInstance(locale);
            System.out.printf("%-20s: %s%n", locale.getDisplayName(), cf.format(amount));
        }

        // 5. Date Formatting
        LocalDate today = LocalDate.now();
        System.out.println("\n--- Date Formatting ---");
        for (Locale locale : locales) {
            DateTimeFormatter dtf = DateTimeFormatter.ofPattern("EEEE, dd MMMM yyyy", locale);
            System.out.printf("%-20s: %s%n", locale.getDisplayName(), today.format(dtf));
        }

        // 6. Percentage Formatting
        double percentage = 0.8567;
        System.out.println("\n--- Percentage Formatting ---");
        for (Locale locale : locales) {
            NumberFormat pf = NumberFormat.getPercentInstance(locale);
            pf.setMaximumFractionDigits(1);
            System.out.printf("%-20s: %s%n", locale.getDisplayName(), pf.format(percentage));
        }

        // 7. Locale Information
        System.out.println("\n--- Locale Information ---");
        Locale current = Locale.getDefault();
        System.out.println("Default Locale: " + current);
        System.out.println("Language: " + current.getDisplayLanguage());
        System.out.println("Country: " + current.getDisplayCountry());
    }

    static String getGreeting(Locale locale) {
        // Simulating ResourceBundle behavior
        String lang = locale.getLanguage();
        return switch (lang) {
            case "hi" -> "नमस्ते";
            case "fr" -> "Bonjour";
            case "ja" -> "こんにちは";
            default -> "Hello";
        };
    }
}
```

**Expected Output:** Displays greetings, numbers, currency, dates, and percentages formatted for US English, Hindi, French, and Japanese locales.

---

## Summary of All Practicals

| # | Practical | Unit | Key Concepts |
|---|-----------|------|-------------|
| 1 | Collection Streams | Unit 1 | stream(), filter, map, distinct, sorted, count, statistics |
| 2 | Streams API | Unit 1 | groupingBy, partitioningBy, reduce, parallel, Collectors |
| 3 | Lambda Operations | Unit 2 | Predicate, Function, Consumer, Supplier, UnaryOperator, BinaryOperator |
| 4 | GUI (Calculator) | Unit 3 | JFrame, JPanel, GridLayout, JButton, JTextField, ActionListener |
| 5 | Event Listener Interfaces | Unit 3 | ActionListener, MouseListener, KeyListener, implements |
| 6 | Adapter Classes | Unit 3 | MouseAdapter, MouseMotionAdapter, KeyAdapter, WindowAdapter |
| 7 | File I/O (NIO.2) | Unit 4 | Path, Files, read/write, copy, walk, Stream with Files.lines() |
| 8 | JDBC API | Unit 4 | Connection, PreparedStatement, ResultSet, CRUD operations |
| 9 | JSP API | Unit 5 | Scriptlet, Expression, Declaration, Implicit Objects, Form handling |
| 10 | Web Services | Unit 5 | Servlet, doGet, doPost, JSON response, @WebServlet |
| 11 | Date-Time API | Unit 5 | LocalDate, LocalTime, Period, Duration, ZonedDateTime, Formatter |
| 12 | Executor & Fork-Join | Unit 6 | ExecutorService, Callable, Future, RecursiveTask, ForkJoinPool |
| 13 | Multi-Threading | Unit 6 | Thread, Runnable, synchronized, wait, notify, Producer-Consumer |
| 14 | Internationalization | Unit 6 | Locale, ResourceBundle, NumberFormat, CurrencyFormat, DateFormat |
