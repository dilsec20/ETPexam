# Unit 6: Version Control, Debugging and Application Quality

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Unit Testing** | Testing individual units of code (functions, classes) in isolation to verify they produce correct results. Uses JUnit framework in Android. |
| **JUnit** | A popular Java/Kotlin testing framework for writing and running unit tests. Provides annotations like `@Test`, `@Before`, `@After` and assertion methods like `assertEquals`. |
| **Compose UI Testing** | Testing Jetpack Compose UI elements using `ComposeTestRule` to verify that composables render correctly and respond to user interactions. |
| **Logcat** | Android's logging system that displays system messages, app logs, stack traces, and debug output. Accessed via Android Studio's Logcat window. |
| **Debugger** | A tool in Android Studio that lets you pause app execution at breakpoints, inspect variable values, step through code line-by-line, and evaluate expressions. |
| **Breakpoint** | A marker set on a line of code that causes the debugger to pause execution at that point, allowing inspection of the app's state. |
| **Stack Trace** | A list of method calls leading to an exception/crash, showing the exact file and line number where the error occurred. Read from bottom (origin) to top (crash point). |
| **Git** | A distributed version control system that tracks changes in source code, enables collaboration, and maintains a history of every modification. |
| **Repository** | A directory tracked by Git that contains the project files plus a `.git` folder with the complete version history. |
| **Commit** | A snapshot of the project at a specific point in time. Each commit has a unique hash, author, timestamp, and message. |
| **Branch** | An independent line of development. The default branch is `main` (or `master`). Feature branches allow parallel development. |
| **Merge** | Combining changes from one branch into another. Can be fast-forward or create a merge commit. |
| **Pull Request (PR)** | A GitHub feature for proposing changes from one branch to another. Enables code review, discussion, and approval before merging. |
| **Merge Conflict** | Occurs when Git cannot automatically merge changes because two branches modified the same lines of the same file. Must be resolved manually. |

---

## 6.1 Introduction to Android Application Quality

### What Makes a Quality App?

| Quality Aspect | Description |
|---------------|-------------|
| **Reliability** | App doesn't crash; handles errors gracefully |
| **Performance** | Fast startup, smooth scrolling, low memory usage |
| **Correctness** | Business logic works as expected |
| **Maintainability** | Code is readable, well-structured, and easy to modify |
| **Testability** | Code is designed to be easily tested |

### Quality Assurance Strategies

```
┌─────────────────────────────────────────┐
│          Testing Pyramid                 │
│                                         │
│              /  \       UI Tests        │
│             / UI \      (slow, few)     │
│            /──────\                      │
│           / Integr. \   Integration     │
│          /──────────\   (medium)        │
│         /   Unit     \  Unit Tests      │
│        /──────────────\ (fast, many)    │
└─────────────────────────────────────────┘
```

> **Viva Q:** What is the Testing Pyramid and why is it important?
> The Testing Pyramid suggests having many **unit tests** (fast, isolated), fewer **integration tests** (test component interactions), and fewest **UI tests** (slow, fragile). This strategy gives fast feedback, high coverage, and reliable test suites. Unit tests form the foundation because they are fast and pinpoint failures precisely.

---

## 6.2 Basic Unit Testing using JUnit

### Setup

```kotlin
// build.gradle.kts
dependencies {
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
}
```

### Writing Unit Tests

```kotlin
// Class to test
class Calculator {
    fun add(a: Int, b: Int): Int = a + b
    fun subtract(a: Int, b: Int): Int = a - b
    fun multiply(a: Int, b: Int): Int = a * b
    fun divide(a: Int, b: Int): Int {
        if (b == 0) throw ArithmeticException("Cannot divide by zero")
        return a / b
    }
}

// Test class (in src/test/java/...)
class CalculatorTest {
    
    private lateinit var calculator: Calculator
    
    @Before
    fun setUp() {
        calculator = Calculator()
    }
    
    @Test
    fun `add two positive numbers`() {
        val result = calculator.add(3, 5)
        assertEquals(8, result)
    }
    
    @Test
    fun `subtract returns correct difference`() {
        assertEquals(2, calculator.subtract(5, 3))
    }
    
    @Test
    fun `multiply returns correct product`() {
        assertEquals(15, calculator.multiply(3, 5))
    }
    
    @Test
    fun `divide returns correct quotient`() {
        assertEquals(4, calculator.divide(20, 5))
    }
    
    @Test(expected = ArithmeticException::class)
    fun `divide by zero throws exception`() {
        calculator.divide(10, 0)
    }
    
    @After
    fun tearDown() {
        // Clean up resources if needed
    }
}
```

### JUnit Annotations

| Annotation | Description |
|-----------|-------------|
| `@Test` | Marks a method as a test case |
| `@Before` | Runs before each test method (setup) |
| `@After` | Runs after each test method (cleanup) |
| `@BeforeClass` | Runs once before all tests in the class (static) |
| `@AfterClass` | Runs once after all tests in the class (static) |
| `@Ignore` | Skips the test |
| `@Test(expected = ...)` | Test passes if the specified exception is thrown |
| `@Test(timeout = ...)` | Test fails if it takes longer than specified milliseconds |

### JUnit Assertion Methods

```kotlin
@Test
fun `assertion examples`() {
    assertEquals(4, 2 + 2)             // Check equality
    assertNotEquals(5, 2 + 2)          // Check inequality
    assertTrue(4 > 2)                  // Check true
    assertFalse(2 > 4)                 // Check false
    assertNull(null)                   // Check null
    assertNotNull("hello")             // Check not null
    assertSame(obj1, obj1)             // Check same reference
    assertArrayEquals(intArrayOf(1,2), intArrayOf(1,2))  // Array equality
}
```

### Testing ViewModel

```kotlin
class CounterViewModelTest {
    
    @Test
    fun `increment increases count by 1`() {
        val viewModel = CounterViewModel()
        
        viewModel.increment()
        
        assertEquals(1, viewModel.count.value)
    }
    
    @Test
    fun `decrement decreases count by 1`() {
        val viewModel = CounterViewModel()
        viewModel.increment()  // count = 1
        
        viewModel.decrement()
        
        assertEquals(0, viewModel.count.value)
    }
    
    @Test
    fun `count should not go below zero`() {
        val viewModel = CounterViewModel()
        
        viewModel.decrement()
        
        assertEquals(0, viewModel.count.value)
    }
}
```

### Testing Suspend Functions with Coroutines

```kotlin
class UserRepositoryTest {
    
    @Test
    fun `fetchUser returns user with correct name`() = runTest {
        val repository = FakeUserRepository()
        
        val user = repository.getUser("1")
        
        assertEquals("John", user.name)
    }
    
    @Test
    fun `fetchUser throws exception for invalid id`() = runTest {
        val repository = FakeUserRepository()
        
        assertThrows(NotFoundException::class.java) {
            runBlocking { repository.getUser("invalid") }
        }
    }
}

// Fake repository for testing
class FakeUserRepository : UserRepository {
    private val users = mapOf(
        "1" to User("1", "John", "john@email.com"),
        "2" to User("2", "Jane", "jane@email.com")
    )
    
    override suspend fun getUser(id: String): User {
        return users[id] ?: throw NotFoundException("User not found")
    }
}
```

> **Viva Q:** What is the purpose of `@Before` and `@After` annotations in JUnit?
> `@Before` runs before **each** test method, used to set up test fixtures (create objects, initialize data). `@After` runs after **each** test method, used to clean up resources (close connections, reset state). They ensure each test starts with a fresh state, making tests independent and repeatable.

---

## 6.3 Basic Jetpack Compose UI Testing

### Setup

```kotlin
// build.gradle.kts
dependencies {
    androidTestImplementation("androidx.compose.ui:ui-test-junit4:1.6.0")
    debugImplementation("androidx.compose.ui:ui-test-manifest:1.6.0")
}
```

### Writing Compose UI Tests

```kotlin
class GreetingScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun greeting_displays_hello_message() {
        composeTestRule.setContent {
            GreetingScreen(name = "John")
        }
        
        // Assert the greeting text is displayed
        composeTestRule
            .onNodeWithText("Hello, John!")
            .assertIsDisplayed()
    }
    
    @Test
    fun button_click_updates_text() {
        composeTestRule.setContent {
            CounterScreen()
        }
        
        // Initial state
        composeTestRule
            .onNodeWithText("Count: 0")
            .assertIsDisplayed()
        
        // Click increment button
        composeTestRule
            .onNodeWithText("Increment")
            .performClick()
        
        // Verify updated state
        composeTestRule
            .onNodeWithText("Count: 1")
            .assertIsDisplayed()
    }
}
```

### Common Testing APIs

| Finder | Description |
|--------|-------------|
| `onNodeWithText("...")` | Find node by displayed text |
| `onNodeWithTag("...")` | Find node by test tag |
| `onNodeWithContentDescription("...")` | Find node by content description |
| `onAllNodesWithText("...")` | Find all nodes matching text |

| Action | Description |
|--------|-------------|
| `performClick()` | Simulate a click/tap |
| `performTextInput("...")` | Type text into a text field |
| `performScrollTo()` | Scroll until the node is visible |
| `performTouchInput { swipeLeft() }` | Perform gesture |

| Assertion | Description |
|-----------|-------------|
| `assertIsDisplayed()` | Node is visible on screen |
| `assertIsNotDisplayed()` | Node is not visible |
| `assertExists()` | Node exists in the tree |
| `assertDoesNotExist()` | Node does not exist |
| `assertTextEquals("...")` | Node has exact text |
| `assertIsEnabled()` | Node is enabled |
| `assertIsSelected()` | Node is selected |

### Testing with Test Tags

```kotlin
// In Composable: add testTag
@Composable
fun LoginForm(onLogin: (String, String) -> Unit) {
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    
    Column {
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            modifier = Modifier.testTag("email_field")
        )
        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            modifier = Modifier.testTag("password_field")
        )
        Button(
            onClick = { onLogin(email, password) },
            modifier = Modifier.testTag("login_button")
        ) {
            Text("Login")
        }
    }
}

// In Test
class LoginFormTest {
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun login_form_submits_correct_values() {
        var loginEmail = ""
        var loginPassword = ""
        
        composeTestRule.setContent {
            LoginForm(onLogin = { email, password ->
                loginEmail = email
                loginPassword = password
            })
        }
        
        composeTestRule
            .onNodeWithTag("email_field")
            .performTextInput("test@email.com")
        
        composeTestRule
            .onNodeWithTag("password_field")
            .performTextInput("password123")
        
        composeTestRule
            .onNodeWithTag("login_button")
            .performClick()
        
        assertEquals("test@email.com", loginEmail)
        assertEquals("password123", loginPassword)
    }
}
```

> **Viva Q:** What is ComposeTestRule and how is it used?
> `ComposeTestRule` (created with `createComposeRule()`) is a JUnit rule that sets up the Compose testing environment. It provides `setContent {}` to render composables under test, and finder methods (`onNodeWithText`, `onNodeWithTag`) to locate UI elements and perform actions/assertions on them.

---

## 6.4 Debugging using Logcat and Android Studio Debugger

### Logcat

Logcat is Android's system log. Use the `Log` class to write messages:

```kotlin
import android.util.Log

class UserRepository {
    companion object {
        private const val TAG = "UserRepository"
    }
    
    suspend fun fetchUsers(): List<User> {
        Log.d(TAG, "fetchUsers: Starting network request")  // Debug
        
        try {
            val response = api.getUsers()
            Log.i(TAG, "fetchUsers: Received ${response.size} users")  // Info
            return response
        } catch (e: Exception) {
            Log.e(TAG, "fetchUsers: Failed to fetch users", e)  // Error (with stack trace)
            throw e
        }
    }
}
```

### Log Levels

| Level | Method | Use Case | Priority |
|-------|--------|----------|----------|
| **Verbose** | `Log.v()` | Detailed development logs | Lowest |
| **Debug** | `Log.d()` | Debugging information | Low |
| **Info** | `Log.i()` | General information | Medium |
| **Warn** | `Log.w()` | Potential issues | High |
| **Error** | `Log.e()` | Errors and exceptions | Highest |
| **Assert** | `Log.wtf()` | Should-never-happen failures | Critical |

### Filtering Logcat

In Android Studio's Logcat window:
- **By tag**: Type the TAG name (e.g., `UserRepository`)
- **By level**: Select minimum log level (Debug, Info, Error)
- **By package**: Filter by app package name
- **By PID**: Filter by process ID
- **Custom**: Combine filters with `tag:UserRepo level:error`

### Android Studio Debugger

**Step 1: Set Breakpoints**
- Click the gutter (left margin) next to a line number
- Red dot appears = breakpoint set

**Step 2: Run in Debug Mode**
- Click the "Debug" button (🐛) instead of "Run" (▶️)

**Step 3: Use Debug Controls**

| Control | Shortcut | Description |
|---------|----------|-------------|
| **Step Over** | F8 | Execute current line, move to next |
| **Step Into** | F7 | Enter the function being called |
| **Step Out** | Shift+F8 | Exit current function |
| **Resume** | F9 | Continue execution until next breakpoint |
| **Evaluate Expression** | Alt+F8 | Evaluate any expression with current state |

**Step 4: Inspect Variables**
- **Variables pane**: Shows all local variables and their values
- **Watches**: Add specific expressions to monitor
- **Inline values**: Variable values shown inline in the editor

### Conditional Breakpoints

Right-click a breakpoint to set conditions:
```
Condition: user.name == "John"     // Only breaks when condition is true
Log message: "User loaded: {user}"  // Logs without stopping (logpoint)
Hit count: 5                       // Only breaks on 5th hit
```

> **Viva Q:** What is the difference between Step Over, Step Into, and Step Out in the debugger?
> **Step Over (F8)**: Executes the current line as a whole (if it calls a function, runs the function completely and stops at the next line). **Step Into (F7)**: Enters the function being called to debug inside it. **Step Out (Shift+F8)**: Completes the current function and returns to the caller.

---

## 6.5 Exception and Crash Analysis

### Reading a Stack Trace

```
FATAL EXCEPTION: main
Process: com.example.myapp, PID: 12345
java.lang.NullPointerException: Cannot invoke method on null object
    at com.example.myapp.UserRepository.getUser(UserRepository.kt:25)    ← Crash point
    at com.example.myapp.UserViewModel.loadUser(UserViewModel.kt:18)
    at com.example.myapp.UserScreen$lambda-1(UserScreen.kt:42)
    at androidx.compose.runtime.internal.ComposableLambdaImpl.invoke(...)
```

**How to read:**
1. **Start from the top**: `NullPointerException` is the error type
2. **First line of your code**: `UserRepository.kt:25` is where the crash happened
3. **Call chain**: Follow down to see what called what
4. **Fix**: Go to `UserRepository.kt` line 25 and handle the null case

### Common Exceptions and Fixes

| Exception | Common Cause | Fix |
|-----------|-------------|-----|
| `NullPointerException` | Accessing null object | Use null safety (`?.`, `?:`, `!!` sparingly) |
| `IndexOutOfBoundsException` | Accessing invalid list index | Check `list.size` before accessing |
| `ClassCastException` | Invalid type cast | Use `as?` safe cast |
| `IllegalStateException` | Invalid object state | Validate state before operations |
| `NetworkOnMainThreadException` | Network call on main thread | Use `Dispatchers.IO` |
| `SecurityException` | Missing permission | Request runtime permission first |
| `OutOfMemoryError` | Loading large images/data | Use image loading libraries (Coil) |

### Try-Catch Best Practices

```kotlin
// ❌ Bad: Catching everything silently
try {
    riskyOperation()
} catch (e: Exception) {
    // Silent failure — bugs hidden!
}

// ✅ Good: Specific catches with logging
try {
    val user = repository.fetchUser(userId)
    _uiState.value = UiState.Success(user)
} catch (e: HttpException) {
    Log.e(TAG, "HTTP error: ${e.code()}", e)
    _uiState.value = UiState.Error("Server error: ${e.code()}")
} catch (e: IOException) {
    Log.e(TAG, "Network error", e)
    _uiState.value = UiState.Error("No internet connection")
}
```

> **Viva Q:** How do you read a stack trace to find the cause of a crash?
> Read from **top to bottom**: (1) The first line shows the exception type and message, (2) Scan the stack for the **first line of your own code** (not framework code), (3) The file name and line number tell you exactly where the crash occurred, (4) Read down the stack to understand the call chain that led to the crash. Go to the indicated line and fix the root cause.

---

## 6.6 Introduction to Version Control

### What is Version Control?

**Version Control** (or Source Control) is a system that records changes to files over time so you can:

- Track **who changed what and when**
- **Revert** to previous versions if something breaks
- **Collaborate** with multiple developers without overwriting each other's work
- **Branch** to work on features independently

### Types of Version Control

| Type | Description | Example |
|------|-------------|---------|
| **Local** | Tracks changes only on your machine | RCS |
| **Centralized** | Single central server; requires network | SVN, Perforce |
| **Distributed** | Every developer has a full copy of the repository | **Git**, Mercurial |

---

## 6.7 Git Fundamentals

### Basic Git Workflow

```
Working Directory → Staging Area → Local Repository → Remote Repository
     (edit)          (git add)       (git commit)        (git push)
```

### Essential Git Commands

```bash
# Initialize a new Git repository
git init

# Check the status of your files
git status

# Stage files for commit
git add filename.kt         # Stage a specific file
git add .                    # Stage all changed files

# Commit staged changes
git commit -m "Add user login feature"

# View commit history
git log
git log --oneline            # Compact view
git log --oneline --graph    # Visual branch graph

# Show changes
git diff                     # Unstaged changes
git diff --staged            # Staged changes

# Undo changes
git checkout -- filename.kt  # Discard unstaged changes in a file
git reset HEAD filename.kt   # Unstage a file
git revert <commit-hash>     # Create new commit that undoes a previous commit
```

### .gitignore

Create a `.gitignore` file to exclude files from version control:

```gitignore
# Android Studio
*.iml
.gradle/
/local.properties
.idea/
/build/
/captures/

# Kotlin
*.class
*.jar

# OS files
.DS_Store
Thumbs.db

# Secrets
*.keystore
google-services.json
```

> **Viva Q:** What are the three states/areas in Git?
> 1. **Working Directory** — where you edit files; untracked or modified files live here
> 2. **Staging Area (Index)** — files marked with `git add`; a preparation area for the next commit
> 3. **Repository (.git)** — committed snapshots stored in the local repository; the complete history

---

## 6.8 Local Repository Management

### Creating and Managing a Local Repository

```bash
# Create a new project directory
mkdir MyAndroidApp
cd MyAndroidApp

# Initialize Git
git init

# Create initial files
touch README.md
echo "# My Android App" > README.md

# Stage and commit
git add .
git commit -m "Initial commit: project setup"

# Make changes
# ... edit files ...
git status                   # See what changed
git add .
git commit -m "feat: Add login screen"

# View history
git log --oneline
# a1b2c3d feat: Add login screen
# d4e5f6g Initial commit: project setup
```

### Commit Message Best Practices

```bash
# Format: <type>: <description>
git commit -m "feat: Add user registration flow"
git commit -m "fix: Resolve crash on empty input"
git commit -m "docs: Update README with setup instructions"
git commit -m "refactor: Extract common UI components"
git commit -m "test: Add unit tests for Calculator class"
git commit -m "style: Format code with ktlint"
```

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `refactor` | Code restructuring (no behavior change) |
| `test` | Adding or updating tests |
| `style` | Code formatting (no logic change) |
| `chore` | Build system, dependencies, CI |

> **Viva Q:** What information does a Git commit contain?
> A Git commit contains: (1) **Snapshot** of all tracked files at that point, (2) **Unique SHA-1 hash** (e.g., `a1b2c3d`), (3) **Author name and email**, (4) **Timestamp**, (5) **Commit message** describing the change, (6) **Parent commit reference(s)** (links to previous commit).

---

## 6.9 GitHub Repository Management

### Connecting Local to Remote

```bash
# Create a repository on GitHub first, then:

# Add remote (one time)
git remote add origin https://github.com/username/MyAndroidApp.git

# Push to remote
git push -u origin main      # First push (-u sets upstream)
git push                     # Subsequent pushes

# Pull latest changes from remote
git pull origin main

# Clone an existing repository
git clone https://github.com/username/MyAndroidApp.git
```

### Remote Operations

```bash
# View remote repositories
git remote -v

# Fetch changes without merging
git fetch origin

# Pull (fetch + merge)
git pull origin main

# Push changes
git push origin main
git push origin feature-branch

# Delete remote branch
git push origin --delete feature-branch
```

> **Viva Q:** What is the difference between `git fetch` and `git pull`?
> `git fetch` downloads changes from the remote repository but does **not merge** them into your local branch — you can review them first. `git pull` is equivalent to `git fetch` + `git merge` — it downloads AND automatically merges the remote changes into your current branch.

---

## 6.10 Branching and Merging

### Creating and Switching Branches

```bash
# Create a new branch
git branch feature-login

# Switch to a branch
git checkout feature-login
# Or (newer syntax):
git switch feature-login

# Create and switch in one command
git checkout -b feature-login
# Or:
git switch -c feature-login

# List all branches
git branch              # Local branches
git branch -a           # All branches (including remote)

# Delete a branch
git branch -d feature-login        # Delete (only if merged)
git branch -D feature-login        # Force delete
```

### Merging

```bash
# Merge feature branch into main
git checkout main                  # Switch to target branch
git merge feature-login            # Merge feature into main

# Fast-forward merge (if no divergence)
# main: A → B → C
# feature: A → B → C → D → E
# After merge: A → B → C → D → E (main moves forward)

# Three-way merge (if branches diverged)
# main:    A → B → C → F
# feature: A → B → D → E
# After merge: A → B → C → F → G (merge commit)
#                    ↘ D → E ↗
```

### Typical Feature Branch Workflow

```bash
# 1. Start from updated main
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature-user-profile

# 3. Make changes and commit
git add .
git commit -m "feat: Add user profile screen"
git commit -m "feat: Add profile edit functionality"

# 4. Push feature branch to remote
git push origin feature-user-profile

# 5. Create Pull Request on GitHub

# 6. After PR is merged, clean up
git checkout main
git pull origin main
git branch -d feature-user-profile
```

> **Viva Q:** What is a branch in Git and why are branches used?
> A branch is an independent line of development that diverges from the main codebase. Branches are used to: (1) Develop new features without affecting stable code, (2) Fix bugs in isolation, (3) Allow multiple developers to work simultaneously, (4) Enable code review through pull requests before merging into main.

---

## 6.11 Pull Requests

### What is a Pull Request?

A **Pull Request (PR)** is a GitHub feature that lets you:
1. Propose changes from one branch to another
2. Request code review from teammates
3. Discuss changes through comments
4. Run automated checks (CI/CD)
5. Merge after approval

### Pull Request Workflow

```
1. Create feature branch → push to GitHub
2. Open Pull Request on GitHub (feature → main)
3. Add description, reviewers, labels
4. Reviewers comment and request changes
5. Developer addresses feedback and pushes updates
6. Reviewers approve
7. Merge PR (Merge Commit / Squash / Rebase)
8. Delete feature branch
```

### PR Best Practices

| Practice | Description |
|----------|-------------|
| **Small PRs** | Keep changes focused and small (< 400 lines) |
| **Descriptive title** | `feat: Add user profile screen` not `Update code` |
| **Description** | Explain what, why, and how |
| **Screenshots** | Include for UI changes |
| **Self-review** | Review your own PR before requesting others |
| **Link issues** | Reference related issues with `Fixes #123` |

> **Viva Q:** What is a Pull Request and why is it used in collaborative development?
> A Pull Request is a proposal to merge code changes from one branch into another. It is used for: (1) **Code Review** — teammates can review and comment on the code before it's merged, (2) **Quality Assurance** — automated tests can run on the PR, (3) **Discussion** — developers can discuss implementation choices, (4) **Documentation** — PRs create a record of what changed and why.

---

## 6.12 Conflict Resolution

### What is a Merge Conflict?

A **merge conflict** occurs when two branches modify the **same lines** of the **same file** and Git cannot automatically determine which version to keep.

### Example Conflict

```bash
# Alice's branch modifies line 5 of UserRepository.kt:
suspend fun getUser(id: Int): User = api.fetchUser(id)

# Bob's branch also modifies line 5 of UserRepository.kt:
suspend fun getUser(id: Int): User = dao.getUser(id) ?: api.fetchUser(id)

# When merging, Git creates a conflict:
<<<<<<< HEAD (Alice's version)
suspend fun getUser(id: Int): User = api.fetchUser(id)
=======
suspend fun getUser(id: Int): User = dao.getUser(id) ?: api.fetchUser(id)
>>>>>>> feature-bob (Bob's version)
```

### Resolving Conflicts

```bash
# Step 1: Git tells you about the conflict
git merge feature-bob
# CONFLICT (content): Merge conflict in UserRepository.kt

# Step 2: Open the file and manually edit
# Choose one version, combine both, or write something new:
suspend fun getUser(id: Int): User = dao.getUser(id) ?: api.fetchUser(id)

# Step 3: Mark as resolved
git add UserRepository.kt

# Step 4: Complete the merge
git commit -m "merge: Resolve conflict in UserRepository"
```

### Conflict Markers

```
<<<<<<< HEAD
Your current branch's version
=======
The incoming branch's version
>>>>>>> feature-branch
```

**To resolve**: Delete the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), keep the correct code, save the file, then `git add` and `git commit`.

> **Viva Q:** How do you resolve a merge conflict in Git?
> 1. **Identify** conflicting files (shown by `git status`)
> 2. **Open** each conflicting file and look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
> 3. **Edit** the file to keep the correct code (choose one version or combine both)
> 4. **Remove** the conflict markers
> 5. **Stage** the resolved file with `git add`
> 6. **Commit** to complete the merge with `git commit`

---

## 6.13 Collaborative Development Workflows

### Git Flow

```
main    ──●──────────●──────────●──────
           \        / \        /
develop   ──●──●──●────●──●──●────●──
               \  /        \  /
feature       ──●──        ──●──
```

### GitHub Flow (Simpler)

```
main    ──●──────●──────●──────
           \    /  \    /
feature   ──●──    ──●──
```

**Steps:**
1. Branch off `main`
2. Make commits
3. Open Pull Request
4. Code review
5. Merge to `main`

### Best Practices

| Practice | Description |
|----------|-------------|
| **Pull before push** | Always `git pull` before starting work |
| **Commit often** | Small, frequent commits with clear messages |
| **Use feature branches** | Never commit directly to `main` |
| **Review code** | All changes go through Pull Requests |
| **Write tests** | Tests prevent regressions |
| **Keep main stable** | Main should always be deployable |

> **Viva Q:** What is the difference between Git Flow and GitHub Flow?
> **Git Flow** uses multiple long-lived branches (main, develop, feature, release, hotfix) — good for scheduled releases. **GitHub Flow** is simpler with just `main` and short-lived feature branches — every merge to `main` is deployable. GitHub Flow is preferred for continuous deployment.

---

## 6.14 Practical Example: Git Workflow for Android Project

### Step-by-Step Git Workflow

```bash
# === Initial Setup ===
mkdir TaskManagerApp
cd TaskManagerApp
git init
echo "# Task Manager App" > README.md
echo ".gradle/\n/build/\n.idea/\nlocal.properties" > .gitignore
git add .
git commit -m "chore: Initial project setup"

# === Connect to GitHub ===
git remote add origin https://github.com/username/TaskManagerApp.git
git push -u origin main

# === Feature: Add Login Screen ===
git checkout -b feature/login-screen
# ... code the login screen ...
git add .
git commit -m "feat: Add login screen UI with email and password fields"
git commit -m "feat: Add login validation logic"
git push origin feature/login-screen
# → Open Pull Request on GitHub
# → After review and approval, merge PR
git checkout main
git pull origin main
git branch -d feature/login-screen

# === Feature: Add Task List ===
git checkout -b feature/task-list
# ... code the task list ...
git add .
git commit -m "feat: Add task list with Room database"
git commit -m "test: Add unit tests for TaskRepository"
git push origin feature/task-list
# → Open PR, review, merge

# === Hotfix: Fix Crash ===
git checkout main
git checkout -b hotfix/fix-null-crash
# ... fix the bug ...
git add .
git commit -m "fix: Handle null user in profile screen"
git push origin hotfix/fix-null-crash
# → Open PR, review, merge urgently

# === View History ===
git log --oneline --graph --all
# * a1b2c3d (HEAD -> main) fix: Handle null user in profile screen
# * d4e5f6g feat: Add task list with Room database
# * g7h8i9j test: Add unit tests for TaskRepository
# * k0l1m2n feat: Add login screen UI
# * o3p4q5r chore: Initial project setup
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Unit Testing | JUnit: `@Test`, `assertEquals`, `@Before`/`@After`; test ViewModels and Repositories in isolation |
| Compose UI Testing | `ComposeTestRule`, `onNodeWithText`, `performClick`, `assertIsDisplayed`; use `testTag` for reliable selectors |
| Logcat | `Log.d/i/w/e(TAG, msg)`; filter by tag, level, package; essential for runtime debugging |
| Debugger | Breakpoints, Step Over/Into/Out, Variables pane, Evaluate Expression; use for complex bugs |
| Exception Analysis | Read stack traces top-to-bottom; find first line of your code; fix root cause |
| Git Basics | `init`, `add`, `commit`, `status`, `log`; three areas: working dir → staging → repository |
| Local Repository | Commit early and often; meaningful messages; `.gitignore` for build files |
| GitHub | `push`, `pull`, `clone`, `fetch`; remote repository for collaboration |
| Branching | Feature branches for isolation; `checkout -b`, `merge`; never commit to main directly |
| Pull Requests | Propose changes, code review, discussion, automated checks, merge after approval |
| Conflict Resolution | Conflict markers (`<<<<<<<`), manual edit, `git add`, `git commit` |
| Collaborative Workflows | GitHub Flow (simple) vs Git Flow (structured); pull before push; feature branches |
