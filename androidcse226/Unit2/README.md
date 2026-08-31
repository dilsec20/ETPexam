# Unit 2: Kotlin Coroutines and Reactive Programming

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Coroutine** | A lightweight, suspendable computation in Kotlin that can execute asynchronously without blocking the main thread. Unlike threads, thousands of coroutines can run concurrently with minimal memory overhead. |
| **Suspending Function** | A function marked with the `suspend` keyword that can pause and resume its execution without blocking the thread. Can only be called from another suspending function or a coroutine. |
| **CoroutineScope** | Defines the lifecycle of coroutines. Every coroutine runs inside a scope; when the scope is cancelled, all its child coroutines are cancelled too. |
| **CoroutineContext** | A set of elements that define the behavior of a coroutine, including its Job, Dispatcher, CoroutineName, and CoroutineExceptionHandler. |
| **Dispatcher** | Determines which thread or thread pool a coroutine runs on. Main types: `Dispatchers.Main`, `Dispatchers.IO`, `Dispatchers.Default`, `Dispatchers.Unconfined`. |
| **Structured Concurrency** | A design principle where coroutines are organized in a parent-child hierarchy. A parent coroutine waits for all its children to complete, and cancellation propagates through the hierarchy. |
| **Job** | A handle to a coroutine that can be used to track its lifecycle (active, completed, cancelled) and cancel it. |
| **SupervisorJob** | A special Job where the failure of one child does not cancel the parent or other children. |
| **Flow** | A cold, asynchronous data stream that emits values sequentially. It only starts emitting when a terminal operator like `collect` is called. |
| **StateFlow** | A hot, state-holding flow that always has a current value. Replays the latest value to new collectors. It is the reactive replacement for `LiveData`. |
| **SharedFlow** | A hot flow that can emit values to multiple collectors simultaneously. Does not require an initial value and can be configured to replay past emissions. |
| **Flow Operator** | Functions like `map`, `filter`, `combine`, `flatMapLatest`, etc. that transform or combine flows into new flows. |
| **Cancellation** | The cooperative mechanism by which a coroutine is stopped. Coroutines must check for cancellation at suspension points; cancellation throws `CancellationException`. |

---

## 2.1 Coroutine Basics

### What are Coroutines?

**Coroutines** are Kotlin's solution for asynchronous programming. They allow you to write non-blocking code in a sequential style. Unlike threads, coroutines are:

- **Lightweight** — you can run thousands of coroutines with minimal overhead
- **Structured** — coroutines have a clear lifecycle and hierarchy
- **Cancelable** — built-in cooperative cancellation support
- **Sequential** — write async code that reads like synchronous code

### Adding Coroutine Dependencies

```kotlin
dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

### launch — Fire-and-Forget

`launch` starts a new coroutine that does **not return a result**:

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    println("Main starts: ${Thread.currentThread().name}")
    
    launch {
        delay(1000L)  // Non-blocking delay
        println("Coroutine 1: ${Thread.currentThread().name}")
    }
    
    launch {
        delay(500L)
        println("Coroutine 2: ${Thread.currentThread().name}")
    }
    
    println("Main continues: ${Thread.currentThread().name}")
}
// Output:
// Main starts: main
// Main continues: main
// Coroutine 2: main        (after 500ms)
// Coroutine 1: main        (after 1000ms)
```

### async — Returns a Result

`async` starts a coroutine that **returns a Deferred<T>** (a future value):

```kotlin
fun main() = runBlocking {
    val deferred1 = async {
        delay(1000L)
        "Result 1"
    }
    
    val deferred2 = async {
        delay(500L)
        "Result 2"
    }
    
    // await() suspends until the result is available
    println("${deferred1.await()} and ${deferred2.await()}")
    // Output: Result 1 and Result 2 (after ~1000ms, not 1500ms!)
}
```

### runBlocking

`runBlocking` blocks the current thread until all child coroutines complete. **Only use for testing or `main()` functions**:

```kotlin
fun main() = runBlocking {
    // All code here runs in a coroutine
    val result = doSomethingAsync()
    println(result)
}
```

> **Viva Q:** What is the difference between `launch` and `async`?
> `launch` starts a coroutine that does not return a result (returns `Job`). `async` starts a coroutine that returns a `Deferred<T>`, and you call `.await()` to get the result. Use `launch` for fire-and-forget tasks and `async` when you need the computed result.

---

## 2.2 Coroutine Scopes and Context

### CoroutineScope

Every coroutine runs inside a **scope** that defines its lifecycle:

```kotlin
class MyViewModel : ViewModel() {
    // viewModelScope is automatically cancelled when ViewModel is cleared
    fun loadData() {
        viewModelScope.launch {
            val data = repository.fetchData()  // suspend function
            _uiState.value = data
        }
    }
}
```

### Common Scopes in Android

| Scope | Lifecycle | Use Case |
|-------|-----------|----------|
| `viewModelScope` | ViewModel lifecycle | Data loading, business logic |
| `lifecycleScope` | Activity/Fragment lifecycle | UI-related operations |
| `rememberCoroutineScope()` | Composable lifecycle | Compose-specific operations |
| `GlobalScope` | Application lifetime | ⚠️ Avoid — no structured concurrency |
| `CoroutineScope(Job())` | Custom | Custom lifecycle management |

### CoroutineContext

A `CoroutineContext` is a set of elements:

```kotlin
fun main() = runBlocking {
    launch(
        Dispatchers.IO +                           // Dispatcher
        CoroutineName("myCoroutine") +             // Name (for debugging)
        CoroutineExceptionHandler { _, e ->         // Exception handler
            println("Caught: $e")
        }
    ) {
        println("Running in: ${coroutineContext[CoroutineName]}")
        // Output: Running in: CoroutineName(myCoroutine)
    }
}
```

### Job and SupervisorJob

```kotlin
fun main() = runBlocking {
    // Regular Job: failure of one child cancels all siblings
    val job = Job()
    val scope = CoroutineScope(Dispatchers.Default + job)
    
    scope.launch {
        delay(100)
        throw RuntimeException("Failed!")  // Cancels parent and siblings
    }
    scope.launch {
        delay(200)
        println("This will NOT print with regular Job")
    }
    
    // SupervisorJob: failure of one child does NOT cancel siblings
    val supervisorJob = SupervisorJob()
    val supervisorScope = CoroutineScope(Dispatchers.Default + supervisorJob)
    
    supervisorScope.launch {
        delay(100)
        throw RuntimeException("Failed!")  // Does NOT cancel siblings
    }
    supervisorScope.launch {
        delay(200)
        println("This WILL print with SupervisorJob")  // ✅ Still runs
    }
    
    delay(300)
}
```

> **Viva Q:** What is the difference between Job and SupervisorJob?
> With a regular `Job`, if one child coroutine fails, the exception propagates to the parent and cancels all sibling coroutines. With `SupervisorJob`, the failure of one child coroutine does NOT affect the parent or sibling coroutines — each child handles its own exceptions independently.

---

## 2.3 Dispatchers

### Types of Dispatchers

| Dispatcher | Thread Pool | Use Case |
|-----------|-------------|----------|
| `Dispatchers.Main` | Android UI thread | UI updates, state changes |
| `Dispatchers.IO` | Shared pool (64+ threads) | Network calls, file I/O, database operations |
| `Dispatchers.Default` | Shared pool (CPU cores) | CPU-intensive computations (sorting, parsing) |
| `Dispatchers.Unconfined` | Caller thread initially | Testing, special cases (avoid in production) |

### Using Dispatchers

```kotlin
class UserRepository {
    // Switch to IO dispatcher for network call
    suspend fun fetchUsers(): List<User> = withContext(Dispatchers.IO) {
        api.getUsers()  // Network operation on IO thread
    }
    
    // Switch to Default dispatcher for CPU-heavy work
    suspend fun processUsers(users: List<User>): List<User> = 
        withContext(Dispatchers.Default) {
            users.sortedBy { it.name }
                 .filter { it.isActive }
                 .map { it.copy(name = it.name.uppercase()) }
        }
}

class UserViewModel : ViewModel() {
    fun loadUsers() {
        viewModelScope.launch {  // Runs on Main dispatcher
            val users = repository.fetchUsers()        // Switches to IO
            val processed = repository.processUsers(users)  // Switches to Default
            _userList.value = processed                // Back on Main
        }
    }
}
```

### withContext

`withContext` switches the dispatcher for a block of code and **suspends until it completes**:

```kotlin
suspend fun readFile(): String = withContext(Dispatchers.IO) {
    File("data.txt").readText()
}
```

> **Viva Q:** Why can't you perform network operations on `Dispatchers.Main`?
> `Dispatchers.Main` runs on the Android UI thread. Performing long-running operations (network, file I/O) on this thread blocks UI updates, causing the app to freeze or trigger an "Application Not Responding" (ANR) error. Network and I/O operations must use `Dispatchers.IO`.

---

## 2.4 Structured Concurrency

### What is Structured Concurrency?

**Structured Concurrency** ensures that coroutines follow a parent-child hierarchy:

1. A parent coroutine does not complete until all its children complete
2. When a parent is cancelled, all its children are cancelled
3. When a child fails, the parent is notified

```kotlin
fun main() = runBlocking {
    val startTime = System.currentTimeMillis()
    
    // Parent coroutine
    val parentJob = launch {
        // Child 1
        launch {
            delay(1000)
            println("Child 1 done at ${System.currentTimeMillis() - startTime}ms")
        }
        
        // Child 2
        launch {
            delay(2000)
            println("Child 2 done at ${System.currentTimeMillis() - startTime}ms")
        }
        
        println("Parent launched children at ${System.currentTimeMillis() - startTime}ms")
    }
    
    parentJob.join()  // Waits for parent AND all children
    println("All done at ${System.currentTimeMillis() - startTime}ms")
}
// Output:
// Parent launched children at 2ms
// Child 1 done at 1005ms
// Child 2 done at 2003ms
// All done at 2005ms
```

### coroutineScope

`coroutineScope` creates a new scope that waits for all children to complete:

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val userDeferred = async { fetchUser() }
    val postsDeferred = async { fetchPosts() }
    val notificationsDeferred = async { fetchNotifications() }
    
    // All three run concurrently; this function suspends until all complete
    Dashboard(
        user = userDeferred.await(),
        posts = postsDeferred.await(),
        notifications = notificationsDeferred.await()
    )
}
```

> **Viva Q:** What is Structured Concurrency and why is it important?
> Structured Concurrency organizes coroutines in a parent-child tree. It prevents coroutine leaks (orphaned coroutines that never get cancelled), ensures proper error propagation (child failures reach the parent), and guarantees that a scope only completes when all its children complete. It makes async code safer and more predictable.

---

## 2.5 Suspending Functions

### What is a Suspending Function?

A **suspending function** is a function marked with `suspend` that can **pause its execution** without blocking the thread, and **resume later** from where it left off.

```kotlin
// This is a suspending function
suspend fun fetchUserData(userId: String): User {
    // This call suspends the coroutine (not the thread!)
    val response = httpClient.get("https://api.example.com/users/$userId")
    return response.body()
}

// Calling suspend functions
class UserViewModel : ViewModel() {
    fun loadUser(userId: String) {
        viewModelScope.launch {
            try {
                val user = fetchUserData(userId)  // Suspends here
                _user.value = user                // Resumes here
            } catch (e: Exception) {
                _error.value = e.message
            }
        }
    }
}
```

### Creating Your Own Suspending Functions

```kotlin
// Wrapping callback-based API into suspend function
suspend fun getCurrentLocation(): Location = suspendCancellableCoroutine { continuation ->
    val fusedClient = LocationServices.getFusedLocationProviderClient(context)
    
    fusedClient.lastLocation
        .addOnSuccessListener { location ->
            continuation.resume(location)
        }
        .addOnFailureListener { exception ->
            continuation.resumeWithException(exception)
        }
    
    // Handle cancellation
    continuation.invokeOnCancellation {
        // Clean up if needed
    }
}
```

> **Viva Q:** Can you call a suspend function from a regular (non-suspend) function?
> No. A suspend function can only be called from another suspend function or from within a coroutine builder (like `launch`, `async`, or `runBlocking`). This is enforced at compile time by the Kotlin compiler.

---

## 2.6 Cancellation and Timeouts

### Cooperative Cancellation

Coroutine cancellation is **cooperative** — the coroutine must check for cancellation:

```kotlin
fun main() = runBlocking {
    val job = launch {
        repeat(1000) { i ->
            println("Working: $i")
            delay(100)  // delay is cancellable — checks for cancellation
        }
    }
    
    delay(500)
    println("Cancelling...")
    job.cancel()         // Request cancellation
    job.join()           // Wait for cancellation to complete
    // Or use: job.cancelAndJoin()
    println("Cancelled!")
}
// Output:
// Working: 0
// Working: 1
// Working: 2
// Working: 3
// Working: 4
// Cancelling...
// Cancelled!
```

### Making CPU-Intensive Work Cancellable

```kotlin
fun main() = runBlocking {
    val job = launch(Dispatchers.Default) {
        var nextPrintTime = System.currentTimeMillis()
        var i = 0
        
        // ✅ Check isActive to make cancellable
        while (isActive) {
            if (System.currentTimeMillis() >= nextPrintTime) {
                println("Working: ${i++}")
                nextPrintTime += 100L
            }
        }
        println("Loop ended")
    }
    
    delay(500)
    job.cancelAndJoin()
}
```

### Timeouts

```kotlin
fun main() = runBlocking {
    // withTimeout — throws TimeoutCancellationException
    try {
        val result = withTimeout(1000) {
            repeat(10) { i ->
                println("Working: $i")
                delay(300)
            }
            "Done"
        }
    } catch (e: TimeoutCancellationException) {
        println("Timed out!")
    }
    
    // withTimeoutOrNull — returns null on timeout (no exception)
    val result = withTimeoutOrNull(1000) {
        delay(2000)
        "Completed"
    }
    println("Result: $result")  // Output: Result: null
}
```

> **Viva Q:** What does "cooperative cancellation" mean in Kotlin Coroutines?
> Cooperative cancellation means that a coroutine is not forcefully stopped. Instead, it must voluntarily check for cancellation at **suspension points** (like `delay`, `yield`, `withContext`). If a coroutine performs CPU-intensive work without suspension points, it must manually check `isActive` to respect cancellation.

---

## 2.7 Exception Handling

### try-catch in Coroutines

```kotlin
viewModelScope.launch {
    try {
        val user = repository.fetchUser("123")
        _user.value = user
    } catch (e: HttpException) {
        _error.value = "Network error: ${e.code()}"
    } catch (e: IOException) {
        _error.value = "Connection failed"
    } catch (e: Exception) {
        _error.value = "Unknown error: ${e.message}"
    }
}
```

### CoroutineExceptionHandler

Handles **uncaught exceptions** in coroutines:

```kotlin
val exceptionHandler = CoroutineExceptionHandler { _, throwable ->
    println("Caught exception: ${throwable.message}")
}

// Only works with launch (not async)
val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main + exceptionHandler)

scope.launch {
    throw RuntimeException("Something went wrong!")
    // Exception is caught by the handler
}
```

### Exception Handling with async

```kotlin
fun main() = runBlocking {
    val deferred = async {
        throw RuntimeException("Async failed!")
        42
    }
    
    try {
        val result = deferred.await()  // Exception is thrown here
    } catch (e: RuntimeException) {
        println("Caught: ${e.message}")
    }
}
```

### supervisorScope for Independent Children

```kotlin
suspend fun loadDashboard() = supervisorScope {
    val user = async { fetchUser() }
    val posts = async { fetchPosts() }     // If this fails...
    val settings = async { fetchSettings() }  // ...this still continues
    
    try {
        DashboardData(
            user = user.await(),
            posts = try { posts.await() } catch (e: Exception) { emptyList() },
            settings = settings.await()
        )
    } catch (e: Exception) {
        DashboardData.error(e.message)
    }
}
```

> **Viva Q:** When do you use CoroutineExceptionHandler vs try-catch?
> **try-catch** is used inside a coroutine to handle expected exceptions at the call site (e.g., network errors). **CoroutineExceptionHandler** is a last-resort handler for uncaught exceptions — it works only with `launch` (not `async`) and is installed in the scope's context. `async` exceptions must be caught at the `.await()` call.

---

## 2.8 Flow

### What is Flow?

A **Flow** is a cold, asynchronous data stream. It emits multiple values sequentially (unlike `suspend` functions which return a single value).

**Cold** means the flow doesn't start emitting until someone collects it.

```kotlin
import kotlinx.coroutines.flow.*

// Creating a Flow
fun numberFlow(): Flow<Int> = flow {
    for (i in 1..5) {
        delay(500)       // Simulate async work
        emit(i)          // Emit a value
    }
}

// Collecting a Flow
fun main() = runBlocking {
    numberFlow().collect { value ->
        println("Received: $value")
    }
}
// Output (one every 500ms):
// Received: 1
// Received: 2
// Received: 3
// Received: 4
// Received: 5
```

### Flow Builders

```kotlin
// flow { } — most common, for custom emission logic
val customFlow = flow {
    emit(1)
    delay(100)
    emit(2)
}

// flowOf() — for a fixed set of values
val fixedFlow = flowOf(1, 2, 3, 4, 5)

// .asFlow() — convert collections to flows
val listFlow = listOf("A", "B", "C").asFlow()

// channelFlow — for concurrent emissions
val concurrentFlow = channelFlow {
    launch { send(fetchFromApi1()) }
    launch { send(fetchFromApi2()) }
}
```

> **Viva Q:** What is the difference between a cold flow and a hot flow?
> A **cold flow** (like `flow { }`) does not produce values until it is collected. Each collector gets its own independent stream of values. A **hot flow** (like `StateFlow`, `SharedFlow`) produces values regardless of whether anyone is collecting. Multiple collectors share the same stream.

---

## 2.9 StateFlow and SharedFlow

### StateFlow

**StateFlow** is a hot, state-holding flow that:
- Always has a **current value** (requires initial value)
- Only emits when the value actually **changes** (distinctUntilChanged)
- Replays the **latest value** to new collectors

```kotlin
class CounterViewModel : ViewModel() {
    // Private mutable state
    private val _count = MutableStateFlow(0)
    // Public read-only state
    val count: StateFlow<Int> = _count.asStateFlow()
    
    fun increment() {
        _count.value++
        // or: _count.update { it + 1 }  // Thread-safe
    }
    
    fun decrement() {
        _count.update { it - 1 }  // Thread-safe
    }
}

// In Composable
@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    val count by viewModel.count.collectAsState()
    
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text("Count: $count", style = MaterialTheme.typography.headlineLarge)
        Row {
            Button(onClick = { viewModel.decrement() }) { Text("-") }
            Spacer(modifier = Modifier.width(16.dp))
            Button(onClick = { viewModel.increment() }) { Text("+") }
        }
    }
}
```

### SharedFlow

**SharedFlow** is a hot flow that:
- Does **not require** an initial value
- Can have configurable **replay** (how many past values new collectors receive)
- Can emit the **same value** multiple times (unlike StateFlow)
- Used for **events** (navigation, snackbars, toasts)

```kotlin
class EventViewModel : ViewModel() {
    // SharedFlow for one-time events
    private val _events = MutableSharedFlow<UiEvent>()
    val events: SharedFlow<UiEvent> = _events.asSharedFlow()
    
    fun showMessage(message: String) {
        viewModelScope.launch {
            _events.emit(UiEvent.ShowSnackbar(message))
        }
    }
    
    fun navigateTo(route: String) {
        viewModelScope.launch {
            _events.emit(UiEvent.Navigate(route))
        }
    }
}

sealed class UiEvent {
    data class ShowSnackbar(val message: String) : UiEvent()
    data class Navigate(val route: String) : UiEvent()
}

// In Composable
@Composable
fun EventScreen(viewModel: EventViewModel = viewModel()) {
    val snackbarHostState = remember { SnackbarHostState() }
    
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is UiEvent.ShowSnackbar -> {
                    snackbarHostState.showSnackbar(event.message)
                }
                is UiEvent.Navigate -> {
                    // Handle navigation
                }
            }
        }
    }
}
```

### StateFlow vs SharedFlow Comparison

| Feature | StateFlow | SharedFlow |
|---------|-----------|------------|
| Initial value | ✅ Required | ❌ Not required |
| Replay | Always 1 (latest) | Configurable (0, 1, N) |
| Distinct emissions | ✅ distinctUntilChanged | ❌ Can emit duplicates |
| Current value | ✅ `.value` property | ❌ No `.value` |
| Use case | UI state (screen state) | One-time events (snackbar, navigation) |

> **Viva Q:** When would you use StateFlow vs SharedFlow?
> Use **StateFlow** for UI state that represents the current screen state (e.g., loading, data, error). It always has a current value and skips duplicate emissions. Use **SharedFlow** for one-time events (snackbar messages, navigation events, toasts) that should not be replayed when the screen rotates.

---

## 2.10 Flow Operators

### Transformation Operators

```kotlin
fun main() = runBlocking {
    // map — transform each value
    flowOf(1, 2, 3, 4, 5)
        .map { it * it }  // Square each number
        .collect { println(it) }  // 1, 4, 9, 16, 25
    
    // filter — keep only matching values
    flowOf(1, 2, 3, 4, 5)
        .filter { it % 2 == 0 }  // Keep even numbers
        .collect { println(it) }  // 2, 4
    
    // transform — emit zero or more values per input
    flowOf(1, 2, 3)
        .transform { value ->
            emit("Processing $value")
            emit(value * 10)
        }
        .collect { println(it) }
    // Processing 1, 10, Processing 2, 20, Processing 3, 30
}
```

### Combining Flows

```kotlin
fun main() = runBlocking {
    val names = flowOf("Alice", "Bob", "Charlie")
    val ages = flowOf(25, 30, 35)
    
    // combine — emits whenever either flow emits
    names.combine(ages) { name, age ->
        "$name is $age years old"
    }.collect { println(it) }
    
    // zip — pairs elements one-to-one
    names.zip(ages) { name, age ->
        "$name: $age"
    }.collect { println(it) }
    // Alice: 25, Bob: 30, Charlie: 35
}
```

### Terminal Operators

```kotlin
fun main() = runBlocking {
    val numbers = flowOf(1, 2, 3, 4, 5)
    
    val list = numbers.toList()              // [1, 2, 3, 4, 5]
    val first = numbers.first()              // 1
    val sum = numbers.reduce { a, b -> a + b }  // 15
    val count = numbers.count()              // 5
}
```

### flatMapLatest (Search Example)

```kotlin
class SearchViewModel : ViewModel() {
    private val _query = MutableStateFlow("")
    
    val searchResults: StateFlow<List<String>> = _query
        .debounce(300)                         // Wait 300ms after typing stops
        .filter { it.length >= 2 }              // Only search for 2+ chars
        .flatMapLatest { query ->               // Cancel previous search
            repository.search(query)
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = emptyList()
        )
    
    fun onQueryChange(query: String) {
        _query.value = query
    }
}
```

> **Viva Q:** What does `flatMapLatest` do and when is it useful?
> `flatMapLatest` transforms each emission into a new flow, but **cancels the previous flow** when a new value arrives. It's ideal for search-as-you-type: when the user types a new character, the previous search API call is cancelled and a new one starts with the updated query.

---

## 2.11 Coroutines with Compose

### collectAsState

The primary way to observe flows in Compose:

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel = viewModel()) {
    // Collect StateFlow as Compose State
    val uiState by viewModel.uiState.collectAsState()
    
    when (val state = uiState) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> UserContent(state.user)
        is UiState.Error -> ErrorMessage(state.message)
    }
}
```

### collectAsStateWithLifecycle (Recommended)

Lifecycle-aware collection that stops collecting when the app is in the background:

```kotlin
// Add dependency: androidx.lifecycle:lifecycle-runtime-compose
@Composable
fun UserScreen(viewModel: UserViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // Same usage — but more efficient (stops collecting in background)
}
```

### rememberCoroutineScope

Use for launching coroutines from event handlers in composables:

```kotlin
@Composable
fun ScrollToTopButton(listState: LazyListState) {
    val scope = rememberCoroutineScope()
    
    Button(onClick = {
        scope.launch {
            listState.animateScrollToItem(0)
        }
    }) {
        Text("Scroll to Top")
    }
}
```

> **Viva Q:** What is the difference between `collectAsState` and `collectAsStateWithLifecycle`?
> `collectAsState` continues collecting flow emissions even when the app is in the background, wasting resources. `collectAsStateWithLifecycle` is lifecycle-aware — it stops collecting when the lifecycle goes below a certain state (default: STARTED), saving resources and preventing unnecessary processing in the background.

---

## 2.12 Practical Example: Reactive News Feed App

A complete app demonstrating coroutines, Flow, StateFlow, and SharedFlow:

```kotlin
package com.example.reactivenews

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

// --- Data Model ---
data class NewsArticle(
    val id: Int,
    val title: String,
    val description: String,
    val category: String
)

// --- Simulated Repository (uses Coroutines + Flow) ---
class NewsRepository {
    // Simulates a network call with delay
    suspend fun fetchNews(category: String): List<NewsArticle> {
        delay(1500) // Simulate network delay
        return when (category) {
            "Technology" -> listOf(
                NewsArticle(1, "Kotlin 2.0 Released", "Major updates to Kotlin language", "Technology"),
                NewsArticle(2, "Jetpack Compose 2.0", "New Compose features announced", "Technology"),
                NewsArticle(3, "Android 16 Preview", "First look at Android 16", "Technology")
            )
            "Science" -> listOf(
                NewsArticle(4, "Mars Rover Discovery", "New findings from Mars", "Science"),
                NewsArticle(5, "Quantum Computing", "Breakthrough in quantum research", "Science")
            )
            else -> listOf(
                NewsArticle(6, "World Cup 2026", "Football tournament updates", "Sports"),
                NewsArticle(7, "Olympics Preview", "Upcoming Olympic events", "Sports")
            )
        }
    }
    
    // Returns a Flow of live updates
    fun getLiveUpdates(): Flow<String> = flow {
        val updates = listOf("Breaking: New update!", "Alert: Price change", "News: Event started")
        for (update in updates) {
            delay(3000)
            emit(update)
        }
    }
}

// --- Sealed UI State ---
sealed class NewsUiState {
    object Loading : NewsUiState()
    data class Success(val articles: List<NewsArticle>) : NewsUiState()
    data class Error(val message: String) : NewsUiState()
}

// --- ViewModel (uses StateFlow + SharedFlow) ---
class NewsViewModel : ViewModel() {
    private val repository = NewsRepository()
    
    // StateFlow for UI state
    private val _uiState = MutableStateFlow<NewsUiState>(NewsUiState.Loading)
    val uiState: StateFlow<NewsUiState> = _uiState.asStateFlow()
    
    // StateFlow for selected category
    private val _selectedCategory = MutableStateFlow("Technology")
    val selectedCategory: StateFlow<String> = _selectedCategory.asStateFlow()
    
    // SharedFlow for one-time events (snackbar messages)
    private val _events = MutableSharedFlow<String>()
    val events: SharedFlow<String> = _events.asSharedFlow()
    
    init {
        // Automatically reload when category changes (using flatMapLatest)
        viewModelScope.launch {
            _selectedCategory
                .flatMapLatest { category ->
                    flow {
                        emit(NewsUiState.Loading)
                        try {
                            val articles = repository.fetchNews(category)
                            emit(NewsUiState.Success(articles))
                        } catch (e: Exception) {
                            emit(NewsUiState.Error(e.message ?: "Unknown error"))
                        }
                    }
                }
                .collect { state ->
                    _uiState.value = state
                }
        }
        
        // Collect live updates and emit as events
        viewModelScope.launch {
            repository.getLiveUpdates().collect { update ->
                _events.emit(update)
            }
        }
    }
    
    fun selectCategory(category: String) {
        _selectedCategory.value = category
    }
    
    fun refresh() {
        viewModelScope.launch {
            // Re-trigger by setting the same category
            val current = _selectedCategory.value
            _selectedCategory.value = ""
            _selectedCategory.value = current
        }
    }
}

// --- UI ---
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                NewsScreen()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun NewsScreen(viewModel: NewsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    val selectedCategory by viewModel.selectedCategory.collectAsState()
    val snackbarHostState = remember { SnackbarHostState() }
    
    // Collect one-time events
    LaunchedEffect(Unit) {
        viewModel.events.collect { message ->
            snackbarHostState.showSnackbar(message)
        }
    }
    
    val categories = listOf("Technology", "Science", "Sports")
    
    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TopAppBar(
                title = { Text("Reactive News") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        }
    ) { paddingValues ->
        Column(modifier = Modifier.padding(paddingValues)) {
            // Category filter chips
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp, vertical = 8.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                categories.forEach { category ->
                    FilterChip(
                        selected = category == selectedCategory,
                        onClick = { viewModel.selectCategory(category) },
                        label = { Text(category) }
                    )
                }
            }
            
            // Content based on state
            when (val state = uiState) {
                is NewsUiState.Loading -> {
                    Box(
                        modifier = Modifier.fillMaxSize(),
                        contentAlignment = Alignment.Center
                    ) {
                        CircularProgressIndicator()
                    }
                }
                is NewsUiState.Success -> {
                    LazyColumn(
                        contentPadding = PaddingValues(16.dp),
                        verticalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        items(state.articles, key = { it.id }) { article ->
                            Card(modifier = Modifier.fillMaxWidth()) {
                                Column(modifier = Modifier.padding(16.dp)) {
                                    Text(
                                        article.title,
                                        style = MaterialTheme.typography.titleMedium
                                    )
                                    Spacer(modifier = Modifier.height(4.dp))
                                    Text(
                                        article.description,
                                        style = MaterialTheme.typography.bodyMedium
                                    )
                                    Spacer(modifier = Modifier.height(4.dp))
                                    AssistChip(
                                        onClick = {},
                                        label = { Text(article.category) }
                                    )
                                }
                            }
                        }
                    }
                }
                is NewsUiState.Error -> {
                    Box(
                        modifier = Modifier.fillMaxSize(),
                        contentAlignment = Alignment.Center
                    ) {
                        Column(horizontalAlignment = Alignment.CenterHorizontally) {
                            Text("Error: ${state.message}")
                            Spacer(modifier = Modifier.height(8.dp))
                            Button(onClick = { viewModel.refresh() }) {
                                Text("Retry")
                            }
                        }
                    }
                }
            }
        }
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Coroutine Basics | `launch` (fire-and-forget), `async` (returns result), `runBlocking` (testing only) |
| Scopes | `viewModelScope`, `lifecycleScope`, `rememberCoroutineScope()` — control coroutine lifecycle |
| Dispatchers | `Main` (UI), `IO` (network/disk), `Default` (CPU); switch with `withContext` |
| Structured Concurrency | Parent-child hierarchy; parent waits for children; cancellation propagates down |
| Suspending Functions | `suspend` keyword; pause without blocking thread; call only from coroutines |
| Cancellation | Cooperative; check `isActive` or use suspending functions; `withTimeout` for time limits |
| Exception Handling | `try-catch` at call site; `CoroutineExceptionHandler` for uncaught; `supervisorScope` for isolation |
| Flow | Cold async stream; `flow { emit() }` → `collect { }`; operators like `map`, `filter` |
| StateFlow | Hot state holder; always has value; replays latest; use for UI state |
| SharedFlow | Hot event stream; no initial value; configurable replay; use for one-time events |
| Compose Integration | `collectAsState()`, `collectAsStateWithLifecycle()`, `rememberCoroutineScope()` |
