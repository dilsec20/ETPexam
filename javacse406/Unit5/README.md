# Unit 5: JSP and Java Date/Time API

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **JSP (JavaServer Pages)** | A server-side technology that allows embedding Java code within HTML pages to create dynamic web content. JSP files have `.jsp` extension. |
| **JSP Container** | A component of the web server (e.g., Apache Tomcat) that processes JSP pages, converts them into Servlets, compiles, and executes them. |
| **JSP Lifecycle** | The phases a JSP page goes through: Translation → Compilation → Class Loading → Instantiation → Initialization (`jspInit()`) → Request Processing (`_jspService()`) → Destruction (`jspDestroy()`). |
| **Scriptlet Tag** | `<% ... %>` — embeds Java code that executes during request processing. Code is placed inside the `_jspService()` method. |
| **Expression Tag** | `<%= ... %>` — evaluates a Java expression and inserts the result (as String) directly into the HTML output. |
| **Declaration Tag** | `<%! ... %>` — declares methods and variables at the class level of the generated Servlet (outside `_jspService()`). |
| **Directive** | `<%@ ... %>` — provides instructions to the JSP container. Types: `page`, `include`, `taglib`. |
| **Implicit Objects** | Pre-defined objects available in every JSP page without explicit declaration: `request`, `response`, `session`, `out`, `application`, `config`, `pageContext`, `page`, `exception`. |
| **JSP Action Tags** | XML-like tags that perform actions: `<jsp:include>`, `<jsp:forward>`, `<jsp:useBean>`, `<jsp:setProperty>`, `<jsp:getProperty>`. |
| **LocalDate** | A class in `java.time` (Java 8+) representing a date without time or timezone (e.g., 2026-08-31). |
| **LocalTime** | A class representing time without date or timezone (e.g., 14:30:00). |
| **LocalDateTime** | A class combining date and time without timezone (e.g., 2026-08-31T14:30:00). |
| **ZonedDateTime** | A class representing date-time with a timezone (e.g., 2026-08-31T14:30:00+05:30[Asia/Kolkata]). |
| **Period** | Represents a date-based amount of time (years, months, days). Used for differences between dates. |
| **Duration** | Represents a time-based amount of time (hours, minutes, seconds, nanoseconds). Used for differences between times. |
| **DateTimeFormatter** | A class for formatting and parsing date-time objects to/from strings. |

---

## 5.1 Lifecycle of a JSP Page

### JSP Lifecycle Phases

```
1. Translation    : JSP → Servlet (.java file)
2. Compilation    : .java → .class (bytecode)
3. Class Loading  : Load .class into memory
4. Instantiation  : Create Servlet instance
5. Initialization : Call jspInit() (once)
6. Request Processing : Call _jspService() (for each request)
7. Destruction    : Call jspDestroy() (once, on shutdown)
```

```
  Client Request
       ↓
  ┌──────────────┐
  │  JSP Page    │  (.jsp file)
  │  (index.jsp) │
  └──────┬───────┘
         ↓  Translation (first request only)
  ┌──────────────┐
  │  Servlet     │  (index_jsp.java)
  └──────┬───────┘
         ↓  Compilation (first request only)
  ┌──────────────┐
  │  Class File  │  (index_jsp.class)
  └──────┬───────┘
         ↓  Execute _jspService()
  ┌──────────────┐
  │   Response   │  (HTML sent to client)
  └──────────────┘
```

```java
<%!
    // Called once when JSP is first loaded
    public void jspInit() {
        System.out.println("JSP Initialized");
    }

    // Called once when JSP is being destroyed
    public void jspDestroy() {
        System.out.println("JSP Destroyed");
    }
%>
```

> **Viva Q:** What is the lifecycle of a JSP page?
> 1. **Translation** — JSP container converts `.jsp` file into a Servlet (`.java` file)
> 2. **Compilation** — The generated Servlet is compiled into bytecode (`.class`)
> 3. **Instantiation** — An instance of the Servlet class is created
> 4. **Initialization** — `jspInit()` is called once
> 5. **Request Processing** — `_jspService()` is called for every client request
> 6. **Destruction** — `jspDestroy()` is called when the JSP is removed from service
> Steps 1-3 happen only on the first request or when the JSP file is modified.

---

## 5.2 Directory Structure of JSP

```
WebApplication/
├── WEB-INF/
│   ├── web.xml              ← Deployment descriptor
│   ├── classes/             ← Compiled Java classes
│   └── lib/                 ← JAR libraries
├── index.jsp                ← JSP pages
├── about.jsp
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
    └── logo.png
```

### web.xml (Deployment Descriptor)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="4.0">
    <display-name>My JSP App</display-name>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>

    <servlet>
        <servlet-name>MyServlet</servlet-name>
        <servlet-class>com.example.MyServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>MyServlet</servlet-name>
        <url-pattern>/myservlet</url-pattern>
    </servlet-mapping>
</web-app>
```

---

## 5.3 JSP Scripting Elements

### Scriptlet Tag `<% ... %>`

Embeds Java code in JSP. Code goes inside `_jspService()` method.

```jsp
<%@ page language="java" contentType="text/html" %>
<html>
<body>
    <h2>Scriptlet Example</h2>
    <%
        String name = "John";
        int age = 25;
        out.println("<p>Name: " + name + "</p>");
        out.println("<p>Age: " + age + "</p>");

        // Loop
        for (int i = 1; i <= 5; i++) {
            out.println("<p>Item " + i + "</p>");
        }
    %>
</body>
</html>
```

### Expression Tag `<%= ... %>`

Evaluates expression and inserts result as String into output.

```jsp
<html>
<body>
    <h2>Expression Example</h2>
    <p>Current Date: <%= new java.util.Date() %></p>
    <p>5 + 3 = <%= 5 + 3 %></p>
    <p>Welcome, <%= request.getParameter("name") %>!</p>
</body>
</html>
```

### Declaration Tag `<%! ... %>`

Declares variables and methods at class level (outside `_jspService()`).

```jsp
<%!
    private int visitCount = 0;

    public int factorial(int n) {
        if (n <= 1) return 1;
        return n * factorial(n - 1);
    }
%>

<html>
<body>
    <h2>Declaration Example</h2>
    <p>Visit count: <%= ++visitCount %></p>
    <p>Factorial of 5: <%= factorial(5) %></p>
</body>
</html>
```

### Directive Tag `<%@ ... %>`

```jsp
<%-- Page directive --%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
         import="java.util.*, java.text.*"
         errorPage="error.jsp"
         session="true" %>

<%-- Include directive (static inclusion at translation time) --%>
<%@ include file="header.jsp" %>

<%-- Taglib directive --%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
```

> **Viva Q:** What is the difference between Scriptlet, Expression, and Declaration tags?
> - **Scriptlet `<% %>`**: Executes Java code inside `_jspService()`. Does not produce output directly (use `out.println()`).
> - **Expression `<%= %>`**: Evaluates an expression and inserts the result as text. No semicolon needed.
> - **Declaration `<%! %>`**: Declares class-level variables and methods (outside `_jspService()`). Variables persist across requests.

---

## 5.4 JSP Implicit Objects

| Object | Type | Description |
|--------|------|-------------|
| `request` | `HttpServletRequest` | Client request data (parameters, headers) |
| `response` | `HttpServletResponse` | Server response to client |
| `out` | `JspWriter` | Output stream to write to the response |
| `session` | `HttpSession` | User session across requests |
| `application` | `ServletContext` | Shared context for the entire web application |
| `config` | `ServletConfig` | Configuration for the current JSP/Servlet |
| `pageContext` | `PageContext` | Provides access to all scopes and implicit objects |
| `page` | `Object` | Reference to the current JSP page instance (`this`) |
| `exception` | `Throwable` | Exception object (only in error pages with `isErrorPage="true"`) |

### Using Implicit Objects

```jsp
<%@ page language="java" contentType="text/html" session="true" %>
<html>
<body>
    <h2>Implicit Objects Demo</h2>

    <%-- request: get parameters --%>
    <p>User: <%= request.getParameter("username") %></p>
    <p>Method: <%= request.getMethod() %></p>
    <p>Remote Address: <%= request.getRemoteAddr() %></p>

    <%-- session: store/retrieve data --%>
    <%
        session.setAttribute("visitTime", new java.util.Date());
    %>
    <p>Session ID: <%= session.getId() %></p>
    <p>Visit Time: <%= session.getAttribute("visitTime") %></p>

    <%-- application: shared across all users --%>
    <%
        Integer count = (Integer) application.getAttribute("totalVisits");
        if (count == null) count = 0;
        application.setAttribute("totalVisits", ++count);
    %>
    <p>Total Site Visits: <%= application.getAttribute("totalVisits") %></p>

    <%-- out: write output --%>
    <% out.println("<p>Written using out.println()</p>"); %>
</body>
</html>
```

> **Viva Q:** Name the 9 JSP implicit objects and their purpose.
> 1. **request** — access HTTP request parameters and headers
> 2. **response** — send HTTP response to client
> 3. **out** — write content to response output
> 4. **session** — store user-specific data across requests
> 5. **application** — store data shared across all users (ServletContext)
> 6. **config** — access servlet configuration
> 7. **pageContext** — access all scopes and other implicit objects
> 8. **page** — reference to the current JSP instance
> 9. **exception** — access exception in error pages

---

## 5.5 JSP Action Tags

### `<jsp:include>` — Dynamic Inclusion

```jsp
<%-- Include at request time (dynamic) --%>
<jsp:include page="header.jsp">
    <jsp:param name="title" value="Home Page" />
</jsp:include>

<h1>Main Content</h1>

<jsp:include page="footer.jsp" />
```

### `<jsp:forward>` — Forward Request

```jsp
<%-- Forward to another page --%>
<jsp:forward page="welcome.jsp">
    <jsp:param name="status" value="success" />
</jsp:forward>
```

### `<jsp:useBean>` — JavaBean Integration

```java
// Student.java (JavaBean)
package com.example;

public class Student implements java.io.Serializable {
    private String name;
    private int age;

    public Student() { }  // No-arg constructor (required)

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```

```jsp
<%-- Use JavaBean in JSP --%>
<jsp:useBean id="student" class="com.example.Student" scope="session" />
<jsp:setProperty name="student" property="name" value="Alice" />
<jsp:setProperty name="student" property="age" value="20" />

<p>Name: <jsp:getProperty name="student" property="name" /></p>
<p>Age: <jsp:getProperty name="student" property="age" /></p>
```

> **Viva Q:** What is the difference between `<%@ include file="..." %>` and `<jsp:include page="..." />`?
> `<%@ include %>` is a **directive** that includes the file content at **translation time** (static inclusion — content is merged into one Servlet). `<jsp:include>` is an **action tag** that includes the output at **request time** (dynamic inclusion — each page is compiled separately and output is merged). Use directive for rarely-changing content (headers) and action tag for dynamic content.

---

## 5.6 Java Date/Time API (java.time)

### Creating Date-Based Events

```java
import java.time.*;

public class DateExample {
    public static void main(String[] args) {
        // Current date
        LocalDate today = LocalDate.now();
        System.out.println("Today: " + today);  // 2026-08-31

        // Specific date
        LocalDate birthday = LocalDate.of(2000, Month.MARCH, 15);
        LocalDate parsed = LocalDate.parse("2026-12-25");

        // Date components
        System.out.println("Year: " + today.getYear());          // 2026
        System.out.println("Month: " + today.getMonth());        // AUGUST
        System.out.println("Day: " + today.getDayOfMonth());     // 31
        System.out.println("Day of Week: " + today.getDayOfWeek()); // SUNDAY
        System.out.println("Day of Year: " + today.getDayOfYear()); // 243

        // Date manipulation (immutable — returns new object)
        LocalDate tomorrow = today.plusDays(1);
        LocalDate nextMonth = today.plusMonths(1);
        LocalDate lastYear = today.minusYears(1);

        // Comparison
        System.out.println("Is before: " + birthday.isBefore(today));  // true
        System.out.println("Is after: " + birthday.isAfter(today));    // false
        System.out.println("Is leap year: " + today.isLeapYear());     // false
    }
}
```

---

### Creating Time-Based Events

```java
import java.time.*;

public class TimeExample {
    public static void main(String[] args) {
        // Current time
        LocalTime now = LocalTime.now();
        System.out.println("Now: " + now);  // 14:30:45.123

        // Specific time
        LocalTime meeting = LocalTime.of(10, 30);          // 10:30
        LocalTime precise = LocalTime.of(14, 30, 45);      // 14:30:45
        LocalTime parsed = LocalTime.parse("09:15:30");

        // Time components
        System.out.println("Hour: " + now.getHour());
        System.out.println("Minute: " + now.getMinute());
        System.out.println("Second: " + now.getSecond());

        // Time manipulation
        LocalTime later = now.plusHours(2);
        LocalTime earlier = now.minusMinutes(30);

        // Comparison
        System.out.println("Is before noon: " + now.isBefore(LocalTime.NOON));
    }
}
```

---

### Combining Date and Time

```java
import java.time.*;

public class DateTimeExample {
    public static void main(String[] args) {
        // Current date-time
        LocalDateTime now = LocalDateTime.now();
        System.out.println("Now: " + now);  // 2026-08-31T14:30:45

        // Specific date-time
        LocalDateTime event = LocalDateTime.of(2026, 12, 25, 10, 0);
        LocalDateTime combined = LocalDateTime.of(
            LocalDate.of(2026, 12, 25),
            LocalTime.of(10, 0)
        );

        // Manipulation
        LocalDateTime nextWeek = now.plusWeeks(1);
        LocalDateTime twoHoursLater = now.plusHours(2);

        // Convert between types
        LocalDate date = now.toLocalDate();
        LocalTime time = now.toLocalTime();
    }
}
```

---

### Working with Time Zones

```java
import java.time.*;

public class ZonedDateTimeExample {
    public static void main(String[] args) {
        // Current date-time with timezone
        ZonedDateTime now = ZonedDateTime.now();
        System.out.println("Now: " + now);
        // 2026-08-31T14:30:45+05:30[Asia/Kolkata]

        // Specific timezone
        ZonedDateTime nyTime = ZonedDateTime.now(ZoneId.of("America/New_York"));
        ZonedDateTime tokyoTime = ZonedDateTime.now(ZoneId.of("Asia/Tokyo"));
        ZonedDateTime londonTime = ZonedDateTime.now(ZoneId.of("Europe/London"));

        System.out.println("New York: " + nyTime);
        System.out.println("Tokyo: " + tokyoTime);
        System.out.println("London: " + londonTime);

        // Convert between timezones
        ZonedDateTime indiaTime = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
        ZonedDateTime convertedToNY = indiaTime.withZoneSameInstant(ZoneId.of("America/New_York"));
        System.out.println("India: " + indiaTime);
        System.out.println("Same moment in NY: " + convertedToNY);

        // List all available zones
        // ZoneId.getAvailableZoneIds().stream().sorted().forEach(System.out::println);

        // Instant — machine timestamp (UTC)
        Instant timestamp = Instant.now();
        System.out.println("Timestamp: " + timestamp);  // 2026-08-31T09:00:45Z
    }
}
```

> **Viva Q:** What is the difference between LocalDateTime and ZonedDateTime?
> `LocalDateTime` represents a date-time without any timezone information. It is suitable for events that are interpreted in the local context (birthdays, meeting times at a known location). `ZonedDateTime` includes full timezone information (offset + zone ID) and is used when you need to work across timezones (scheduling international calls, flight times).

---

### Timestamps, Periods, and Durations

```java
import java.time.*;
import java.time.temporal.ChronoUnit;

public class PeriodDurationExample {
    public static void main(String[] args) {
        // Period — date-based (years, months, days)
        LocalDate start = LocalDate.of(2024, 1, 1);
        LocalDate end = LocalDate.of(2026, 8, 31);
        Period period = Period.between(start, end);
        System.out.println("Period: " + period);  // P2Y7M30D
        System.out.println("Years: " + period.getYears());   // 2
        System.out.println("Months: " + period.getMonths()); // 7
        System.out.println("Days: " + period.getDays());     // 30

        // Create period
        Period twoYears = Period.ofYears(2);
        Period threeMonths = Period.ofMonths(3);
        LocalDate futureDate = LocalDate.now().plus(twoYears);

        // Duration — time-based (hours, minutes, seconds)
        LocalTime startTime = LocalTime.of(9, 0);
        LocalTime endTime = LocalTime.of(17, 30);
        Duration duration = Duration.between(startTime, endTime);
        System.out.println("Duration: " + duration);           // PT8H30M
        System.out.println("Hours: " + duration.toHours());    // 8
        System.out.println("Minutes: " + duration.toMinutes()); // 510

        // Create duration
        Duration twoHours = Duration.ofHours(2);
        Duration thirtyMinutes = Duration.ofMinutes(30);

        // ChronoUnit — calculate difference
        long daysBetween = ChronoUnit.DAYS.between(start, end);
        System.out.println("Total days: " + daysBetween);  // 973

        // Instant — timestamp
        Instant now = Instant.now();
        Instant later = now.plus(Duration.ofHours(5));
        Duration diff = Duration.between(now, later);
        System.out.println("Difference: " + diff);  // PT5H
    }
}
```

> **Viva Q:** What is the difference between Period and Duration?
> `Period` measures date-based amounts (years, months, days) — used for differences between `LocalDate` objects. `Duration` measures time-based amounts (hours, minutes, seconds, nanoseconds) — used for differences between `LocalTime` or `Instant` objects. Example: Period = "2 years, 3 months, 5 days"; Duration = "8 hours, 30 minutes".

---

### Formatting Dates and Times

```java
import java.time.*;
import java.time.format.DateTimeFormatter;

public class FormatterExample {
    public static void main(String[] args) {
        LocalDateTime now = LocalDateTime.now();

        // Predefined formatters
        System.out.println(now.format(DateTimeFormatter.ISO_LOCAL_DATE));       // 2026-08-31
        System.out.println(now.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME));  // 2026-08-31T14:30:45

        // Custom formatters
        DateTimeFormatter custom1 = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        System.out.println(now.format(custom1));  // 31/08/2026

        DateTimeFormatter custom2 = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm:ss");
        System.out.println(now.format(custom2));  // 31-Aug-2026 14:30:45

        DateTimeFormatter custom3 = DateTimeFormatter.ofPattern("EEEE, MMMM dd, yyyy");
        System.out.println(now.format(custom3));  // Sunday, August 31, 2026

        DateTimeFormatter custom4 = DateTimeFormatter.ofPattern("hh:mm a");
        System.out.println(now.toLocalTime().format(custom4));  // 02:30 PM

        // Parsing string to date
        String dateString = "25/12/2026";
        LocalDate parsedDate = LocalDate.parse(dateString, custom1);
        System.out.println("Parsed: " + parsedDate);  // 2026-12-25

        // Zoned formatting
        ZonedDateTime zdt = ZonedDateTime.now();
        DateTimeFormatter zoneFmt = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm z");
        System.out.println(zdt.format(zoneFmt));  // 31/08/2026 14:30 IST
    }
}
```

### Common Format Patterns

| Symbol | Meaning | Example |
|--------|---------|---------|
| `yyyy` | Year | 2026 |
| `MM` | Month (number) | 08 |
| `MMM` | Month (short) | Aug |
| `MMMM` | Month (full) | August |
| `dd` | Day of month | 31 |
| `EEEE` | Day of week | Sunday |
| `HH` | Hour (24h) | 14 |
| `hh` | Hour (12h) | 02 |
| `mm` | Minute | 30 |
| `ss` | Second | 45 |
| `a` | AM/PM | PM |
| `z` | Timezone | IST |

> **Viva Q:** How do you format a LocalDate to "dd-MMM-yyyy" format?
> Use `DateTimeFormatter.ofPattern("dd-MMM-yyyy")` and call `localDate.format(formatter)`. Example: `LocalDate.now().format(DateTimeFormatter.ofPattern("dd-MMM-yyyy"))` produces `"31-Aug-2026"`. To parse a string back, use `LocalDate.parse("31-Aug-2026", formatter)`.

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| JSP Lifecycle | Translation → Compilation → Instantiation → Init → Service → Destroy |
| Scriptlet `<% %>` | Java code in `_jspService()`; use `out.println()` for output |
| Expression `<%= %>` | Evaluates and inserts result as text; no semicolon |
| Declaration `<%! %>` | Class-level variables/methods; persist across requests |
| Implicit Objects | `request`, `response`, `out`, `session`, `application` — available automatically |
| Action Tags | `<jsp:include>`, `<jsp:forward>`, `<jsp:useBean>`, `<jsp:setProperty>`, `<jsp:getProperty>` |
| LocalDate | Date without time: `LocalDate.now()`, `of()`, `parse()`; immutable |
| LocalTime | Time without date: `LocalTime.now()`, `of()`, `plusHours()` |
| LocalDateTime | Combined date-time: `LocalDateTime.now()`; `toLocalDate()`, `toLocalTime()` |
| ZonedDateTime | Date-time with timezone: `ZonedDateTime.now(ZoneId.of("..."))` |
| Period | Date-based difference: years, months, days; `Period.between()` |
| Duration | Time-based difference: hours, minutes, seconds; `Duration.between()` |
| DateTimeFormatter | `ofPattern("dd/MM/yyyy")` for custom formatting; `format()` and `parse()` |
