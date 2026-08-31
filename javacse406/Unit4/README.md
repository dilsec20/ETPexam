# Unit 4: File I/O (NIO.2) and Database Applications with JDBC

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **NIO.2** | New I/O API (Java 7+) that provides improved file system operations using `Path`, `Files`, and `FileSystem` classes in the `java.nio.file` package. |
| **Path** | An interface representing a file or directory path in the file system. Created using `Paths.get()` or `Path.of()`. |
| **Files** | A utility class with static methods for file operations: read, write, copy, move, delete, check existence, list directory contents. |
| **JDBC** | Java Database Connectivity — an API that enables Java applications to interact with relational databases using SQL queries. |
| **JDBC Driver** | A software component that enables JDBC to communicate with a specific database (e.g., MySQL Connector/J, PostgreSQL JDBC Driver). |
| **Connection** | A `java.sql.Connection` object representing an active session with a database. Created using `DriverManager.getConnection()`. |
| **Statement** | A `java.sql.Statement` object used to execute static SQL queries against a database. |
| **PreparedStatement** | A pre-compiled SQL statement that accepts parameters. More secure (prevents SQL injection) and faster than Statement. |
| **ResultSet** | A `java.sql.ResultSet` object that holds the result of a SQL SELECT query. Provides cursor-based navigation through rows. |
| **CRUD** | Create, Read, Update, Delete — the four basic database operations. Maps to SQL: INSERT, SELECT, UPDATE, DELETE. |
| **SQL Injection** | A security vulnerability where malicious SQL code is inserted through user input. Prevented by using `PreparedStatement` with parameterized queries. |
| **DriverManager** | A class that manages JDBC drivers and creates database connections using a JDBC URL, username, and password. |

---

## 4.1 Using the Path Interface

### Creating Path Objects

```java
import java.nio.file.*;

public class PathExample {
    public static void main(String[] args) {
        // Creating paths
        Path path1 = Paths.get("C:\\Users\\Documents\\file.txt");
        Path path2 = Path.of("C:", "Users", "Documents", "file.txt");  // Java 11+
        Path path3 = Paths.get("src", "main", "java", "App.java");     // Relative

        // Path methods
        System.out.println("File name: " + path1.getFileName());       // file.txt
        System.out.println("Parent: " + path1.getParent());           // C:\Users\Documents
        System.out.println("Root: " + path1.getRoot());               // C:\
        System.out.println("Name count: " + path1.getNameCount());    // 3
        System.out.println("Absolute: " + path1.isAbsolute());        // true

        // Resolving paths (joining)
        Path dir = Paths.get("C:\\Users\\Documents");
        Path file = dir.resolve("report.txt");  // C:\Users\Documents\report.txt

        // Relativizing paths
        Path base = Paths.get("C:\\Users");
        Path target = Paths.get("C:\\Users\\Documents\\file.txt");
        Path relative = base.relativize(target);  // Documents\file.txt

        // Normalizing paths
        Path messy = Paths.get("C:\\Users\\..\\Users\\Documents\\.\\file.txt");
        Path clean = messy.normalize();  // C:\Users\Documents\file.txt
    }
}
```

---

## 4.2 Using the Files Class

### File Operations

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.List;

public class FilesExample {
    public static void main(String[] args) throws IOException {
        Path file = Paths.get("test.txt");
        Path dir = Paths.get("mydir");

        // Check existence
        System.out.println("Exists: " + Files.exists(file));
        System.out.println("Is file: " + Files.isRegularFile(file));
        System.out.println("Is dir: " + Files.isDirectory(dir));
        System.out.println("Readable: " + Files.isReadable(file));
        System.out.println("Writable: " + Files.isWritable(file));

        // Create directory
        if (!Files.exists(dir)) {
            Files.createDirectory(dir);         // Single directory
            // Files.createDirectories(path);   // With parent dirs
        }

        // Write to file
        Files.writeString(file, "Hello, NIO.2!\nSecond Line");  // Java 11+
        // Or: Files.write(file, "Hello".getBytes());
        // Or: Files.write(file, Arrays.asList("Line1", "Line2"));

        // Read from file
        String content = Files.readString(file);  // Java 11+
        System.out.println("Content: " + content);

        List<String> lines = Files.readAllLines(file);
        lines.forEach(System.out::println);

        byte[] bytes = Files.readAllBytes(file);

        // Copy file
        Path copy = Paths.get("test_copy.txt");
        Files.copy(file, copy, StandardCopyOption.REPLACE_EXISTING);

        // Move/Rename file
        Path moved = Paths.get("mydir", "test_moved.txt");
        Files.move(copy, moved, StandardCopyOption.REPLACE_EXISTING);

        // Delete file
        Files.deleteIfExists(moved);

        // File size and attributes
        System.out.println("Size: " + Files.size(file) + " bytes");
        System.out.println("Last modified: " + Files.getLastModifiedTime(file));
    }
}
```

---

## 4.3 Stream API with NIO.2

### Listing Directory Contents

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.stream.Stream;

public class NIO2StreamExample {
    public static void main(String[] args) throws IOException {
        Path dir = Paths.get("src");

        // List files in a directory (non-recursive)
        System.out.println("=== Files in directory ===");
        try (Stream<Path> paths = Files.list(dir)) {
            paths.forEach(System.out::println);
        }

        // Walk directory tree (recursive)
        System.out.println("\n=== All .java files ===");
        try (Stream<Path> paths = Files.walk(dir)) {
            paths.filter(p -> p.toString().endsWith(".java"))
                 .forEach(System.out::println);
        }

        // Find files matching pattern
        System.out.println("\n=== Find .txt files ===");
        try (Stream<Path> paths = Files.find(dir, 10,
                (path, attrs) -> path.toString().endsWith(".txt") && attrs.isRegularFile())) {
            paths.forEach(System.out::println);
        }

        // Read file lines as stream
        Path file = Paths.get("data.txt");
        if (Files.exists(file)) {
            try (Stream<String> lines = Files.lines(file)) {
                long wordCount = lines
                    .flatMap(line -> java.util.Arrays.stream(line.split("\\s+")))
                    .count();
                System.out.println("Word count: " + wordCount);
            }
        }
    }
}
```

> **Viva Q:** What is the difference between `Files.list()` and `Files.walk()`?
> `Files.list()` returns a stream of entries in a **single directory** (non-recursive). `Files.walk()` returns a stream of all entries in the directory tree **recursively**, traversing subdirectories to a specified depth. Both return `Stream<Path>` and should be used in try-with-resources.

---

## 4.4 JDBC Architecture

### JDBC Architecture

```
Java Application
      ↓
   JDBC API  (java.sql.*)
      ↓
 JDBC Driver Manager
      ↓
  JDBC Driver (e.g., MySQL Connector/J)
      ↓
   Database (MySQL, PostgreSQL, Oracle)
```

### JDBC URL Format

```
jdbc:<subprotocol>://<host>:<port>/<database>

Examples:
MySQL:      jdbc:mysql://localhost:3306/mydb
PostgreSQL: jdbc:postgresql://localhost:5432/mydb
Oracle:     jdbc:oracle:thin:@localhost:1521:mydb
SQLite:     jdbc:sqlite:mydb.db
```

### Setting Up JDBC (MySQL)

```java
// Add MySQL Connector/J to classpath
// Maven: mysql:mysql-connector-java:8.0.33

import java.sql.*;

public class JDBCSetup {
    // Connection parameters
    static final String URL = "jdbc:mysql://localhost:3306/studentdb";
    static final String USER = "root";
    static final String PASSWORD = "password";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
```

---

## 4.5 CRUD Operations with JDBC

### Complete CRUD Example

```java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

class Student {
    int id;
    String name;
    String email;
    double gpa;

    Student(int id, String name, String email, double gpa) {
        this.id = id; this.name = name; this.email = email; this.gpa = gpa;
    }

    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "', email='" + email + "', gpa=" + gpa + "}";
    }
}

public class StudentDAO {
    private static final String URL = "jdbc:mysql://localhost:3306/studentdb";
    private static final String USER = "root";
    private static final String PASS = "password";

    // CREATE — Insert
    public void insertStudent(Student student) throws SQLException {
        String sql = "INSERT INTO students (name, email, gpa) VALUES (?, ?, ?)";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, student.name);
            pstmt.setString(2, student.email);
            pstmt.setDouble(3, student.gpa);
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) inserted.");
        }
    }

    // READ — Select All
    public List<Student> getAllStudents() throws SQLException {
        List<Student> students = new ArrayList<>();
        String sql = "SELECT * FROM students";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                students.add(new Student(
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getString("email"),
                    rs.getDouble("gpa")
                ));
            }
        }
        return students;
    }

    // READ — Select by ID
    public Student getStudentById(int id) throws SQLException {
        String sql = "SELECT * FROM students WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setInt(1, id);
            try (ResultSet rs = pstmt.executeQuery()) {
                if (rs.next()) {
                    return new Student(rs.getInt("id"), rs.getString("name"),
                        rs.getString("email"), rs.getDouble("gpa"));
                }
            }
        }
        return null;
    }

    // UPDATE
    public void updateStudent(Student student) throws SQLException {
        String sql = "UPDATE students SET name = ?, email = ?, gpa = ? WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, student.name);
            pstmt.setString(2, student.email);
            pstmt.setDouble(3, student.gpa);
            pstmt.setInt(4, student.id);
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) updated.");
        }
    }

    // DELETE
    public void deleteStudent(int id) throws SQLException {
        String sql = "DELETE FROM students WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setInt(1, id);
            int rows = pstmt.executeUpdate();
            System.out.println(rows + " row(s) deleted.");
        }
    }

    // Main
    public static void main(String[] args) {
        StudentDAO dao = new StudentDAO();
        try {
            // Create
            dao.insertStudent(new Student(0, "Alice", "alice@email.com", 9.2));
            dao.insertStudent(new Student(0, "Bob", "bob@email.com", 8.5));

            // Read all
            System.out.println("\n=== All Students ===");
            dao.getAllStudents().forEach(System.out::println);

            // Update
            dao.updateStudent(new Student(1, "Alice Smith", "alice.smith@email.com", 9.5));

            // Read by ID
            System.out.println("\n=== Student ID 1 ===");
            System.out.println(dao.getStudentById(1));

            // Delete
            dao.deleteStudent(2);

            // Final list
            System.out.println("\n=== Final List ===");
            dao.getAllStudents().forEach(System.out::println);
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

> **Viva Q:** Why should you use PreparedStatement instead of Statement?
> `PreparedStatement` is preferred because: (1) **Security** — prevents SQL injection by parameterizing queries (user input is never treated as SQL), (2) **Performance** — the SQL query is pre-compiled once and can be executed multiple times with different parameters, (3) **Readability** — cleaner code with `?` placeholders instead of string concatenation.

---

## 4.6 Specifying JDBC Driver Information Externally

### Using Properties File

```properties
# db.properties
db.url=jdbc:mysql://localhost:3306/studentdb
db.user=root
db.password=password
db.driver=com.mysql.cj.jdbc.Driver
```

```java
import java.io.*;
import java.sql.*;
import java.util.Properties;

public class ExternalConfig {
    public static Connection getConnection() throws SQLException, IOException {
        Properties props = new Properties();
        try (InputStream input = new FileInputStream("db.properties")) {
            props.load(input);
        }

        String url = props.getProperty("db.url");
        String user = props.getProperty("db.user");
        String password = props.getProperty("db.password");

        return DriverManager.getConnection(url, user, password);
    }
}
```

> **Viva Q:** Why should JDBC driver information be specified externally?
> Storing database credentials and driver info externally (in properties files, environment variables, or config files) allows: (1) Changing database configuration without recompiling code, (2) Keeping credentials out of source code (security), (3) Different configurations for development, testing, and production environments.

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Path | `Paths.get()` / `Path.of()`; methods: `getFileName()`, `getParent()`, `resolve()`, `relativize()`, `normalize()` |
| Files | Static utility: `readString()`, `writeString()`, `copy()`, `move()`, `delete()`, `exists()`, `size()` |
| NIO.2 + Stream | `Files.list()` (flat), `Files.walk()` (recursive), `Files.lines()` (read file as stream) |
| JDBC | API for database connectivity; `DriverManager` → `Connection` → `PreparedStatement` → `ResultSet` |
| PreparedStatement | Parameterized queries with `?`; prevents SQL injection; faster than Statement |
| ResultSet | `next()` to iterate rows; `getString()`, `getInt()`, `getDouble()` to read columns |
| CRUD | INSERT (`executeUpdate`), SELECT (`executeQuery`), UPDATE (`executeUpdate`), DELETE (`executeUpdate`) |
| try-with-resources | Always use with Connection, Statement, ResultSet for automatic resource cleanup |
| External Config | Store DB credentials in properties files, not source code |
