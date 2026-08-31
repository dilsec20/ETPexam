# Unit 3: Android Architecture Components

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **MVVM** | Model-View-ViewModel — an architecture pattern where the View observes the ViewModel, the ViewModel exposes UI state and handles business logic, and the Model (Repository) manages data sources. |
| **ViewModel** | A lifecycle-aware class that stores and manages UI-related data. It survives configuration changes (like screen rotation) and is scoped to a `ViewModelStoreOwner` (Activity/Fragment/NavBackStackEntry). |
| **Lifecycle-Aware Component** | A component that can observe and respond to the lifecycle state of Activities and Fragments (e.g., ON_CREATE, ON_RESUME, ON_DESTROY). |
| **State Management** | The process of managing, storing, and updating the data (state) that drives the UI, ensuring the UI reflects the correct state at all times. |
| **State Hoisting** | A Compose pattern where state is moved from a composable to its caller, making the composable stateless. The caller passes the current value and event callbacks. |
| **SavedStateHandle** | A key-value map available in ViewModel that survives both configuration changes AND process death. Used to persist critical state like user input or navigation arguments. |
| **Repository Pattern** | A design pattern that abstracts data access behind a single interface, combining multiple data sources (network API, local database, cache) into a unified data layer. |
| **Single Source of Truth (SSOT)** | A principle where there is only one authoritative source for each piece of data. In Android, the local database (Room) typically serves as the SSOT. |
| **UI State** | Data that describes what the UI should display at any given moment (e.g., loading indicator, list of items, error message). |
| **Business State** | Data related to business/domain logic that may not directly correspond to UI elements (e.g., authentication status, user permissions, cart total). |
| **Unidirectional Data Flow (UDF)** | A design pattern where state flows down (from ViewModel to UI) and events flow up (from UI to ViewModel), creating a predictable, one-way cycle. |
| **Composition** | The tree of composable functions that Compose builds and maintains. When state changes, Compose triggers recomposition of affected parts. |

---

## 3.1 MVVM Architecture

### What is MVVM?

**MVVM** (Model-View-ViewModel) separates an application into three layers:

```
┌─────────────────────────────────────────────────┐
│                     VIEW                         │
│  (Composables / Activities / Fragments)          │
│  Observes state, sends events                    │
│         │ state ↓        ↑ events                │
├─────────────────────────────────────────────────┤
│                  VIEWMODEL                       │
│  Holds UI state, processes events                │
│  Contains business logic                         │
│         │ data ↓         ↑ requests              │
├─────────────────────────────────────────────────┤
│                    MODEL                         │
│  (Repository → Data Sources)                     │
│  Network API, Local Database, Cache              │
└─────────────────────────────────────────────────┘
```

### Why MVVM?

| Benefit | Explanation |
|---------|-------------|
| **Separation of Concerns** | Each layer has a clear responsibility |
| **Testability** | ViewModel can be unit-tested without Android framework |
| **Survives Configuration Changes** | ViewModel survives rotation, theme changes, etc. |
| **Unidirectional Data Flow** | State flows down, events flow up — predictable and debuggable |

### MVVM in Practice

```kotlin
// MODEL (Data Layer)
data class User(val id: Int, val name: String, val email: String)

class UserRepository(private val api: UserApi, private val dao: UserDao) {
    suspend fun getUser(id: Int): User {
        return try {
            val user = api.fetchUser(id)
            dao.insertUser(user)  // Cache locally
            user
        } catch (e: Exception) {
            dao.getUser(id)  // Fallback to local cache
        }
    }
}

// VIEWMODEL
class UserViewModel(private val repository: UserRepository) : ViewModel() {
    private val _uiState = MutableStateFlow<UserUiState>(UserUiState.Loading)
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()
    
    fun loadUser(userId: Int) {
        viewModelScope.launch {
            _uiState.value = UserUiState.Loading
            try {
                val user = repository.getUser(userId)
                _uiState.value = UserUiState.Success(user)
            } catch (e: Exception) {
                _uiState.value = UserUiState.Error(e.message ?: "Unknown error")
            }
        }
    }
}

sealed class UserUiState {
    object Loading : UserUiState()
    data class Success(val user: User) : UserUiState()
    data class Error(val message: String) : UserUiState()
}

// VIEW (Composable)
@Composable
fun UserScreen(viewModel: UserViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    
    LaunchedEffect(Unit) {
        viewModel.loadUser(1)
    }
    
    when (val state = uiState) {
        is UserUiState.Loading -> CircularProgressIndicator()
        is UserUiState.Success -> {
            Column {
                Text("Name: ${state.user.name}")
                Text("Email: ${state.user.email}")
            }
        }
        is UserUiState.Error -> Text("Error: ${state.message}")
    }
}
```

> **Viva Q:** What is MVVM and how does it differ from MVC?
> MVVM separates the app into Model (data), View (UI), and ViewModel (logic + state). The View observes the ViewModel reactively. In MVC, the Controller directly manipulates the View, creating tight coupling. MVVM's ViewModel has no reference to the View, making it more testable and loosely coupled.

---

## 3.2 ViewModel

### What is ViewModel?

`ViewModel` is a class from Android Architecture Components that:

1. **Survives configuration changes** (screen rotation, theme changes)
2. **Is scoped to a lifecycle owner** (Activity, Fragment, or NavBackStackEntry)
3. **Is automatically cleared** when its scope is permanently destroyed

### ViewModel Lifecycle

```
Activity Created → ViewModel Created
Activity Rotated → ViewModel SURVIVES (same instance)
Activity Rotated Again → ViewModel SURVIVES (same instance)
Activity Finished → ViewModel.onCleared() → ViewModel Destroyed
```

### Creating a ViewModel

```kotlin
// Simple ViewModel
class CounterViewModel : ViewModel() {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()
    
    fun increment() { _count.update { it + 1 } }
    fun decrement() { _count.update { it - 1 } }
    
    // Called when ViewModel is permanently destroyed
    override fun onCleared() {
        super.onCleared()
        // Clean up resources (cancel jobs, close connections)
    }
}
```

### Using ViewModel in Compose

```kotlin
// Method 1: viewModel() — default, no dependencies
@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    val count by viewModel.count.collectAsState()
    
    Button(onClick = { viewModel.increment() }) {
        Text("Count: $count")
    }
}

// Method 2: viewModel with Factory — when ViewModel needs constructor args
class UserViewModel(private val userId: String) : ViewModel() { /* ... */ }

class UserViewModelFactory(private val userId: String) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        return UserViewModel(userId) as T
    }
}

@Composable
fun UserScreen(userId: String) {
    val viewModel: UserViewModel = viewModel(factory = UserViewModelFactory(userId))
    // ...
}
```

### ViewModel with Hilt Dependency Injection

```kotlin
// Add dependencies:
// implementation("com.google.dagger:hilt-android:2.48")
// implementation("androidx.hilt:hilt-navigation-compose:1.1.0")

@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel() {
    // ViewModel with injected dependencies
}

// In Composable
@Composable
fun UserScreen(viewModel: UserViewModel = hiltViewModel()) {
    // Hilt provides the ViewModel with its dependencies
}
```

> **Viva Q:** How does ViewModel survive configuration changes?
> ViewModel is stored in a `ViewModelStore` that is associated with the `ViewModelStoreOwner` (Activity/Fragment). During configuration changes, the Activity is destroyed and recreated, but the `ViewModelStore` is retained by the framework (using `NonConfigurationInstances`). The same ViewModel instance is returned to the new Activity.

---

## 3.3 Lifecycle-Aware Components

### Lifecycle States and Events

```
     [INITIALIZED]
          │
     ON_CREATE ↓
          │
      [CREATED]
          │
     ON_START ↓
          │
      [STARTED]
          │
     ON_RESUME ↓
          │
      [RESUMED]  ← App is in foreground and interactive
          │
     ON_PAUSE ↓
          │
      [STARTED]
          │
     ON_STOP ↓
          │
      [CREATED]
          │
     ON_DESTROY ↓
          │
     [DESTROYED]
```

### LifecycleEventObserver in Compose

```kotlin
@Composable
fun LifecycleAwareScreen() {
    val lifecycleOwner = LocalLifecycleOwner.current
    
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_RESUME -> {
                    // Start listening for sensor data, resume playback, etc.
                    Log.d("Lifecycle", "Screen is visible and interactive")
                }
                Lifecycle.Event.ON_PAUSE -> {
                    // Pause playback, save draft, etc.
                    Log.d("Lifecycle", "Screen is partially hidden")
                }
                Lifecycle.Event.ON_STOP -> {
                    // Release heavy resources
                    Log.d("Lifecycle", "Screen is not visible")
                }
                else -> {}
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
    
    Text("Lifecycle-Aware Screen")
}
```

### Lifecycle-Aware Flow Collection

```kotlin
@Composable
fun LifecycleAwareFlowScreen(viewModel: MyViewModel = viewModel()) {
    // collectAsStateWithLifecycle automatically stops collecting
    // when the lifecycle goes below STARTED state
    val data by viewModel.dataFlow.collectAsStateWithLifecycle()
    
    Text("Data: $data")
}
```

> **Viva Q:** What are lifecycle-aware components and why are they important?
> Lifecycle-aware components observe the lifecycle state of Activities/Fragments and respond accordingly (e.g., start/stop sensors, pause/resume video). They prevent memory leaks and crashes that occur when components try to update a destroyed UI. Examples: `ViewModel`, `LiveData`, `collectAsStateWithLifecycle`.

---

## 3.4 State Management

### State in Jetpack Compose

In Compose, **state** is any value that can change over time and affects the UI. When state changes, Compose **recomposes** the affected composables.

```kotlin
@Composable
fun StatefulCounter() {
    // mutableStateOf creates observable state
    var count by remember { mutableStateOf(0) }
    
    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}
```

### remember vs rememberSaveable

```kotlin
@Composable
fun RememberExample() {
    // remember: survives recomposition, LOST on configuration change
    var count1 by remember { mutableStateOf(0) }
    
    // rememberSaveable: survives recomposition AND configuration change
    var count2 by rememberSaveable { mutableStateOf(0) }
    
    Column {
        Text("remember count: $count1")       // Resets on rotation
        Text("rememberSaveable count: $count2") // Preserved on rotation
    }
}
```

### State Types

| Type | Description | Example |
|------|-------------|---------|
| `mutableStateOf()` | Single observable value | `var name by mutableStateOf("")` |
| `mutableStateListOf()` | Observable mutable list | `val items = mutableStateListOf<String>()` |
| `mutableStateMapOf()` | Observable mutable map | `val map = mutableStateMapOf<String, Int>()` |
| `mutableIntStateOf()` | Optimized for Int | `var count by mutableIntStateOf(0)` |
| `mutableFloatStateOf()` | Optimized for Float | `var progress by mutableFloatStateOf(0f)` |

### Sealed Class for Screen State

```kotlin
sealed class ScreenState<out T> {
    object Loading : ScreenState<Nothing>()
    data class Success<T>(val data: T) : ScreenState<T>()
    data class Error(val message: String) : ScreenState<Nothing>()
}

// In ViewModel
class ProductViewModel : ViewModel() {
    private val _state = MutableStateFlow<ScreenState<List<Product>>>(ScreenState.Loading)
    val state: StateFlow<ScreenState<List<Product>>> = _state.asStateFlow()
    
    fun loadProducts() {
        viewModelScope.launch {
            _state.value = ScreenState.Loading
            try {
                val products = repository.getProducts()
                _state.value = ScreenState.Success(products)
            } catch (e: Exception) {
                _state.value = ScreenState.Error(e.message ?: "Failed to load")
            }
        }
    }
}

// In Composable
@Composable
fun ProductScreen(viewModel: ProductViewModel = viewModel()) {
    val state by viewModel.state.collectAsState()
    
    when (val currentState = state) {
        is ScreenState.Loading -> CircularProgressIndicator()
        is ScreenState.Success -> ProductList(currentState.data)
        is ScreenState.Error -> ErrorView(currentState.message)
    }
}
```

> **Viva Q:** What is the difference between `remember` and `rememberSaveable`?
> `remember` stores a value across recompositions but **loses it** on configuration changes (rotation) or process death. `rememberSaveable` stores a value that survives **both** recompositions and configuration changes by saving it to the Android `SavedInstanceState` Bundle.

---

## 3.5 State Hoisting

### What is State Hoisting?

**State Hoisting** is the pattern of moving state out of a composable and into its **caller**, making the composable **stateless**. The composable receives:

1. The current **state value** (what to display)
2. **Event callbacks** (what to do when user interacts)

### Before and After State Hoisting

```kotlin
// ❌ BEFORE: Stateful (hard to test, hard to reuse)
@Composable
fun StatefulTextField() {
    var text by remember { mutableStateOf("") }
    
    OutlinedTextField(
        value = text,
        onValueChange = { text = it },
        label = { Text("Enter name") }
    )
}

// ✅ AFTER: Stateless (testable, reusable, predictable)
@Composable
fun StatelessTextField(
    value: String,
    onValueChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    OutlinedTextField(
        value = value,
        onValueChange = onValueChange,
        label = { Text("Enter name") },
        modifier = modifier
    )
}

// State is hoisted to the parent
@Composable
fun ParentScreen() {
    var name by remember { mutableStateOf("") }
    
    StatelessTextField(
        value = name,
        onValueChange = { name = it }
    )
    
    Text("Hello, $name!")
}
```

### State Hoisting in a Form

```kotlin
// Stateless form composable
@Composable
fun LoginForm(
    email: String,
    password: String,
    onEmailChange: (String) -> Unit,
    onPasswordChange: (String) -> Unit,
    onSubmit: () -> Unit,
    isLoading: Boolean,
    modifier: Modifier = Modifier
) {
    Column(modifier = modifier.padding(16.dp)) {
        OutlinedTextField(
            value = email,
            onValueChange = onEmailChange,
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        OutlinedTextField(
            value = password,
            onValueChange = onPasswordChange,
            label = { Text("Password") },
            visualTransformation = PasswordVisualTransformation(),
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(
            onClick = onSubmit,
            enabled = !isLoading,
            modifier = Modifier.fillMaxWidth()
        ) {
            if (isLoading) CircularProgressIndicator(modifier = Modifier.size(20.dp))
            else Text("Login")
        }
    }
}

// State owner (parent)
@Composable
fun LoginScreen(viewModel: LoginViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    
    LoginForm(
        email = uiState.email,
        password = uiState.password,
        onEmailChange = viewModel::onEmailChange,
        onPasswordChange = viewModel::onPasswordChange,
        onSubmit = viewModel::login,
        isLoading = uiState.isLoading
    )
}
```

> **Viva Q:** Why is state hoisting important in Jetpack Compose?
> State hoisting makes composables **stateless**, which improves: (1) **Testability** — you can test the composable by passing known values; (2) **Reusability** — the same composable can be used in different contexts; (3) **Predictability** — follows Unidirectional Data Flow where state flows down and events flow up; (4) **Single Source of Truth** — one owner controls the state.

---

## 3.6 SavedStateHandle

### What is SavedStateHandle?

`SavedStateHandle` is a key-value map available in `ViewModel` that survives:
- ✅ Configuration changes (rotation)
- ✅ Process death (system kills the app in background)

Regular `ViewModel` state only survives configuration changes but is lost on process death.

```kotlin
class SearchViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    // Automatically saved and restored
    val searchQuery = savedStateHandle.getStateFlow("query", "")
    
    fun onQueryChange(query: String) {
        savedStateHandle["query"] = query
    }
    
    // For complex types, use saveable with custom saver
    var selectedFilter: String
        get() = savedStateHandle.get<String>("filter") ?: "all"
        set(value) { savedStateHandle["filter"] = value }
}
```

### SavedStateHandle with Navigation Arguments

```kotlin
class DetailViewModel(
    savedStateHandle: SavedStateHandle
) : ViewModel() {
    // Automatically reads navigation argument
    private val itemId: String = savedStateHandle.get<String>("itemId") ?: ""
    
    init {
        loadItem(itemId)
    }
    
    private fun loadItem(id: String) {
        viewModelScope.launch {
            val item = repository.getItem(id)
            _uiState.value = DetailUiState.Success(item)
        }
    }
}
```

> **Viva Q:** What is the difference between ViewModel state and SavedStateHandle state?
> ViewModel state (e.g., `MutableStateFlow`) survives configuration changes but is **lost** when the system kills the process. `SavedStateHandle` state survives **both** configuration changes **and** process death because it is backed by the `SavedInstanceState` Bundle. Use `SavedStateHandle` for critical user input that must not be lost.

---

## 3.7 Repository Pattern

### What is the Repository Pattern?

The **Repository Pattern** creates an abstraction layer between the ViewModel and data sources. The ViewModel interacts only with the Repository, not directly with APIs or databases.

```
ViewModel → Repository → Remote Data Source (API)
                       → Local Data Source (Room DB)
                       → Cache (In-Memory)
```

### Implementation

```kotlin
// Data Sources
interface UserApi {
    suspend fun getUsers(): List<User>
    suspend fun getUser(id: Int): User
}

@Dao
interface UserDao {
    @Query("SELECT * FROM users")
    fun getAllUsers(): Flow<List<User>>
    
    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getUser(id: Int): User?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertUsers(users: List<User>)
}

// Repository (Single Source of Truth)
class UserRepository(
    private val api: UserApi,
    private val dao: UserDao
) {
    // Expose database as the single source of truth
    fun getUsers(): Flow<List<User>> {
        return dao.getAllUsers()
    }
    
    // Refresh from network and update database
    suspend fun refreshUsers() {
        try {
            val remoteUsers = api.getUsers()
            dao.insertUsers(remoteUsers)  // Updates the Flow automatically
        } catch (e: Exception) {
            // Network error — local data is still available via Flow
            throw e
        }
    }
    
    suspend fun getUser(id: Int): User {
        // Try network first, fallback to local
        return try {
            val user = api.getUser(id)
            dao.insertUsers(listOf(user))
            user
        } catch (e: Exception) {
            dao.getUser(id) ?: throw e
        }
    }
}
```

### Using Repository in ViewModel

```kotlin
class UserListViewModel(
    private val repository: UserRepository
) : ViewModel() {
    
    val users: StateFlow<List<User>> = repository
        .getUsers()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = emptyList()
        )
    
    private val _isRefreshing = MutableStateFlow(false)
    val isRefreshing: StateFlow<Boolean> = _isRefreshing.asStateFlow()
    
    init {
        refresh()
    }
    
    fun refresh() {
        viewModelScope.launch {
            _isRefreshing.value = true
            try {
                repository.refreshUsers()
            } catch (e: Exception) {
                // Handle error
            } finally {
                _isRefreshing.value = false
            }
        }
    }
}
```

> **Viva Q:** What is the Repository Pattern and what problem does it solve?
> The Repository Pattern provides a clean abstraction over data sources (API, database, cache). It solves the problem of scattered data access logic by centralizing it in one place. The ViewModel doesn't need to know whether data comes from the network or local database — the Repository decides the best strategy (e.g., cache-first, network-first).

---

## 3.8 Single Source of Truth (SSOT)

### What is SSOT?

The **Single Source of Truth** principle states that each piece of data should have exactly **one authoritative source**. In Android, this is typically the **local database (Room)**.

### How SSOT Works

```
1. UI requests data → ViewModel
2. ViewModel observes Repository
3. Repository exposes Flow from Room Database (SSOT)
4. When refresh is needed → Repository fetches from API → saves to Room
5. Room Flow automatically emits updated data → ViewModel → UI
```

```kotlin
class ArticleRepository(
    private val api: ArticleApi,
    private val dao: ArticleDao
) {
    // SSOT: Database is the single source of truth
    fun getArticles(): Flow<List<Article>> = dao.getAllArticles()
    
    suspend fun refreshArticles() {
        val articles = api.fetchArticles()    // Fetch from network
        dao.insertArticles(articles)           // Save to SSOT (database)
        // Room Flow auto-emits the new data to all collectors
    }
}
```

> **Viva Q:** Why is the local database (Room) used as the Single Source of Truth instead of the network?
> The network is unreliable (can fail, be slow, or unavailable offline). By using Room as SSOT: (1) The app works offline with cached data; (2) Data is consistent — there's one source, not conflicting network/cache states; (3) UI observes one Flow from the database, getting automatic updates when new data is saved.

---

## 3.9 UI State vs Business State

### UI State

**UI State** describes what the screen should display right now:

```kotlin
data class HomeUiState(
    val isLoading: Boolean = false,
    val articles: List<Article> = emptyList(),
    val errorMessage: String? = null,
    val isRefreshing: Boolean = false,
    val selectedTab: Int = 0
)
```

### Business State

**Business State** relates to domain/business logic:

```kotlin
data class CartState(
    val items: List<CartItem> = emptyList(),
    val totalPrice: Double = 0.0,
    val discount: Double = 0.0,
    val isEligibleForFreeShipping: Boolean = false
)
```

### Separating UI State from Business State

```kotlin
class ShoppingViewModel(
    private val cartRepository: CartRepository
) : ViewModel() {
    
    // Business state (domain logic)
    private val cartState = cartRepository.getCartFlow()
    
    // UI state (what the screen shows)
    val uiState: StateFlow<ShopUiState> = cartState
        .map { cart ->
            ShopUiState(
                items = cart.items,
                totalDisplay = "₹${cart.totalPrice}",
                showFreeShippingBanner = cart.isEligibleForFreeShipping,
                itemCount = cart.items.size,
                isLoading = false
            )
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = ShopUiState(isLoading = true)
        )
}

data class ShopUiState(
    val items: List<CartItem> = emptyList(),
    val totalDisplay: String = "",
    val showFreeShippingBanner: Boolean = false,
    val itemCount: Int = 0,
    val isLoading: Boolean = false
)
```

> **Viva Q:** What is the difference between UI State and Business State?
> **UI State** describes what the screen displays (loading spinner, list of items, error text, selected tab). It is presentation-specific. **Business State** contains domain logic data (cart total, discount eligibility, user permissions). The ViewModel transforms Business State into UI State that composables can directly use.

---

## 3.10 Practical Example: Multi-Screen MVVM Task Manager

```kotlin
package com.example.mvvmtasks

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

// ==================== MODEL LAYER ====================

data class Task(
    val id: Int,
    val title: String,
    val description: String,
    val isCompleted: Boolean = false,
    val priority: Priority = Priority.MEDIUM
)

enum class Priority { LOW, MEDIUM, HIGH }

// Simulated Repository (Single Source of Truth)
class TaskRepository {
    private val _tasks = MutableStateFlow(
        listOf(
            Task(1, "Setup Project", "Initialize Android project with Compose", true, Priority.HIGH),
            Task(2, "Design UI", "Create wireframes and mockups", false, Priority.MEDIUM),
            Task(3, "Implement MVVM", "Add ViewModel and Repository", false, Priority.HIGH),
            Task(4, "Write Tests", "Add unit and UI tests", false, Priority.LOW)
        )
    )
    
    fun getAllTasks(): Flow<List<Task>> = _tasks.asStateFlow()
    
    fun getTask(id: Int): Flow<Task?> = _tasks.map { tasks ->
        tasks.find { it.id == id }
    }
    
    suspend fun addTask(task: Task) {
        delay(300) // Simulate network delay
        _tasks.update { it + task }
    }
    
    suspend fun toggleTask(id: Int) {
        _tasks.update { tasks ->
            tasks.map { if (it.id == id) it.copy(isCompleted = !it.isCompleted) else it }
        }
    }
    
    suspend fun deleteTask(id: Int) {
        _tasks.update { tasks -> tasks.filter { it.id != id } }
    }
}

// ==================== VIEWMODEL LAYER ====================

// UI State
data class TaskListUiState(
    val tasks: List<Task> = emptyList(),
    val isLoading: Boolean = true,
    val filter: TaskFilter = TaskFilter.ALL,
    val completedCount: Int = 0,
    val totalCount: Int = 0
)

enum class TaskFilter { ALL, ACTIVE, COMPLETED }

// ViewModel with State Hoisting + SavedStateHandle
class TaskListViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    
    private val repository = TaskRepository()
    
    // Saved state survives process death
    private val _filter = MutableStateFlow(
        savedStateHandle.get<String>("filter")?.let { TaskFilter.valueOf(it) } ?: TaskFilter.ALL
    )
    
    val uiState: StateFlow<TaskListUiState> = combine(
        repository.getAllTasks(),
        _filter
    ) { tasks, filter ->
        val filteredTasks = when (filter) {
            TaskFilter.ALL -> tasks
            TaskFilter.ACTIVE -> tasks.filter { !it.isCompleted }
            TaskFilter.COMPLETED -> tasks.filter { it.isCompleted }
        }
        TaskListUiState(
            tasks = filteredTasks,
            isLoading = false,
            filter = filter,
            completedCount = tasks.count { it.isCompleted },
            totalCount = tasks.size
        )
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000),
        initialValue = TaskListUiState()
    )
    
    // SharedFlow for one-time events
    private val _events = MutableSharedFlow<String>()
    val events: SharedFlow<String> = _events.asSharedFlow()
    
    fun setFilter(filter: TaskFilter) {
        _filter.value = filter
        savedStateHandle["filter"] = filter.name  // Save to survive process death
    }
    
    fun toggleTask(taskId: Int) {
        viewModelScope.launch {
            repository.toggleTask(taskId)
        }
    }
    
    fun deleteTask(taskId: Int) {
        viewModelScope.launch {
            repository.deleteTask(taskId)
            _events.emit("Task deleted")
        }
    }
    
    fun addTask(title: String, description: String, priority: Priority) {
        viewModelScope.launch {
            val newId = (uiState.value.totalCount + 1)
            repository.addTask(Task(newId, title, description, false, priority))
            _events.emit("Task added")
        }
    }
}

// ==================== VIEW LAYER (Composables) ====================

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                TaskApp()
            }
        }
    }
}

@Composable
fun TaskApp() {
    var currentScreen by remember { mutableStateOf<Screen>(Screen.TaskList) }
    
    when (val screen = currentScreen) {
        is Screen.TaskList -> TaskListScreen(
            onAddTask = { currentScreen = Screen.AddTask },
            onTaskClick = { taskId -> currentScreen = Screen.TaskDetail(taskId) }
        )
        is Screen.AddTask -> AddTaskScreen(
            onBack = { currentScreen = Screen.TaskList }
        )
        is Screen.TaskDetail -> TaskDetailScreen(
            taskId = screen.taskId,
            onBack = { currentScreen = Screen.TaskList }
        )
    }
}

sealed class Screen {
    object TaskList : Screen()
    object AddTask : Screen()
    data class TaskDetail(val taskId: Int) : Screen()
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TaskListScreen(
    onAddTask: () -> Unit,
    onTaskClick: (Int) -> Unit,
    viewModel: TaskListViewModel = viewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    val snackbarHostState = remember { SnackbarHostState() }
    
    LaunchedEffect(Unit) {
        viewModel.events.collect { message ->
            snackbarHostState.showSnackbar(message)
        }
    }
    
    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TopAppBar(
                title = { Text("Tasks (${uiState.completedCount}/${uiState.totalCount})") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = onAddTask) {
                Icon(Icons.Default.Add, contentDescription = "Add Task")
            }
        }
    ) { paddingValues ->
        Column(modifier = Modifier.padding(paddingValues)) {
            // Filter chips
            Row(
                modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                TaskFilter.entries.forEach { filter ->
                    FilterChip(
                        selected = uiState.filter == filter,
                        onClick = { viewModel.setFilter(filter) },
                        label = { Text(filter.name) }
                    )
                }
            }
            
            if (uiState.isLoading) {
                Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                    CircularProgressIndicator()
                }
            } else {
                LazyColumn(
                    contentPadding = PaddingValues(16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    items(uiState.tasks, key = { it.id }) { task ->
                        TaskItem(
                            task = task,
                            onToggle = { viewModel.toggleTask(task.id) },
                            onDelete = { viewModel.deleteTask(task.id) },
                            onClick = { onTaskClick(task.id) }
                        )
                    }
                }
            }
        }
    }
}

@Composable
fun TaskItem(
    task: Task,
    onToggle: () -> Unit,
    onDelete: () -> Unit,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() }
    ) {
        Row(
            modifier = Modifier.padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Checkbox(checked = task.isCompleted, onCheckedChange = { onToggle() })
            Column(modifier = Modifier.weight(1f)) {
                Text(task.title, style = MaterialTheme.typography.titleMedium)
                Text(task.priority.name, style = MaterialTheme.typography.bodySmall)
            }
            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Delete, contentDescription = "Delete")
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AddTaskScreen(onBack: () -> Unit) {
    val viewModel: TaskListViewModel = viewModel()
    var title by remember { mutableStateOf("") }
    var description by remember { mutableStateOf("") }
    var priority by remember { mutableStateOf(Priority.MEDIUM) }
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Add Task") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.Default.ArrowBack, contentDescription = "Back")
                    }
                }
            )
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .padding(paddingValues)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            OutlinedTextField(
                value = title,
                onValueChange = { title = it },
                label = { Text("Title") },
                modifier = Modifier.fillMaxWidth()
            )
            OutlinedTextField(
                value = description,
                onValueChange = { description = it },
                label = { Text("Description") },
                modifier = Modifier.fillMaxWidth(),
                minLines = 3
            )
            Text("Priority", style = MaterialTheme.typography.labelLarge)
            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                Priority.entries.forEach { p ->
                    FilterChip(
                        selected = priority == p,
                        onClick = { priority = p },
                        label = { Text(p.name) }
                    )
                }
            }
            Spacer(modifier = Modifier.height(16.dp))
            Button(
                onClick = {
                    viewModel.addTask(title, description, priority)
                    onBack()
                },
                modifier = Modifier.fillMaxWidth(),
                enabled = title.isNotBlank()
            ) {
                Text("Add Task")
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun TaskDetailScreen(taskId: Int, onBack: () -> Unit) {
    val repository = remember { TaskRepository() }
    val task by repository.getTask(taskId).collectAsState(initial = null)
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Task Detail") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.Default.ArrowBack, contentDescription = "Back")
                    }
                }
            )
        }
    ) { paddingValues ->
        task?.let { t ->
            Column(
                modifier = Modifier
                    .padding(paddingValues)
                    .padding(16.dp)
            ) {
                Text(t.title, style = MaterialTheme.typography.headlineMedium)
                Spacer(modifier = Modifier.height(8.dp))
                Text(t.description, style = MaterialTheme.typography.bodyLarge)
                Spacer(modifier = Modifier.height(16.dp))
                AssistChip(onClick = {}, label = { Text("Priority: ${t.priority}") })
                AssistChip(
                    onClick = {},
                    label = { Text(if (t.isCompleted) "✅ Completed" else "⏳ Active") }
                )
            }
        } ?: Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            Text("Task not found")
        }
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| MVVM | Model (data) → ViewModel (logic + state) → View (UI); separation of concerns |
| ViewModel | Survives config changes; scoped to lifecycle owner; use `viewModelScope` for coroutines |
| Lifecycle | States: CREATED → STARTED → RESUMED; use lifecycle-aware components to prevent leaks |
| State Management | `mutableStateOf` for Compose; `StateFlow` in ViewModel; sealed classes for screen state |
| State Hoisting | Move state to caller; composable receives value + callbacks; improves testability |
| SavedStateHandle | Survives config changes AND process death; key-value store in ViewModel |
| Repository Pattern | Abstracts data sources; ViewModel only talks to Repository |
| SSOT | Database (Room) is the single source of truth; network updates save to DB, UI observes DB |
| UI vs Business State | UI State = what to display; Business State = domain logic; ViewModel transforms one to the other |
