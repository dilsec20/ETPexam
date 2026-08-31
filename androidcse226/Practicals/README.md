# CSE226: Android App Deployment — Practicals

> All 15 practicals from the syllabus with complete code, explanations, and expected output.

---

## Practical 1: Material 3 Components and Compose Animations

**Aim:** Develop an Android application using Material 3 components and Compose animations.

**Components Used:** TopAppBar, NavigationBar, FAB, Card, AnimatedVisibility, animateColorAsState

```kotlin
package com.example.practical1

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.animation.*
import androidx.compose.animation.core.*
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

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { AnimatedMaterial3App() } }
    }
}

data class Item(val id: Int, val name: String, val description: String, var isFavorite: Boolean = false)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AnimatedMaterial3App() {
    var selectedTab by remember { mutableIntStateOf(0) }
    var items by remember {
        mutableStateOf(listOf(
            Item(1, "Kotlin Basics", "Learn Kotlin fundamentals"),
            Item(2, "Jetpack Compose", "Modern Android UI toolkit"),
            Item(3, "Material Design 3", "Latest Material design system")
        ))
    }
    var showFab by remember { mutableStateOf(true) }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("M3 Animations Demo") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        bottomBar = {
            NavigationBar {
                NavigationBarItem(
                    icon = { Icon(Icons.Default.Home, "Home") },
                    label = { Text("Home") },
                    selected = selectedTab == 0,
                    onClick = { selectedTab = 0; showFab = true }
                )
                NavigationBarItem(
                    icon = { Icon(Icons.Default.Favorite, "Favorites") },
                    label = { Text("Favorites") },
                    selected = selectedTab == 1,
                    onClick = { selectedTab = 1; showFab = false }
                )
            }
        },
        floatingActionButton = {
            AnimatedVisibility(visible = showFab, enter = scaleIn(), exit = scaleOut()) {
                FloatingActionButton(onClick = {
                    val newId = items.size + 1
                    items = items + Item(newId, "New Item $newId", "Added dynamically")
                }) {
                    Icon(Icons.Default.Add, "Add")
                }
            }
        }
    ) { padding ->
        Crossfade(targetState = selectedTab, label = "tab") { tab ->
            when (tab) {
                0 -> LazyColumn(
                    modifier = Modifier.padding(padding),
                    contentPadding = PaddingValues(16.dp),
                    verticalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    items(items, key = { it.id }) { item ->
                        AnimatedItemCard(item = item, onFavoriteToggle = {
                            items = items.map {
                                if (it.id == item.id) it.copy(isFavorite = !it.isFavorite) else it
                            }
                        })
                    }
                }
                1 -> {
                    val favItems = items.filter { it.isFavorite }
                    if (favItems.isEmpty()) {
                        Box(Modifier.fillMaxSize().padding(padding), Alignment.Center) {
                            Text("No favorites yet")
                        }
                    } else {
                        LazyColumn(
                            modifier = Modifier.padding(padding),
                            contentPadding = PaddingValues(16.dp),
                            verticalArrangement = Arrangement.spacedBy(8.dp)
                        ) {
                            items(favItems, key = { it.id }) { item ->
                                AnimatedItemCard(item = item, onFavoriteToggle = {
                                    items = items.map {
                                        if (it.id == item.id) it.copy(isFavorite = !it.isFavorite) else it
                                    }
                                })
                            }
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun AnimatedItemCard(item: Item, onFavoriteToggle: () -> Unit) {
    val cardColor by animateColorAsState(
        targetValue = if (item.isFavorite)
            MaterialTheme.colorScheme.primaryContainer
        else MaterialTheme.colorScheme.surfaceVariant,
        label = "cardColor"
    )
    Card(modifier = Modifier.fillMaxWidth(), colors = CardDefaults.cardColors(containerColor = cardColor)) {
        Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
            Column(Modifier.weight(1f)) {
                Text(item.name, style = MaterialTheme.typography.titleMedium)
                Text(item.description, style = MaterialTheme.typography.bodyMedium)
            }
            IconButton(onClick = onFavoriteToggle) {
                Icon(
                    if (item.isFavorite) Icons.Default.Favorite else Icons.Default.FavoriteBorder,
                    contentDescription = "Favorite",
                    tint = if (item.isFavorite) MaterialTheme.colorScheme.primary
                           else MaterialTheme.colorScheme.onSurfaceVariant
                )
            }
        }
    }
}
```

**Expected Output:** An app with a top app bar, bottom navigation, animated FAB, and cards that change color when favorited. Tab switch uses crossfade animation.

---

## Practical 2: Side Effects and State Management

**Aim:** Implement side effects and state management in a Compose-based application.

```kotlin
package com.example.practical2

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.delay

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { SideEffectsDemo() } }
    }
}

@Composable
fun SideEffectsDemo() {
    var count by remember { mutableIntStateOf(0) }
    var timerRunning by remember { mutableStateOf(false) }
    var elapsedSeconds by remember { mutableIntStateOf(0) }
    var message by remember { mutableStateOf("Press Start to begin timer") }

    // SideEffect: runs every recomposition
    SideEffect {
        Log.d("SideEffectsDemo", "Recomposed! Count = $count")
    }

    // LaunchedEffect: timer that runs when timerRunning changes
    LaunchedEffect(timerRunning) {
        if (timerRunning) {
            while (true) {
                delay(1000)
                elapsedSeconds++
            }
        }
    }

    // LaunchedEffect: milestone message at every 10 seconds
    LaunchedEffect(elapsedSeconds) {
        if (elapsedSeconds > 0 && elapsedSeconds % 10 == 0) {
            message = "🎉 $elapsedSeconds seconds reached!"
        }
    }

    // DisposableEffect: simulate registering/unregistering a listener
    DisposableEffect(timerRunning) {
        if (timerRunning) {
            Log.d("SideEffectsDemo", "Timer listener REGISTERED")
        }
        onDispose {
            Log.d("SideEffectsDemo", "Timer listener UNREGISTERED")
        }
    }

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Side Effects Demo", style = MaterialTheme.typography.headlineMedium)
        Spacer(Modifier.height(24.dp))
        
        // Counter with SideEffect
        Card(modifier = Modifier.fillMaxWidth()) {
            Column(Modifier.padding(16.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                Text("Counter (SideEffect logs every recomposition)")
                Text("$count", style = MaterialTheme.typography.displayMedium)
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    Button(onClick = { count-- }) { Text("-") }
                    Button(onClick = { count++ }) { Text("+") }
                }
            }
        }
        
        Spacer(Modifier.height(16.dp))
        
        // Timer with LaunchedEffect
        Card(modifier = Modifier.fillMaxWidth()) {
            Column(Modifier.padding(16.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                Text("Timer (LaunchedEffect)")
                Text("${elapsedSeconds}s", style = MaterialTheme.typography.displayMedium)
                Text(message, style = MaterialTheme.typography.bodyMedium)
                Spacer(Modifier.height(8.dp))
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    Button(onClick = { timerRunning = !timerRunning }) {
                        Text(if (timerRunning) "Pause" else "Start")
                    }
                    OutlinedButton(onClick = { elapsedSeconds = 0; timerRunning = false; message = "Timer reset" }) {
                        Text("Reset")
                    }
                }
            }
        }
        
        Spacer(Modifier.height(16.dp))
        Text("Check Logcat (tag: SideEffectsDemo) for DisposableEffect logs")
    }
}
```

**Expected Output:** A counter that logs every recomposition (SideEffect), a timer using LaunchedEffect that shows milestone messages, and DisposableEffect logs in Logcat when the timer listener is registered/unregistered.

---

## Practical 3: Kotlin Coroutines for Asynchronous Task Execution

**Aim:** Create an application using Kotlin Coroutines for asynchronous task execution.

```kotlin
package com.example.practical3

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.*

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { CoroutinesDemo() } }
    }
}

@Composable
fun CoroutinesDemo() {
    var result by remember { mutableStateOf("") }
    var isLoading by remember { mutableStateOf(false) }
    var progress by remember { mutableFloatStateOf(0f) }
    val scope = rememberCoroutineScope()

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("Coroutines Demo", style = MaterialTheme.typography.headlineMedium)

        // launch example
        Button(onClick = {
            isLoading = true
            result = ""
            progress = 0f
            scope.launch {
                for (i in 1..10) {
                    delay(300)
                    progress = i / 10f
                }
                result = "Task completed with launch!"
                isLoading = false
            }
        }, enabled = !isLoading) { Text("Run with launch") }

        // async example
        Button(onClick = {
            isLoading = true
            result = ""
            scope.launch {
                val deferred1 = async(Dispatchers.IO) { delay(1000); "User data loaded" }
                val deferred2 = async(Dispatchers.IO) { delay(1500); "Posts loaded" }
                val r1 = deferred1.await()
                val r2 = deferred2.await()
                result = "$r1\n$r2\n(Both ran concurrently in ~1.5s)"
                isLoading = false
            }
        }, enabled = !isLoading) { Text("Run with async (parallel)") }

        // withTimeout example
        Button(onClick = {
            isLoading = true
            result = ""
            scope.launch {
                val r = withTimeoutOrNull(1000) {
                    delay(2000)
                    "Completed"
                }
                result = r ?: "⏰ Operation timed out!"
                isLoading = false
            }
        }, enabled = !isLoading) { Text("Run with timeout (will timeout)") }

        // Progress and result display
        if (isLoading) {
            LinearProgressIndicator(progress = { progress }, modifier = Modifier.fillMaxWidth())
            Text("Processing...")
        }
        if (result.isNotBlank()) {
            Card(Modifier.fillMaxWidth()) {
                Text(result, Modifier.padding(16.dp), style = MaterialTheme.typography.bodyLarge)
            }
        }
    }
}
```

**Expected Output:** Three buttons demonstrating `launch` (with progress bar), `async` (parallel execution), and `withTimeoutOrNull` (timeout scenario).

---

## Practical 4: Flow, StateFlow, and SharedFlow

**Aim:** Develop an application using Flow, StateFlow, and SharedFlow for reactive data handling.

```kotlin
package com.example.practical4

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
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

class ReactiveViewModel : ViewModel() {
    // StateFlow: holds current temperature
    private val _temperature = MutableStateFlow(25.0)
    val temperature: StateFlow<Double> = _temperature.asStateFlow()

    // SharedFlow: one-time alert events
    private val _alerts = MutableSharedFlow<String>()
    val alerts: SharedFlow<String> = _alerts.asSharedFlow()

    // Cold Flow: simulated sensor readings
    val sensorReadings: Flow<Double> = flow {
        while (true) {
            delay(2000)
            val reading = 20.0 + (Math.random() * 15)
            emit(reading)
        }
    }

    init {
        // Collect sensor readings into StateFlow + trigger alerts
        viewModelScope.launch {
            sensorReadings.collect { reading ->
                _temperature.value = reading
                if (reading > 30.0) {
                    _alerts.emit("⚠️ High temperature: ${"%.1f".format(reading)}°C")
                }
            }
        }
    }

    // Flow with operators
    val temperatureHistory: StateFlow<List<String>> = _temperature
        .map { temp -> "${"%.1f".format(temp)}°C at ${System.currentTimeMillis() % 100000}" }
        .scan(emptyList<String>()) { acc, value -> (acc + value).takeLast(10) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { ReactiveScreen() } }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ReactiveScreen(viewModel: ReactiveViewModel = viewModel()) {
    val temperature by viewModel.temperature.collectAsState()
    val history by viewModel.temperatureHistory.collectAsState()
    val snackbarHostState = remember { SnackbarHostState() }

    LaunchedEffect(Unit) {
        viewModel.alerts.collect { alert ->
            snackbarHostState.showSnackbar(alert)
        }
    }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = { TopAppBar(title = { Text("Reactive Programming Demo") }) }
    ) { padding ->
        Column(Modifier.padding(padding).padding(16.dp)) {
            // Current temperature (StateFlow)
            Card(Modifier.fillMaxWidth()) {
                Column(Modifier.padding(16.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                    Text("Current Temperature (StateFlow)", style = MaterialTheme.typography.titleMedium)
                    Text("${"%.1f".format(temperature)}°C", style = MaterialTheme.typography.displayMedium)
                    Text(if (temperature > 30) "🔴 HOT" else "🟢 Normal")
                }
            }
            Spacer(Modifier.height(16.dp))
            Text("Reading History (Flow operators: map + scan)", style = MaterialTheme.typography.titleMedium)
            LazyColumn {
                items(history.reversed()) { entry ->
                    ListItem(headlineContent = { Text(entry) })
                    HorizontalDivider()
                }
            }
        }
    }
}
```

**Expected Output:** Live temperature display updating every 2 seconds via StateFlow, snackbar alerts via SharedFlow when temperature exceeds 30°C, and a scrolling history list built with Flow operators.

---

## Practical 5: Multi-Screen MVVM Application

**Aim:** Design a multi-screen Android application using MVVM architecture and ViewModel.

```kotlin
package com.example.practical5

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
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewmodel.compose.viewModel
import kotlinx.coroutines.flow.*

data class Product(val id: Int, val name: String, val price: Double, val description: String)

class ProductViewModel : ViewModel() {
    private val _products = MutableStateFlow(listOf(
        Product(1, "Laptop", 55000.0, "High performance laptop with 16GB RAM"),
        Product(2, "Smartphone", 25000.0, "5G enabled smartphone with AMOLED display"),
        Product(3, "Headphones", 3500.0, "Wireless noise-cancelling headphones"),
        Product(4, "Tablet", 30000.0, "10-inch tablet for productivity"),
        Product(5, "Smartwatch", 8000.0, "Fitness tracking smartwatch")
    ))
    val products: StateFlow<List<Product>> = _products.asStateFlow()

    fun getProduct(id: Int): Product? = _products.value.find { it.id == id }
}

sealed class Screen {
    object List : Screen()
    data class Detail(val productId: Int) : Screen()
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { ProductApp() } }
    }
}

@Composable
fun ProductApp(viewModel: ProductViewModel = viewModel()) {
    var currentScreen by remember { mutableStateOf<Screen>(Screen.List) }

    when (val screen = currentScreen) {
        is Screen.List -> ProductListScreen(
            viewModel = viewModel,
            onProductClick = { currentScreen = Screen.Detail(it) }
        )
        is Screen.Detail -> ProductDetailScreen(
            product = viewModel.getProduct(screen.productId),
            onBack = { currentScreen = Screen.List }
        )
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ProductListScreen(viewModel: ProductViewModel, onProductClick: (Int) -> Unit) {
    val products by viewModel.products.collectAsState()

    Scaffold(
        topBar = { TopAppBar(title = { Text("Products") }) }
    ) { padding ->
        LazyColumn(Modifier.padding(padding), contentPadding = PaddingValues(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)) {
            items(products, key = { it.id }) { product ->
                Card(Modifier.fillMaxWidth().clickable { onProductClick(product.id) }) {
                    Column(Modifier.padding(16.dp)) {
                        Text(product.name, style = MaterialTheme.typography.titleMedium)
                        Text("₹${product.price}", style = MaterialTheme.typography.bodyLarge)
                    }
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ProductDetailScreen(product: Product?, onBack: () -> Unit) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(product?.name ?: "Not Found") },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.Default.ArrowBack, "Back")
                    }
                }
            )
        }
    ) { padding ->
        product?.let {
            Column(Modifier.padding(padding).padding(16.dp)) {
                Text(it.name, style = MaterialTheme.typography.headlineMedium)
                Spacer(Modifier.height(8.dp))
                Text("₹${it.price}", style = MaterialTheme.typography.headlineSmall,
                    color = MaterialTheme.colorScheme.primary)
                Spacer(Modifier.height(16.dp))
                Text(it.description, style = MaterialTheme.typography.bodyLarge)
            }
        }
    }
}
```

**Expected Output:** A product list screen with cards. Tapping a product navigates to a detail screen. ViewModel holds state and survives rotation.

---

## Practical 6: Repository Pattern

**Aim:** Implement Repository Pattern for managing application data.

```kotlin
package com.example.practical6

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
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

// Model
data class Student(val id: Int, val name: String, val grade: String)

// Simulated Remote Data Source
class RemoteDataSource {
    suspend fun fetchStudents(): List<Student> {
        delay(1500) // Simulate network
        return listOf(
            Student(1, "Alice", "A"),
            Student(2, "Bob", "B+"),
            Student(3, "Charlie", "A-")
        )
    }
}

// Simulated Local Data Source
class LocalDataSource {
    private val cache = mutableListOf<Student>()
    fun getStudents(): List<Student> = cache.toList()
    fun saveStudents(students: List<Student>) { cache.clear(); cache.addAll(students) }
}

// Repository (abstracts data sources)
class StudentRepository(
    private val remote: RemoteDataSource = RemoteDataSource(),
    private val local: LocalDataSource = LocalDataSource()
) {
    private val _students = MutableStateFlow<List<Student>>(emptyList())
    val students: StateFlow<List<Student>> = _students.asStateFlow()

    suspend fun refreshStudents(): Result<Unit> {
        return try {
            val remoteStudents = remote.fetchStudents()
            local.saveStudents(remoteStudents)
            _students.value = local.getStudents()
            Result.success(Unit)
        } catch (e: Exception) {
            _students.value = local.getStudents() // Fallback to cache
            Result.failure(e)
        }
    }
}

// ViewModel
class StudentViewModel : ViewModel() {
    private val repository = StudentRepository()
    val students = repository.students
    
    private val _isLoading = MutableStateFlow(false)
    val isLoading = _isLoading.asStateFlow()
    
    private val _message = MutableSharedFlow<String>()
    val message = _message.asSharedFlow()

    init { refresh() }

    fun refresh() {
        viewModelScope.launch {
            _isLoading.value = true
            val result = repository.refreshStudents()
            _isLoading.value = false
            if (result.isFailure) _message.emit("Failed to refresh: ${result.exceptionOrNull()?.message}")
            else _message.emit("Data refreshed from server")
        }
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { RepositoryScreen() } }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RepositoryScreen(viewModel: StudentViewModel = viewModel()) {
    val students by viewModel.students.collectAsState()
    val isLoading by viewModel.isLoading.collectAsState()
    val snackbar = remember { SnackbarHostState() }

    LaunchedEffect(Unit) { viewModel.message.collect { snackbar.showSnackbar(it) } }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbar) },
        topBar = { TopAppBar(title = { Text("Repository Pattern Demo") }) }
    ) { padding ->
        Column(Modifier.padding(padding).padding(16.dp)) {
            Button(onClick = { viewModel.refresh() }, Modifier.fillMaxWidth()) { Text("Refresh from Server") }
            Spacer(Modifier.height(16.dp))
            if (isLoading) LinearProgressIndicator(Modifier.fillMaxWidth())
            LazyColumn {
                items(students, key = { it.id }) { student ->
                    ListItem(
                        headlineContent = { Text(student.name) },
                        supportingContent = { Text("Grade: ${student.grade}") }
                    )
                    HorizontalDivider()
                }
            }
        }
    }
}
```

**Expected Output:** App loads student data via Repository (remote → local cache). Refresh button shows loading indicator and snackbar message on completion.

---

## Practical 7: Room Database with CRUD Operations

**Aim:** Create a Room Database application with CRUD operations.

```kotlin
package com.example.practical7

import android.app.Application
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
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
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.room.*
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

@Entity(tableName = "contacts")
data class Contact(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val phone: String,
    val email: String
)

@Dao
interface ContactDao {
    @Query("SELECT * FROM contacts ORDER BY name ASC")
    fun getAll(): Flow<List<Contact>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(contact: Contact)

    @Update
    suspend fun update(contact: Contact)

    @Delete
    suspend fun delete(contact: Contact)
}

@Database(entities = [Contact::class], version = 1, exportSchema = false)
abstract class ContactDatabase : RoomDatabase() {
    abstract fun contactDao(): ContactDao
    companion object {
        @Volatile private var INSTANCE: ContactDatabase? = null
        fun get(context: android.content.Context): ContactDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(context.applicationContext,
                    ContactDatabase::class.java, "contacts_db").build().also { INSTANCE = it }
            }
        }
    }
}

class ContactViewModel(app: Application) : AndroidViewModel(app) {
    private val dao = ContactDatabase.get(app).contactDao()
    val contacts = dao.getAll().stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())

    fun add(name: String, phone: String, email: String) = viewModelScope.launch {
        dao.insert(Contact(name = name, phone = phone, email = email))
    }
    fun update(contact: Contact) = viewModelScope.launch { dao.update(contact) }
    fun delete(contact: Contact) = viewModelScope.launch { dao.delete(contact) }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { ContactsApp() } }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ContactsApp(vm: ContactViewModel = viewModel()) {
    val contacts by vm.contacts.collectAsState()
    var showDialog by remember { mutableStateOf(false) }

    Scaffold(
        topBar = { TopAppBar(title = { Text("Contacts (${contacts.size})") }) },
        floatingActionButton = {
            FloatingActionButton(onClick = { showDialog = true }) {
                Icon(Icons.Default.Add, "Add")
            }
        }
    ) { padding ->
        LazyColumn(Modifier.padding(padding), contentPadding = PaddingValues(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)) {
            items(contacts, key = { it.id }) { contact ->
                Card(Modifier.fillMaxWidth()) {
                    Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
                        Column(Modifier.weight(1f)) {
                            Text(contact.name, style = MaterialTheme.typography.titleMedium)
                            Text("📞 ${contact.phone}")
                            Text("✉️ ${contact.email}")
                        }
                        IconButton(onClick = { vm.delete(contact) }) {
                            Icon(Icons.Default.Delete, "Delete")
                        }
                    }
                }
            }
        }
    }

    if (showDialog) {
        var name by remember { mutableStateOf("") }
        var phone by remember { mutableStateOf("") }
        var email by remember { mutableStateOf("") }
        AlertDialog(
            onDismissRequest = { showDialog = false },
            title = { Text("Add Contact") },
            text = {
                Column {
                    OutlinedTextField(name, { name = it }, label = { Text("Name") }, modifier = Modifier.fillMaxWidth())
                    OutlinedTextField(phone, { phone = it }, label = { Text("Phone") }, modifier = Modifier.fillMaxWidth())
                    OutlinedTextField(email, { email = it }, label = { Text("Email") }, modifier = Modifier.fillMaxWidth())
                }
            },
            confirmButton = {
                Button(onClick = { vm.add(name, phone, email); showDialog = false }, enabled = name.isNotBlank()) {
                    Text("Save")
                }
            },
            dismissButton = { TextButton(onClick = { showDialog = false }) { Text("Cancel") } }
        )
    }
}
```

**Expected Output:** Contact manager app with add/delete functionality. Contacts persist in Room database across app restarts.

---

## Practical 8: Offline-First App using Room and Flow

**Aim:** Develop an offline-first Android application using Room and Flow.

```kotlin
// This extends Practical 7 by adding a simulated network sync layer
// The key addition is: DAO returns Flow → UI auto-updates → Repository syncs in background

// Key code addition to the Repository:
class ContactRepository(private val dao: ContactDao) {
    // SSOT: Always read from local database
    fun getAllContacts(): Flow<List<Contact>> = dao.getAll()

    // Save locally first (works offline)
    suspend fun addContact(contact: Contact) {
        dao.insert(contact)
        // Background sync (fire-and-forget)
        try {
            // remoteApi.uploadContact(contact)  // Would sync to server
        } catch (e: Exception) {
            // Will retry when online
        }
    }

    // Sync from remote → local
    suspend fun syncFromServer() {
        try {
            // val remoteContacts = remoteApi.fetchAllContacts()
            // dao.insertAll(remoteContacts)  // Room Flow auto-notifies UI
        } catch (e: Exception) {
            // Offline — use local data (already happening via Flow)
        }
    }
}
// The rest of the app remains the same as Practical 7.
// The Flow-based DAO ensures UI always shows latest local data.
```

**Expected Output:** Same as Practical 7 but with offline-first architecture. Data persists locally and would sync with server when available.

---

## Practical 9: Current Location Display

**Aim:** Build an application to access and display the user's current location.

```kotlin
package com.example.practical9

import android.Manifest
import android.annotation.SuppressLint
import android.content.pm.PackageManager
import android.location.Geocoder
import android.os.Bundle
import android.os.Looper
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import com.google.android.gms.location.*
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.util.Locale

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { LocationApp() } }
    }
}

@Composable
fun LocationApp() {
    val context = LocalContext.current
    var hasPermission by remember {
        mutableStateOf(ContextCompat.checkSelfPermission(
            context, Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED)
    }
    var latitude by remember { mutableStateOf(0.0) }
    var longitude by remember { mutableStateOf(0.0) }
    var address by remember { mutableStateOf("Tap 'Get Location'") }
    var isLoading by remember { mutableStateOf(false) }

    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> hasPermission = granted }

    Column(
        Modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("My Location", style = MaterialTheme.typography.headlineMedium)
        Spacer(Modifier.height(24.dp))

        if (!hasPermission) {
            Button(onClick = { permissionLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION) }) {
                Text("Grant Location Permission")
            }
        } else {
            Card(Modifier.fillMaxWidth()) {
                Column(Modifier.padding(16.dp)) {
                    Text("Latitude: $latitude")
                    Text("Longitude: $longitude")
                    Spacer(Modifier.height(8.dp))
                    Text("Address: $address", style = MaterialTheme.typography.bodyLarge)
                }
            }
            Spacer(Modifier.height(16.dp))
            Button(onClick = {
                isLoading = true
                val client = LocationServices.getFusedLocationProviderClient(context)
                @SuppressLint("MissingPermission")
                val task = client.lastLocation
                task.addOnSuccessListener { location ->
                    if (location != null) {
                        latitude = location.latitude
                        longitude = location.longitude
                    }
                    isLoading = false
                }
            }) { Text(if (isLoading) "Loading..." else "Get Location") }

            // Reverse geocode when lat/lng changes
            LaunchedEffect(latitude, longitude) {
                if (latitude != 0.0) {
                    address = withContext(Dispatchers.IO) {
                        try {
                            val geocoder = Geocoder(context, Locale.getDefault())
                            @Suppress("DEPRECATION")
                            val results = geocoder.getFromLocation(latitude, longitude, 1)
                            results?.firstOrNull()?.getAddressLine(0) ?: "Address not found"
                        } catch (e: Exception) { "Geocoding failed: ${e.message}" }
                    }
                }
            }
        }
    }
}
```

**Expected Output:** App requests location permission, then displays latitude, longitude, and reverse-geocoded address when the user taps "Get Location".

---

## Practical 10: Google Maps Compose with Map Customization

**Aim:** Integrate Google Maps Compose and implement map customization features.

```kotlin
package com.example.practical10

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import com.google.android.gms.maps.model.CameraPosition
import com.google.android.gms.maps.model.LatLng
import com.google.maps.android.compose.*

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MaterialTheme { MapsApp() } }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MapsApp() {
    val places = listOf(
        "India Gate" to LatLng(28.6129, 77.2295),
        "Red Fort" to LatLng(28.6562, 77.2410),
        "Qutub Minar" to LatLng(28.5245, 77.1855),
        "Lotus Temple" to LatLng(28.5535, 77.2588),
        "Humayun's Tomb" to LatLng(28.5933, 77.2507)
    )

    var mapType by remember { mutableStateOf(MapType.NORMAL) }
    var selectedPlace by remember { mutableStateOf<String?>(null) }
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(LatLng(28.6, 77.23), 11f)
    }

    Scaffold(
        topBar = { TopAppBar(title = { Text("Delhi Landmarks") }) }
    ) { padding ->
        Column(Modifier.padding(padding)) {
            // Map type selector
            Row(Modifier.padding(8.dp), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                FilterChip(mapType == MapType.NORMAL, { mapType = MapType.NORMAL }, label = { Text("Normal") })
                FilterChip(mapType == MapType.SATELLITE, { mapType = MapType.SATELLITE }, label = { Text("Satellite") })
                FilterChip(mapType == MapType.TERRAIN, { mapType = MapType.TERRAIN }, label = { Text("Terrain") })
                FilterChip(mapType == MapType.HYBRID, { mapType = MapType.HYBRID }, label = { Text("Hybrid") })
            }

            selectedPlace?.let {
                Card(Modifier.fillMaxWidth().padding(horizontal = 8.dp)) {
                    Text("Selected: $it", Modifier.padding(12.dp))
                }
            }

            GoogleMap(
                modifier = Modifier.fillMaxSize(),
                cameraPositionState = cameraPositionState,
                properties = MapProperties(mapType = mapType),
                uiSettings = MapUiSettings(zoomControlsEnabled = true, compassEnabled = true)
            ) {
                places.forEach { (name, latLng) ->
                    Marker(
                        state = MarkerState(position = latLng),
                        title = name,
                        snippet = "Lat: ${latLng.latitude}, Lng: ${latLng.longitude}",
                        onClick = { selectedPlace = name; false }
                    )
                }
                // Connect landmarks with polyline
                Polyline(points = places.map { it.second }, color = Color.Blue, width = 3f)
                // Circle around India Gate
                Circle(center = places[0].second, radius = 500.0,
                    fillColor = Color.Blue.copy(alpha = 0.1f), strokeColor = Color.Blue, strokeWidth = 2f)
            }
        }
    }
}
```

**Expected Output:** Google Map showing Delhi landmarks with markers, a polyline connecting them, a circle around India Gate, and map type switcher chips.

---

## Practical 11: Unit Testing with JUnit

**Aim:** Write basic unit tests for Android application components using JUnit.

```kotlin
// src/main/java/.../StringUtils.kt
object StringUtils {
    fun reverse(input: String): String = input.reversed()
    fun isPalindrome(input: String): Boolean {
        val cleaned = input.lowercase().filter { it.isLetterOrDigit() }
        return cleaned == cleaned.reversed()
    }
    fun wordCount(input: String): Int = input.trim().split("\\s+".toRegex()).filter { it.isNotEmpty() }.size
    fun capitalize(input: String): String = input.replaceFirstChar { it.uppercase() }
}

// src/test/java/.../StringUtilsTest.kt
import org.junit.Assert.*
import org.junit.Test

class StringUtilsTest {
    @Test fun `reverse returns reversed string`() = assertEquals("olleH", StringUtils.reverse("Hello"))
    @Test fun `reverse empty string`() = assertEquals("", StringUtils.reverse(""))
    @Test fun `isPalindrome returns true for palindrome`() = assertTrue(StringUtils.isPalindrome("madam"))
    @Test fun `isPalindrome ignores case and spaces`() = assertTrue(StringUtils.isPalindrome("A man a plan a canal Panama"))
    @Test fun `isPalindrome returns false for non-palindrome`() = assertFalse(StringUtils.isPalindrome("hello"))
    @Test fun `wordCount counts words correctly`() = assertEquals(3, StringUtils.wordCount("Hello World Kotlin"))
    @Test fun `wordCount handles extra spaces`() = assertEquals(2, StringUtils.wordCount("  Hello   World  "))
    @Test fun `wordCount empty string returns 0`() = assertEquals(0, StringUtils.wordCount(""))
    @Test fun `capitalize capitalizes first letter`() = assertEquals("Hello", StringUtils.capitalize("hello"))
}

// Run: ./gradlew test
```

**Expected Output:** All 9 tests pass when running `./gradlew test`.

---

## Practical 12: Compose UI Testing

**Aim:** Perform Compose UI testing for Android screens.

```kotlin
// src/main/java/.../CounterScreen.kt
@Composable
fun CounterScreen() {
    var count by remember { mutableIntStateOf(0) }
    Column(Modifier.padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
        Text("$count", Modifier.testTag("counter_text"), style = MaterialTheme.typography.displayLarge)
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { count-- }, Modifier.testTag("decrement_btn")) { Text("-") }
            Button(onClick = { count++ }, Modifier.testTag("increment_btn")) { Text("+") }
            Button(onClick = { count = 0 }, Modifier.testTag("reset_btn")) { Text("Reset") }
        }
    }
}

// src/androidTest/java/.../CounterScreenTest.kt
@RunWith(AndroidJUnit4::class)
class CounterScreenTest {
    @get:Rule val rule = createComposeRule()

    @Test fun initial_count_is_zero() {
        rule.setContent { CounterScreen() }
        rule.onNodeWithTag("counter_text").assertTextEquals("0")
    }

    @Test fun increment_increases_count() {
        rule.setContent { CounterScreen() }
        rule.onNodeWithTag("increment_btn").performClick()
        rule.onNodeWithTag("counter_text").assertTextEquals("1")
    }

    @Test fun decrement_decreases_count() {
        rule.setContent { CounterScreen() }
        rule.onNodeWithTag("increment_btn").performClick() // count = 1
        rule.onNodeWithTag("decrement_btn").performClick() // count = 0
        rule.onNodeWithTag("counter_text").assertTextEquals("0")
    }

    @Test fun reset_sets_count_to_zero() {
        rule.setContent { CounterScreen() }
        repeat(5) { rule.onNodeWithTag("increment_btn").performClick() } // count = 5
        rule.onNodeWithTag("reset_btn").performClick()
        rule.onNodeWithTag("counter_text").assertTextEquals("0")
    }

    @Test fun all_buttons_exist() {
        rule.setContent { CounterScreen() }
        rule.onNodeWithTag("increment_btn").assertExists().assertIsDisplayed()
        rule.onNodeWithTag("decrement_btn").assertExists().assertIsDisplayed()
        rule.onNodeWithTag("reset_btn").assertExists().assertIsDisplayed()
    }
}

// Run: ./gradlew connectedAndroidTest
```

**Expected Output:** All 5 UI tests pass when running on an emulator/device.

---

## Practical 13: Debugging with Logcat

**Aim:** Debug Android applications using Logcat and Android Studio tools.

```kotlin
package com.example.practical13

import android.os.Bundle
import android.util.Log
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    companion object { private const val TAG = "DebuggingDemo" }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d(TAG, "onCreate called")
        setContent { MaterialTheme { DebuggingScreen() } }
    }
    override fun onResume() { super.onResume(); Log.i(TAG, "onResume: App is in foreground") }
    override fun onPause() { super.onPause(); Log.i(TAG, "onPause: App going to background") }
    override fun onDestroy() { super.onDestroy(); Log.w(TAG, "onDestroy: Activity being destroyed") }
}

@Composable
fun DebuggingScreen() {
    var input by remember { mutableStateOf("") }
    var output by remember { mutableStateOf("Enter a number to calculate factorial") }

    Column(Modifier.fillMaxSize().padding(24.dp)) {
        Text("Debugging Demo", style = MaterialTheme.typography.headlineMedium)
        Spacer(Modifier.height(16.dp))
        
        OutlinedTextField(value = input, onValueChange = { input = it },
            label = { Text("Enter a number") }, modifier = Modifier.fillMaxWidth())
        Spacer(Modifier.height(8.dp))
        
        Button(onClick = {
            Log.d("DebuggingDemo", "Button clicked with input: '$input'")
            try {
                val number = input.toInt()
                Log.d("DebuggingDemo", "Parsed number: $number")
                
                if (number < 0) {
                    Log.w("DebuggingDemo", "Negative number entered: $number")
                    output = "Error: Please enter a positive number"
                    return@Button
                }
                
                val result = factorial(number)
                Log.i("DebuggingDemo", "Factorial($number) = $result")
                output = "Factorial($number) = $result"
            } catch (e: NumberFormatException) {
                Log.e("DebuggingDemo", "Invalid input: '$input'", e)
                output = "Error: Invalid number format"
            } catch (e: Exception) {
                Log.e("DebuggingDemo", "Unexpected error", e)
                output = "Error: ${e.message}"
            }
        }, Modifier.fillMaxWidth()) { Text("Calculate Factorial") }
        
        Spacer(Modifier.height(16.dp))
        Card(Modifier.fillMaxWidth()) { Text(output, Modifier.padding(16.dp)) }
        
        Spacer(Modifier.height(24.dp))
        Text("Open Logcat with tag filter 'DebuggingDemo' to see logs",
            style = MaterialTheme.typography.bodySmall)
    }
}

fun factorial(n: Int): Long {
    Log.v("DebuggingDemo", "Computing factorial($n)")
    return if (n <= 1) 1L else n * factorial(n - 1)
}
```

**Expected Output:** Factorial calculator with comprehensive Logcat logging at all levels. Students can observe logs in Logcat panel filtered by tag "DebuggingDemo".

---

## Practical 14: Git Repository Management

**Aim:** Create and manage a Git repository for an Android project.

### Step-by-Step Commands

```bash
# Step 1: Create project directory
mkdir MyAndroidProject
cd MyAndroidProject

# Step 2: Initialize Git
git init

# Step 3: Create .gitignore
cat > .gitignore << 'EOF'
*.iml
.gradle/
/build/
/local.properties
.idea/
.DS_Store
EOF

# Step 4: Create initial files
echo "# My Android Project" > README.md
mkdir -p app/src/main/java

# Step 5: First commit
git add .
git commit -m "chore: Initial project setup"

# Step 6: Add feature files
echo "class MainActivity : ComponentActivity()" > app/src/main/java/MainActivity.kt
git add .
git commit -m "feat: Add main activity"

# Step 7: Check status and history
git status
git log --oneline
# Output:
# b2c3d4e feat: Add main activity
# a1b2c3d chore: Initial project setup

# Step 8: Connect to GitHub
git remote add origin https://github.com/username/MyAndroidProject.git
git push -u origin main

# Step 9: Make changes and push
echo "class UserScreen" > app/src/main/java/UserScreen.kt
git add .
git commit -m "feat: Add user screen"
git push

# Step 10: View complete history
git log --oneline --graph
```

**Expected Output:** Successfully created local Git repository, made commits, connected to GitHub, and pushed changes.

---

## Practical 15: Branching, Merging, and Conflict Resolution

**Aim:** Implement branching, merging, and conflict resolution using Git.

### Step-by-Step Commands

```bash
# === Setup ===
mkdir GitBranchDemo && cd GitBranchDemo
git init
echo "# Git Branch Demo" > README.md
echo "Version 1" > app.txt
git add . && git commit -m "Initial commit"

# === Create and work on feature branch ===
git checkout -b feature/login
echo "Login Screen Code" > login.kt
echo "Version 2 - with login" > app.txt
git add . && git commit -m "feat: Add login screen"

# === Switch back to main and make different changes ===
git checkout main
echo "Version 2 - with dashboard" > app.txt   # Same file, different change!
echo "Dashboard Code" > dashboard.kt
git add . && git commit -m "feat: Add dashboard"

# === Merge feature into main (will cause conflict on app.txt) ===
git merge feature/login
# CONFLICT (content): Merge conflict in app.txt

# === View the conflict ===
cat app.txt
# <<<<<<< HEAD
# Version 2 - with dashboard
# =======
# Version 2 - with login
# >>>>>>> feature/login

# === Resolve the conflict (keep both changes) ===
echo "Version 3 - with dashboard and login" > app.txt

# === Mark as resolved and complete merge ===
git add app.txt
git commit -m "merge: Resolve conflict - combine dashboard and login"

# === View the merge graph ===
git log --oneline --graph
# *   e5f6g7h merge: Resolve conflict - combine dashboard and login
# |\
# | * c3d4e5f feat: Add login screen
# * | a1b2c3d feat: Add dashboard
# |/
# * 9z8y7x6 Initial commit

# === Clean up feature branch ===
git branch -d feature/login

# === Verify final state ===
cat app.txt     # "Version 3 - with dashboard and login"
ls              # README.md  app.txt  dashboard.kt  login.kt
git log --oneline
```

**Expected Output:** Created branches, made diverging changes, encountered and resolved a merge conflict, and visualized the merge graph.

---

## Summary of All Practicals

| # | Practical | Unit | Key Concepts |
|---|-----------|------|-------------|
| 1 | Material 3 + Animations | Unit 1 | TopAppBar, NavigationBar, FAB, Card, AnimatedVisibility, animateColorAsState |
| 2 | Side Effects + State | Unit 1 | LaunchedEffect, DisposableEffect, SideEffect, remember |
| 3 | Coroutines | Unit 2 | launch, async, withTimeout, Dispatchers |
| 4 | Flow/StateFlow/SharedFlow | Unit 2 | Cold Flow, StateFlow, SharedFlow, Flow operators |
| 5 | MVVM Multi-Screen | Unit 3 | ViewModel, StateFlow, screen navigation, sealed class |
| 6 | Repository Pattern | Unit 3 | Repository, Remote/Local data sources, SSOT |
| 7 | Room CRUD | Unit 4 | Entity, DAO, Database, Insert/Update/Delete/Query |
| 8 | Offline-First App | Unit 4 | Room + Flow, background sync, cache-first |
| 9 | Current Location | Unit 5 | FusedLocationProvider, permissions, reverse geocoding |
| 10 | Google Maps | Unit 5 | GoogleMap, Markers, Polyline, MapType, MapProperties |
| 11 | JUnit Testing | Unit 6 | @Test, assertEquals, assertTrue, assertFalse |
| 12 | Compose UI Testing | Unit 6 | ComposeTestRule, testTag, performClick, assertTextEquals |
| 13 | Logcat Debugging | Unit 6 | Log.d/i/w/e, TAG filtering, exception logging |
| 14 | Git Repository | Unit 6 | git init, add, commit, push, remote |
| 15 | Git Branching | Unit 6 | branch, merge, conflict resolution, merge graph |
