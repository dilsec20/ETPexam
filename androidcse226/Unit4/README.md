# Unit 4: Local Data Persistence and Offline Storage

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Room Database** | An abstraction layer over SQLite provided by Android Jetpack. It provides compile-time SQL query verification, reduces boilerplate, and integrates with Kotlin Coroutines and Flow. |
| **Entity** | A Kotlin data class annotated with `@Entity` that represents a table in the Room database. Each property maps to a column. |
| **DAO (Data Access Object)** | An interface annotated with `@Dao` that defines methods for database operations (insert, update, delete, query). Room generates the implementation at compile time. |
| **RoomDatabase** | An abstract class annotated with `@Database` that serves as the main access point to the SQLite database. It holds references to DAOs and defines the database configuration. |
| **Primary Key** | A unique identifier for each row in a table, annotated with `@PrimaryKey`. Can be auto-generated using `autoGenerate = true`. |
| **Relationship** | Associations between entities (One-to-One, One-to-Many, Many-to-Many) defined using `@Relation`, `@Embedded`, and junction tables. |
| **Type Converter** | A class annotated with `@TypeConverters` that converts complex types (Date, List, Enum) to/from primitive types that SQLite can store. |
| **Database Migration** | The process of updating the database schema (adding/removing columns or tables) while preserving existing data, using `Migration` objects. |
| **OnConflictStrategy** | Defines what happens when an insert/update conflicts with existing data. Options: `REPLACE`, `IGNORE`, `ABORT`. |
| **Offline-First** | An app architecture where the local database is the primary data source, and the app functions fully without network connectivity. |
| **Data Synchronization** | The process of keeping local (Room) and remote (API) data consistent, typically using a Repository that syncs in the background. |
| **Flow with Room** | Room can return `Flow<T>` from DAO queries, enabling reactive observation — the UI automatically updates when database data changes. |

---

## 4.1 Room Database Architecture

### Components Overview

```
┌──────────────────────────────────────────────┐
│              Room Database                    │
│  @Database(entities = [...], version = 1)     │
│                                              │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐ │
│  │  Entity   │   │  Entity   │   │  Entity   │ │
│  │  @Entity  │   │  @Entity  │   │  @Entity  │ │
│  │ (Table 1) │   │ (Table 2) │   │ (Table 3) │ │
│  └──────────┘   └──────────┘   └──────────┘ │
│                                              │
│  ┌──────────┐   ┌──────────┐                 │
│  │   DAO    │   │   DAO    │                 │
│  │   @Dao   │   │   @Dao   │                 │
│  │(Queries) │   │(Queries) │                 │
│  └──────────┘   └──────────┘                 │
└──────────────────────────────────────────────┘
```

### Dependencies

```kotlin
// build.gradle.kts (Module level)
plugins {
    id("com.google.devtools.ksp") version "1.9.22-1.0.17"
}

dependencies {
    val roomVersion = "2.6.1"
    implementation("androidx.room:room-runtime:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")      // Coroutine + Flow support
    ksp("androidx.room:room-compiler:$roomVersion")              // Code generation
}
```

> **Viva Q:** What are the three main components of Room Database?
> 1. **Entity** — defines database tables (annotated with `@Entity`)
> 2. **DAO** — defines database operations/queries (annotated with `@Dao`)
> 3. **RoomDatabase** — the database holder that provides DAOs (annotated with `@Database`)

---

## 4.2 Entities

### Basic Entity

```kotlin
@Entity(tableName = "students")
data class Student(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    
    @ColumnInfo(name = "student_name")
    val name: String,
    
    val email: String,
    
    val age: Int,
    
    @ColumnInfo(name = "enrollment_date")
    val enrollmentDate: Long = System.currentTimeMillis()
)
```

### Entity with Constraints

```kotlin
@Entity(
    tableName = "courses",
    indices = [
        Index(value = ["course_code"], unique = true)  // Unique index
    ]
)
data class Course(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    
    @ColumnInfo(name = "course_code")
    val courseCode: String,
    
    @ColumnInfo(name = "course_name")
    val courseName: String,
    
    val credits: Int,
    
    @ColumnInfo(defaultValue = "true")
    val isActive: Boolean = true
)
```

### Composite Primary Key

```kotlin
@Entity(
    tableName = "enrollments",
    primaryKeys = ["studentId", "courseId"],
    foreignKeys = [
        ForeignKey(
            entity = Student::class,
            parentColumns = ["id"],
            childColumns = ["studentId"],
            onDelete = ForeignKey.CASCADE
        ),
        ForeignKey(
            entity = Course::class,
            parentColumns = ["id"],
            childColumns = ["courseId"],
            onDelete = ForeignKey.CASCADE
        )
    ]
)
data class Enrollment(
    val studentId: Int,
    val courseId: Int,
    val grade: String? = null,
    val enrolledAt: Long = System.currentTimeMillis()
)
```

### Ignoring Fields

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val name: String,
    val email: String,
    
    @Ignore    // This field is NOT stored in the database
    val isOnline: Boolean = false
)
```

> **Viva Q:** What is the purpose of `@PrimaryKey(autoGenerate = true)`?
> It tells Room to automatically generate a unique integer ID for each new row inserted into the table. The value starts at 1 and auto-increments. When inserting, you pass `0` as the id and Room replaces it with the generated value.

---

## 4.3 Data Access Objects (DAO)

### Basic CRUD DAO

```kotlin
@Dao
interface StudentDao {
    
    // INSERT
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertStudent(student: Student): Long  // Returns row ID
    
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertAll(students: List<Student>)
    
    // UPDATE
    @Update
    suspend fun updateStudent(student: Student)
    
    // DELETE
    @Delete
    suspend fun deleteStudent(student: Student)
    
    @Query("DELETE FROM students WHERE id = :studentId")
    suspend fun deleteById(studentId: Int)
    
    @Query("DELETE FROM students")
    suspend fun deleteAll()
    
    // QUERY — returns one-time result
    @Query("SELECT * FROM students WHERE id = :id")
    suspend fun getStudentById(id: Int): Student?
    
    @Query("SELECT * FROM students ORDER BY student_name ASC")
    suspend fun getAllStudents(): List<Student>
    
    // QUERY — returns Flow (reactive, auto-updates UI)
    @Query("SELECT * FROM students ORDER BY student_name ASC")
    fun getAllStudentsFlow(): Flow<List<Student>>
    
    @Query("SELECT * FROM students WHERE student_name LIKE '%' || :query || '%'")
    fun searchStudents(query: String): Flow<List<Student>>
    
    @Query("SELECT COUNT(*) FROM students")
    fun getStudentCount(): Flow<Int>
}
```

### OnConflictStrategy Options

| Strategy | Behavior |
|----------|----------|
| `REPLACE` | Replace the existing row with new data |
| `IGNORE` | Ignore the new data if a conflict occurs |
| `ABORT` | Abort the transaction and throw an exception (default) |

### Upsert (Insert or Update)

```kotlin
@Dao
interface StudentDao {
    @Upsert  // Available in Room 2.5+
    suspend fun upsertStudent(student: Student)
    
    @Upsert
    suspend fun upsertStudents(students: List<Student>)
}
```

### Transaction

```kotlin
@Dao
interface StudentDao {
    @Transaction
    suspend fun replaceAllStudents(students: List<Student>) {
        deleteAll()
        insertAll(students)
    }
}
```

> **Viva Q:** Why do DAO methods use the `suspend` keyword?
> Database operations are I/O operations that should not run on the main thread (they would block the UI). The `suspend` keyword ensures these functions can only be called from a coroutine, which runs them on a background thread (typically `Dispatchers.IO`). Room enforces this — non-suspend query methods are only allowed if they return `Flow` or `LiveData`.

---

## 4.4 Room Database Class

### Creating the Database

```kotlin
@Database(
    entities = [Student::class, Course::class, Enrollment::class],
    version = 1,
    exportSchema = true
)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    
    abstract fun studentDao(): StudentDao
    abstract fun courseDao(): CourseDao
    abstract fun enrollmentDao(): EnrollmentDao
    
    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null
        
        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app_database"
                )
                .fallbackToDestructiveMigration()  // For development only
                .build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

### Using the Database

```kotlin
// In Activity or Application
class MyApplication : Application() {
    val database: AppDatabase by lazy {
        AppDatabase.getDatabase(this)
    }
}

// In ViewModel
class StudentViewModel(application: Application) : AndroidViewModel(application) {
    private val dao = (application as MyApplication).database.studentDao()
    
    val allStudents: StateFlow<List<Student>> = dao.getAllStudentsFlow()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = emptyList()
        )
    
    fun addStudent(name: String, email: String, age: Int) {
        viewModelScope.launch {
            dao.insertStudent(Student(name = name, email = email, age = age))
        }
    }
}
```

> **Viva Q:** What is the Singleton pattern used for in Room Database and why?
> The Singleton pattern ensures only one instance of the database exists throughout the app's lifecycle. Creating multiple database instances wastes memory and can cause data corruption due to concurrent access. The `@Volatile` annotation and `synchronized` block ensure thread-safe initialization.

---

## 4.5 Relationships

### One-to-Many (e.g., Author has many Books)

```kotlin
@Entity(tableName = "authors")
data class Author(
    @PrimaryKey(autoGenerate = true) val authorId: Int = 0,
    val name: String
)

@Entity(
    tableName = "books",
    foreignKeys = [ForeignKey(
        entity = Author::class,
        parentColumns = ["authorId"],
        childColumns = ["authorOwnerId"],
        onDelete = ForeignKey.CASCADE
    )]
)
data class Book(
    @PrimaryKey(autoGenerate = true) val bookId: Int = 0,
    val title: String,
    val authorOwnerId: Int  // Foreign key
)

// Relationship class
data class AuthorWithBooks(
    @Embedded val author: Author,
    @Relation(
        parentColumn = "authorId",
        entityColumn = "authorOwnerId"
    )
    val books: List<Book>
)

// DAO
@Dao
interface AuthorDao {
    @Transaction
    @Query("SELECT * FROM authors")
    fun getAuthorsWithBooks(): Flow<List<AuthorWithBooks>>
    
    @Transaction
    @Query("SELECT * FROM authors WHERE authorId = :id")
    suspend fun getAuthorWithBooks(id: Int): AuthorWithBooks?
}
```

### One-to-One (e.g., User has one Profile)

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey val userId: Int,
    val name: String
)

@Entity(
    tableName = "profiles",
    foreignKeys = [ForeignKey(
        entity = User::class,
        parentColumns = ["userId"],
        childColumns = ["profileUserId"]
    )]
)
data class Profile(
    @PrimaryKey val profileId: Int,
    val profileUserId: Int,
    val bio: String,
    val avatarUrl: String
)

data class UserWithProfile(
    @Embedded val user: User,
    @Relation(
        parentColumn = "userId",
        entityColumn = "profileUserId"
    )
    val profile: Profile?
)
```

### Many-to-Many (e.g., Students enrolled in Courses)

```kotlin
// Junction (cross-reference) table
@Entity(
    primaryKeys = ["studentId", "courseId"]
)
data class StudentCourseCrossRef(
    val studentId: Int,
    val courseId: Int
)

data class StudentWithCourses(
    @Embedded val student: Student,
    @Relation(
        parentColumn = "id",
        entityColumn = "id",
        associateBy = Junction(
            StudentCourseCrossRef::class,
            parentColumn = "studentId",
            entityColumn = "courseId"
        )
    )
    val courses: List<Course>
)
```

> **Viva Q:** What is the role of `@Transaction` in Room relationship queries?
> `@Transaction` ensures that the relationship query runs atomically. Without it, if the database changes between reading the parent entity and reading its related children, you could get inconsistent data. `@Transaction` guarantees all reads happen together.

---

## 4.6 Type Converters

### What are Type Converters?

Room can only store **primitive types** (Int, String, Long, Float, Boolean, ByteArray). For complex types (Date, List, Enum, custom objects), you need **Type Converters**.

```kotlin
class Converters {
    // Date ↔ Long
    @TypeConverter
    fun fromTimestamp(value: Long?): Date? {
        return value?.let { Date(it) }
    }
    
    @TypeConverter
    fun dateToTimestamp(date: Date?): Long? {
        return date?.time
    }
    
    // List<String> ↔ String (JSON)
    @TypeConverter
    fun fromStringList(value: List<String>?): String? {
        return value?.joinToString(",")
    }
    
    @TypeConverter
    fun toStringList(value: String?): List<String>? {
        return value?.split(",")?.map { it.trim() }
    }
    
    // Enum ↔ String
    @TypeConverter
    fun fromPriority(priority: Priority): String {
        return priority.name
    }
    
    @TypeConverter
    fun toPriority(value: String): Priority {
        return Priority.valueOf(value)
    }
}

// Register in Database
@Database(entities = [Task::class], version = 1)
@TypeConverters(Converters::class)   // Register converters
abstract class AppDatabase : RoomDatabase() {
    abstract fun taskDao(): TaskDao
}
```

### Using Gson for Complex Types

```kotlin
class GsonConverters {
    private val gson = Gson()
    
    @TypeConverter
    fun fromTagList(tags: List<String>): String {
        return gson.toJson(tags)
    }
    
    @TypeConverter
    fun toTagList(json: String): List<String> {
        val type = object : TypeToken<List<String>>() {}.type
        return gson.fromJson(json, type)
    }
}
```

> **Viva Q:** Why are Type Converters needed in Room?
> Room's underlying SQLite database can only store primitive types (INTEGER, TEXT, REAL, BLOB). Complex Kotlin types like `Date`, `List`, `Enum`, or custom objects cannot be stored directly. Type Converters tell Room how to convert these complex types to/from storable primitives.

---

## 4.7 Database Migration

### What is Migration?

When you change the database schema (add/remove columns or tables), you must provide a **Migration** to preserve existing user data.

### Adding a Column Migration

```kotlin
// Version 1: Original schema
@Entity(tableName = "students")
data class Student(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val email: String
)

// Version 2: Added 'phone' column
@Entity(tableName = "students")
data class Student(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val email: String,
    val phone: String = ""   // New column
)

// Migration
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE students ADD COLUMN phone TEXT NOT NULL DEFAULT ''")
    }
}

// Apply migration in database builder
Room.databaseBuilder(context, AppDatabase::class.java, "app_database")
    .addMigrations(MIGRATION_1_2)
    .build()
```

### Adding a New Table

```kotlin
val MIGRATION_2_3 = object : Migration(2, 3) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("""
            CREATE TABLE IF NOT EXISTS courses (
                id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                course_code TEXT NOT NULL,
                course_name TEXT NOT NULL,
                credits INTEGER NOT NULL DEFAULT 3
            )
        """)
    }
}

// Chain multiple migrations
Room.databaseBuilder(context, AppDatabase::class.java, "app_database")
    .addMigrations(MIGRATION_1_2, MIGRATION_2_3)
    .build()
```

### Auto Migration (Room 2.4+)

```kotlin
@Database(
    entities = [Student::class],
    version = 2,
    autoMigrations = [
        AutoMigration(from = 1, to = 2)
    ]
)
abstract class AppDatabase : RoomDatabase() {
    // Room generates migration automatically for simple changes
}
```

> **Viva Q:** What happens if you change the database version without providing a Migration?
> The app will crash with an `IllegalStateException` saying "A migration from version X to version Y is needed." If you use `fallbackToDestructiveMigration()`, Room will delete all existing data and recreate the database — acceptable in development but **unacceptable** in production where user data must be preserved.

---

## 4.8 Room with Flow

### Reactive Database Queries

Room can return `Flow` from DAO queries, enabling real-time observation:

```kotlin
@Dao
interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY updated_at DESC")
    fun getAllNotes(): Flow<List<Note>>  // Emits new list whenever data changes
    
    @Query("SELECT * FROM notes WHERE id = :id")
    fun getNoteById(id: Int): Flow<Note?>
    
    @Query("SELECT COUNT(*) FROM notes")
    fun getNoteCount(): Flow<Int>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertNote(note: Note)
    
    @Delete
    suspend fun deleteNote(note: Note)
}
```

### How It Works

```
1. Compose collects Flow → displays current data
2. User inserts a new note → DAO suspends function runs
3. Room detects table change → Room automatically re-runs the query
4. Flow emits new list → Compose recomposes with updated data
```

### ViewModel with Room Flow

```kotlin
class NoteViewModel(application: Application) : AndroidViewModel(application) {
    private val dao = AppDatabase.getDatabase(application).noteDao()
    
    val notes: StateFlow<List<Note>> = dao.getAllNotes()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = emptyList()
        )
    
    val noteCount: StateFlow<Int> = dao.getNoteCount()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = 0
        )
    
    fun addNote(title: String, content: String) {
        viewModelScope.launch {
            dao.insertNote(Note(title = title, content = content))
            // No need to manually refresh — Flow auto-emits!
        }
    }
}
```

> **Viva Q:** How does Room with Flow provide automatic UI updates?
> When a DAO method returns `Flow<T>`, Room registers an observer on the underlying SQLite table. Whenever an insert, update, or delete modifies the table, Room automatically re-executes the query and emits the new result through the Flow. The UI, which collects this Flow, automatically recomposes with the updated data.

---

## 4.9 Offline-First Application Development

### What is Offline-First?

An **offline-first** app treats the local database as the primary data source. It works fully without internet and syncs with the server when connectivity is available.

### Architecture

```
┌───────────────────────────────────────────────────┐
│                   UI (Compose)                     │
│         collectAsState() from ViewModel            │
├───────────────────────────────────────────────────┤
│                    ViewModel                       │
│        Observes Repository Flow                    │
├───────────────────────────────────────────────────┤
│                   Repository                       │
│   ┌─────────────────┐   ┌─────────────────┐       │
│   │  Local Source    │   │  Remote Source   │       │
│   │  (Room DB)       │   │  (Retrofit API)  │       │
│   │  ← SSOT →       │   │  ← Sync only →   │       │
│   └─────────────────┘   └─────────────────┘       │
└───────────────────────────────────────────────────┘
```

### Implementation

```kotlin
class ArticleRepository(
    private val api: ArticleApi,
    private val dao: ArticleDao,
    private val connectivityManager: ConnectivityManager
) {
    // Always read from local database (SSOT)
    fun getArticles(): Flow<List<Article>> = dao.getAllArticles()
    
    // Sync: fetch from network and save to local
    suspend fun syncArticles(): SyncResult {
        return try {
            if (!isOnline()) {
                return SyncResult.Offline
            }
            
            val remoteArticles = api.fetchArticles()
            dao.upsertArticles(remoteArticles)  // Update local database
            SyncResult.Success
        } catch (e: Exception) {
            SyncResult.Error(e.message ?: "Sync failed")
        }
    }
    
    // Save locally first (works offline)
    suspend fun saveArticle(article: Article) {
        dao.insertArticle(article)
        
        // Try to sync to server (fire-and-forget)
        try {
            if (isOnline()) {
                api.createArticle(article)
            }
        } catch (e: Exception) {
            // Will sync when online
        }
    }
    
    private fun isOnline(): Boolean {
        val network = connectivityManager.activeNetwork ?: return false
        val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return false
        return capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
    }
}

sealed class SyncResult {
    object Success : SyncResult()
    object Offline : SyncResult()
    data class Error(val message: String) : SyncResult()
}
```

> **Viva Q:** What are the key principles of Offline-First architecture?
> 1. **Local database is the SSOT** — UI always reads from Room, never directly from network
> 2. **Writes go to local first** — user actions are immediately saved locally
> 3. **Background sync** — data is synced with the server when connectivity is available
> 4. **Graceful degradation** — the app works fully offline with cached data
> 5. **Conflict resolution** — handle cases where local and remote data diverge

---

## 4.10 Practical Example: Room CRUD Notes App

```kotlin
package com.example.roomnotes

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

// ==================== ENTITY ====================
@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val title: String,
    val content: String,
    @ColumnInfo(name = "created_at")
    val createdAt: Long = System.currentTimeMillis(),
    @ColumnInfo(name = "is_pinned")
    val isPinned: Boolean = false
)

// ==================== DAO ====================
@Dao
interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY is_pinned DESC, created_at DESC")
    fun getAllNotes(): Flow<List<Note>>
    
    @Query("SELECT * FROM notes WHERE title LIKE '%' || :query || '%' OR content LIKE '%' || :query || '%'")
    fun searchNotes(query: String): Flow<List<Note>>
    
    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun getNoteById(id: Int): Note?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertNote(note: Note): Long
    
    @Update
    suspend fun updateNote(note: Note)
    
    @Delete
    suspend fun deleteNote(note: Note)
    
    @Query("DELETE FROM notes")
    suspend fun deleteAllNotes()
    
    @Query("SELECT COUNT(*) FROM notes")
    fun getNoteCount(): Flow<Int>
}

// ==================== DATABASE ====================
@Database(entities = [Note::class], version = 1, exportSchema = false)
abstract class NoteDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
    
    companion object {
        @Volatile
        private var INSTANCE: NoteDatabase? = null
        
        fun getDatabase(context: android.content.Context): NoteDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    NoteDatabase::class.java,
                    "note_database"
                ).build().also { INSTANCE = it }
            }
        }
    }
}

// ==================== VIEWMODEL ====================
data class NotesUiState(
    val notes: List<Note> = emptyList(),
    val searchQuery: String = "",
    val noteCount: Int = 0
)

class NoteViewModel(application: Application) : AndroidViewModel(application) {
    private val dao = NoteDatabase.getDatabase(application).noteDao()
    
    private val _searchQuery = MutableStateFlow("")
    
    val uiState: StateFlow<NotesUiState> = combine(
        _searchQuery.flatMapLatest { query ->
            if (query.isBlank()) dao.getAllNotes()
            else dao.searchNotes(query)
        },
        _searchQuery,
        dao.getNoteCount()
    ) { notes, query, count ->
        NotesUiState(notes = notes, searchQuery = query, noteCount = count)
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000),
        initialValue = NotesUiState()
    )
    
    private val _events = MutableSharedFlow<String>()
    val events: SharedFlow<String> = _events.asSharedFlow()
    
    fun onSearchQueryChange(query: String) {
        _searchQuery.value = query
    }
    
    fun addNote(title: String, content: String) {
        viewModelScope.launch {
            dao.insertNote(Note(title = title, content = content))
            _events.emit("Note added")
        }
    }
    
    fun togglePin(note: Note) {
        viewModelScope.launch {
            dao.updateNote(note.copy(isPinned = !note.isPinned))
        }
    }
    
    fun deleteNote(note: Note) {
        viewModelScope.launch {
            dao.deleteNote(note)
            _events.emit("Note deleted")
        }
    }
    
    fun updateNote(note: Note, newTitle: String, newContent: String) {
        viewModelScope.launch {
            dao.updateNote(note.copy(title = newTitle, content = newContent))
            _events.emit("Note updated")
        }
    }
}

// ==================== UI ====================
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                NotesApp()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun NotesApp(viewModel: NoteViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    val snackbarHostState = remember { SnackbarHostState() }
    var showAddDialog by remember { mutableStateOf(false) }
    var editingNote by remember { mutableStateOf<Note?>(null) }
    
    LaunchedEffect(Unit) {
        viewModel.events.collect { message ->
            snackbarHostState.showSnackbar(message)
        }
    }
    
    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TopAppBar(
                title = { Text("My Notes (${uiState.noteCount})") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { showAddDialog = true }) {
                Icon(Icons.Default.Add, contentDescription = "Add Note")
            }
        }
    ) { paddingValues ->
        Column(modifier = Modifier.padding(paddingValues)) {
            // Search bar
            OutlinedTextField(
                value = uiState.searchQuery,
                onValueChange = viewModel::onSearchQueryChange,
                label = { Text("Search notes...") },
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp, vertical = 8.dp),
                leadingIcon = { Icon(Icons.Default.Search, contentDescription = null) },
                singleLine = true
            )
            
            // Notes list
            LazyColumn(
                contentPadding = PaddingValues(16.dp),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                items(uiState.notes, key = { it.id }) { note ->
                    NoteCard(
                        note = note,
                        onPin = { viewModel.togglePin(note) },
                        onDelete = { viewModel.deleteNote(note) },
                        onEdit = { editingNote = note }
                    )
                }
            }
        }
    }
    
    // Add Note Dialog
    if (showAddDialog) {
        NoteDialog(
            title = "Add Note",
            onDismiss = { showAddDialog = false },
            onConfirm = { title, content ->
                viewModel.addNote(title, content)
                showAddDialog = false
            }
        )
    }
    
    // Edit Note Dialog
    editingNote?.let { note ->
        NoteDialog(
            title = "Edit Note",
            initialTitle = note.title,
            initialContent = note.content,
            onDismiss = { editingNote = null },
            onConfirm = { title, content ->
                viewModel.updateNote(note, title, content)
                editingNote = null
            }
        )
    }
}

@Composable
fun NoteCard(note: Note, onPin: () -> Unit, onDelete: () -> Unit, onEdit: () -> Unit) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(
            containerColor = if (note.isPinned)
                MaterialTheme.colorScheme.primaryContainer
            else
                MaterialTheme.colorScheme.surfaceVariant
        )
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                if (note.isPinned) {
                    Icon(
                        Icons.Default.Star,
                        contentDescription = "Pinned",
                        modifier = Modifier.size(16.dp),
                        tint = MaterialTheme.colorScheme.primary
                    )
                    Spacer(modifier = Modifier.width(4.dp))
                }
                Text(
                    note.title,
                    style = MaterialTheme.typography.titleMedium,
                    modifier = Modifier.weight(1f)
                )
                IconButton(onClick = onPin) {
                    Icon(
                        if (note.isPinned) Icons.Default.Star else Icons.Default.StarBorder,
                        contentDescription = "Toggle Pin"
                    )
                }
                IconButton(onClick = onEdit) {
                    Icon(Icons.Default.Edit, contentDescription = "Edit")
                }
                IconButton(onClick = onDelete) {
                    Icon(Icons.Default.Delete, contentDescription = "Delete")
                }
            }
            if (note.content.isNotBlank()) {
                Spacer(modifier = Modifier.height(4.dp))
                Text(
                    note.content,
                    style = MaterialTheme.typography.bodyMedium,
                    maxLines = 3
                )
            }
        }
    }
}

@Composable
fun NoteDialog(
    title: String,
    initialTitle: String = "",
    initialContent: String = "",
    onDismiss: () -> Unit,
    onConfirm: (String, String) -> Unit
) {
    var noteTitle by remember { mutableStateOf(initialTitle) }
    var noteContent by remember { mutableStateOf(initialContent) }
    
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text(title) },
        text = {
            Column {
                OutlinedTextField(
                    value = noteTitle,
                    onValueChange = { noteTitle = it },
                    label = { Text("Title") },
                    modifier = Modifier.fillMaxWidth()
                )
                Spacer(modifier = Modifier.height(8.dp))
                OutlinedTextField(
                    value = noteContent,
                    onValueChange = { noteContent = it },
                    label = { Text("Content") },
                    modifier = Modifier.fillMaxWidth(),
                    minLines = 3
                )
            }
        },
        confirmButton = {
            Button(
                onClick = { onConfirm(noteTitle, noteContent) },
                enabled = noteTitle.isNotBlank()
            ) { Text("Save") }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) { Text("Cancel") }
        }
    )
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Room Architecture | Entity (table) + DAO (queries) + Database (holder); compile-time SQL verification |
| Entity | `@Entity` data class; `@PrimaryKey`, `@ColumnInfo`, `@Ignore`; foreign keys for relationships |
| DAO | `@Dao` interface; `@Insert`, `@Update`, `@Delete`, `@Query`; use `suspend` for one-shot, `Flow` for reactive |
| Database Class | `@Database` abstract class; singleton pattern; holds DAO references |
| Relationships | `@Embedded` + `@Relation`; One-to-One, One-to-Many, Many-to-Many with junction tables; always use `@Transaction` |
| Type Converters | Convert complex types (Date, List, Enum) to primitives for SQLite storage |
| Migration | `Migration(fromVersion, toVersion)` with SQL statements; preserves user data during schema changes |
| Room + Flow | DAO returns `Flow<T>` → automatic UI updates when data changes; no manual refresh needed |
| Offline-First | Local DB is SSOT; writes go to local first; background sync with server; app works without internet |
