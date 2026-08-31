# Unit 1: Advanced Jetpack Compose UI Development

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Material 3 (Material You)** | Google's latest design system that supports dynamic color, updated components, and adaptive design for Android apps. |
| **Bottom Sheet** | A surface that slides up from the bottom of the screen to reveal additional content or actions without navigating away. |
| **Dialog** | A modal window that appears on top of the current screen to communicate information or request user input. |
| **AlertDialog** | A specific type of dialog that presents a title, message, and action buttons (confirm/dismiss) for user decisions. |
| **LaunchedEffect** | A Compose side-effect API that launches a coroutine when its key changes; used for one-time or key-driven async operations inside composables. |
| **DisposableEffect** | A side-effect API that provides a cleanup mechanism (onDispose) when the composable leaves the composition or the key changes. |
| **SideEffect** | A side-effect API that runs on every successful recomposition; used to publish Compose state to non-Compose code. |
| **Compose Animation API** | A set of APIs (animateColorAsState, AnimatedVisibility, Crossfade, etc.) that enable declarative animations in Jetpack Compose. |
| **Composable Design Pattern** | Reusable patterns for structuring composable functions (Slot APIs, Modifier chains, State hoisting) to build maintainable UI. |
| **UI Performance Optimization** | Techniques like `remember`, `derivedStateOf`, stable keys in LazyColumn, and avoiding unnecessary recompositions to make Compose UI fast. |
| **Responsive UI** | UI that adapts its layout to different screen sizes and orientations using WindowSizeClass, adaptive layouts, and responsive design patterns. |
| **Recomposition** | The process by which Compose re-executes composable functions when their input state changes, updating only the affected parts of the UI. |
| **Slot API** | A Compose design pattern where a composable accepts other composables as parameters (lambdas), enabling flexible content injection. |

---

## 1.1 Material 3 Components

### What is Material 3?

**Material 3** (also called **Material You**) is the latest version of Google's Material Design system. It introduces:

- **Dynamic Color** — colors derived from the user's wallpaper
- **Updated Typography** — a refined type scale
- **New Components** — redesigned buttons, cards, navigation, and more
- **Adaptive Design** — responsive to different screen sizes

### Setting Up Material 3

Add the Material 3 dependency in `build.gradle.kts`:

```kotlin
dependencies {
    implementation("androidx.compose.material3:material3:1.2.1")
}
```

### MaterialTheme

Every Material 3 app wraps its content in `MaterialTheme`:

```kotlin
@Composable
fun MyApp() {
    MaterialTheme(
        colorScheme = dynamicLightColorScheme(LocalContext.current),
        typography = Typography,
        shapes = Shapes
    ) {
        // App content here
        Surface(
            modifier = Modifier.fillMaxSize(),
            color = MaterialTheme.colorScheme.background
        ) {
            MainScreen()
        }
    }
}
```

> **Viva Q:** What is the difference between Material 2 and Material 3?
> Material 3 introduces dynamic color theming, updated component designs, a new typography scale, and better adaptive/responsive design support. Material 2 uses a fixed color palette whereas Material 3 can derive colors from the user's wallpaper.

### TopAppBar

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MyTopAppBar() {
    TopAppBar(
        title = { Text("My App") },
        navigationIcon = {
            IconButton(onClick = { /* Handle back */ }) {
                Icon(Icons.Default.ArrowBack, contentDescription = "Back")
            }
        },
        actions = {
            IconButton(onClick = { /* Handle search */ }) {
                Icon(Icons.Default.Search, contentDescription = "Search")
            }
        },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = MaterialTheme.colorScheme.primaryContainer,
            titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer
        )
    )
}
```

### NavigationBar (Bottom Navigation)

```kotlin
@Composable
fun MyNavigationBar(selectedItem: Int, onItemSelected: (Int) -> Unit) {
    NavigationBar(
        containerColor = MaterialTheme.colorScheme.surfaceContainer
    ) {
        NavigationBarItem(
            icon = { Icon(Icons.Default.Home, contentDescription = "Home") },
            label = { Text("Home") },
            selected = selectedItem == 0,
            onClick = { onItemSelected(0) }
        )
        NavigationBarItem(
            icon = { Icon(Icons.Default.Favorite, contentDescription = "Favorites") },
            label = { Text("Favorites") },
            selected = selectedItem == 1,
            onClick = { onItemSelected(1) }
        )
        NavigationBarItem(
            icon = { Icon(Icons.Default.Settings, contentDescription = "Settings") },
            label = { Text("Settings") },
            selected = selectedItem == 2,
            onClick = { onItemSelected(2) }
        )
    }
}
```

### FloatingActionButton (FAB)

```kotlin
@Composable
fun MyFAB() {
    FloatingActionButton(
        onClick = { /* Handle click */ },
        containerColor = MaterialTheme.colorScheme.primaryContainer,
        contentColor = MaterialTheme.colorScheme.onPrimaryContainer
    ) {
        Icon(Icons.Default.Add, contentDescription = "Add")
    }
}
```

### Cards

```kotlin
@Composable
fun MyCard() {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surfaceVariant
        )
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(
                text = "Card Title",
                style = MaterialTheme.typography.headlineSmall
            )
            Spacer(modifier = Modifier.height(8.dp))
            Text(
                text = "This is the card description with Material 3 styling.",
                style = MaterialTheme.typography.bodyMedium
            )
        }
    }
}
```

### Chips (AssistChip, FilterChip, InputChip, SuggestionChip)

```kotlin
@Composable
fun ChipExamples() {
    // Filter Chip
    var selected by remember { mutableStateOf(false) }
    
    FilterChip(
        selected = selected,
        onClick = { selected = !selected },
        label = { Text("Filter") },
        leadingIcon = if (selected) {
            { Icon(Icons.Default.Check, contentDescription = "Selected") }
        } else null
    )
    
    // Assist Chip
    AssistChip(
        onClick = { /* action */ },
        label = { Text("Assist") },
        leadingIcon = {
            Icon(Icons.Default.Star, contentDescription = null)
        }
    )
}
```

> **Viva Q:** Name four types of Chips in Material 3 and their use cases.
> 1. **AssistChip** — helps the user complete an action (e.g., "Open Maps")
> 2. **FilterChip** — filters content (e.g., selecting categories)
> 3. **InputChip** — represents user input (e.g., tags in a text field)
> 4. **SuggestionChip** — provides suggestions (e.g., quick replies)

---

## 1.2 Bottom Sheets

### What is a Bottom Sheet?

A **Bottom Sheet** is a surface that slides up from the bottom edge of the screen. It can show additional content without navigating to a new screen. There are two types:

1. **Modal Bottom Sheet** — blocks interaction with the rest of the screen
2. **Standard Bottom Sheet** — coexists with screen content (Scaffold-based)

### ModalBottomSheet

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun BottomSheetExample() {
    var showBottomSheet by remember { mutableStateOf(false) }
    val sheetState = rememberModalBottomSheetState()
    
    Scaffold(
        floatingActionButton = {
            FloatingActionButton(onClick = { showBottomSheet = true }) {
                Icon(Icons.Default.Add, contentDescription = "Show Sheet")
            }
        }
    ) { paddingValues ->
        // Main screen content
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues),
            contentAlignment = Alignment.Center
        ) {
            Text("Main Content")
        }
        
        // Modal Bottom Sheet
        if (showBottomSheet) {
            ModalBottomSheet(
                onDismissRequest = { showBottomSheet = false },
                sheetState = sheetState,
                containerColor = MaterialTheme.colorScheme.surface
            ) {
                Column(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(16.dp)
                ) {
                    Text(
                        "Bottom Sheet Title",
                        style = MaterialTheme.typography.headlineSmall
                    )
                    Spacer(modifier = Modifier.height(16.dp))
                    Text("This is the content of the modal bottom sheet.")
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(
                        onClick = { showBottomSheet = false },
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Text("Close")
                    }
                    Spacer(modifier = Modifier.height(32.dp))
                }
            }
        }
    }
}
```

> **Viva Q:** What is the difference between a Modal Bottom Sheet and a Standard Bottom Sheet?
> A **Modal Bottom Sheet** overlays the screen and blocks interaction with the content behind it (requires dismissal). A **Standard Bottom Sheet** coexists with the main content and can be interacted with alongside it.

---

## 1.3 Dialogs and Alert Dialogs

### AlertDialog

`AlertDialog` is used for simple user confirmations (yes/no, OK/cancel):

```kotlin
@Composable
fun AlertDialogExample() {
    var showDialog by remember { mutableStateOf(false) }
    
    Button(onClick = { showDialog = true }) {
        Text("Show Dialog")
    }
    
    if (showDialog) {
        AlertDialog(
            onDismissRequest = { showDialog = false },
            icon = {
                Icon(Icons.Default.Warning, contentDescription = "Warning")
            },
            title = {
                Text("Confirm Delete")
            },
            text = {
                Text("Are you sure you want to delete this item? This action cannot be undone.")
            },
            confirmButton = {
                TextButton(onClick = {
                    // Perform delete action
                    showDialog = false
                }) {
                    Text("Delete")
                }
            },
            dismissButton = {
                TextButton(onClick = { showDialog = false }) {
                    Text("Cancel")
                }
            }
        )
    }
}
```

### Custom Dialog

For more complex dialogs, use `Dialog` composable:

```kotlin
@Composable
fun CustomDialogExample() {
    var showDialog by remember { mutableStateOf(false) }
    var name by remember { mutableStateOf("") }
    
    Button(onClick = { showDialog = true }) {
        Text("Show Custom Dialog")
    }
    
    if (showDialog) {
        Dialog(onDismissRequest = { showDialog = false }) {
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                shape = RoundedCornerShape(16.dp)
            ) {
                Column(
                    modifier = Modifier.padding(24.dp),
                    horizontalAlignment = Alignment.CenterHorizontally
                ) {
                    Text(
                        "Enter Your Name",
                        style = MaterialTheme.typography.headlineSmall
                    )
                    Spacer(modifier = Modifier.height(16.dp))
                    OutlinedTextField(
                        value = name,
                        onValueChange = { name = it },
                        label = { Text("Name") },
                        modifier = Modifier.fillMaxWidth()
                    )
                    Spacer(modifier = Modifier.height(24.dp))
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceEvenly
                    ) {
                        TextButton(onClick = { showDialog = false }) {
                            Text("Cancel")
                        }
                        Button(onClick = {
                            // Use the name value
                            showDialog = false
                        }) {
                            Text("Submit")
                        }
                    }
                }
            }
        }
    }
}
```

> **Viva Q:** What is the difference between AlertDialog and Dialog in Compose?
> `AlertDialog` is a pre-structured dialog with built-in title, text, and button slots — ideal for simple confirmations. `Dialog` is a lower-level composable that gives you full control over the dialog's content and layout — ideal for custom UIs like forms.

---

## 1.4 Side Effects: LaunchedEffect, DisposableEffect, SideEffect

### What are Side Effects?

A **side effect** in Compose is any operation that happens outside the scope of a composable function — such as making a network call, registering a listener, or writing to a database. Compose provides special APIs to safely manage side effects.

### LaunchedEffect

`LaunchedEffect` launches a coroutine that is **scoped to the composable's lifecycle**. It re-launches when its **key** changes.

```kotlin
@Composable
fun LaunchedEffectExample(userId: String) {
    var userData by remember { mutableStateOf<User?>(null) }
    var isLoading by remember { mutableStateOf(true) }
    
    // Runs when userId changes
    LaunchedEffect(userId) {
        isLoading = true
        userData = fetchUserFromApi(userId)  // suspend function
        isLoading = false
    }
    
    if (isLoading) {
        CircularProgressIndicator()
    } else {
        userData?.let { user ->
            Text("Welcome, ${user.name}")
        }
    }
}
```

**Key Rules:**
- Runs when the composable enters the composition
- Re-launches when the key parameter changes
- Cancels automatically when the composable leaves the composition
- Uses `Unit` as key for one-time effects: `LaunchedEffect(Unit) { ... }`

### DisposableEffect

`DisposableEffect` is used when you need **cleanup** — like unregistering a listener or releasing a resource.

```kotlin
@Composable
fun DisposableEffectExample(lifecycleOwner: LifecycleOwner) {
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_RESUME -> {
                    Log.d("Lifecycle", "App is in foreground")
                }
                Lifecycle.Event.ON_PAUSE -> {
                    Log.d("Lifecycle", "App is in background")
                }
                else -> {}
            }
        }
        
        lifecycleOwner.lifecycle.addObserver(observer)
        
        // Cleanup when leaving composition or key changes
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

**Key Rules:**
- Must have an `onDispose` block
- `onDispose` runs when the composable leaves composition or the key changes
- Use for resource management (listeners, callbacks, sensors)

### SideEffect

`SideEffect` runs on **every successful recomposition**. It is used to publish Compose state to non-Compose code.

```kotlin
@Composable
fun SideEffectExample(analyticsService: AnalyticsService) {
    val userName by remember { mutableStateOf("John") }
    
    // Runs after every successful recomposition
    SideEffect {
        analyticsService.setUserProperty("username", userName)
    }
    
    Text("Hello, $userName")
}
```

**Key Rules:**
- No key parameter — runs on every recomposition
- No cleanup mechanism
- Use to synchronize Compose state with external systems (analytics, logging)

> **Viva Q:** When would you use LaunchedEffect vs DisposableEffect vs SideEffect?
> - **LaunchedEffect**: For async operations (API calls, delays) that depend on a key. Runs once or when key changes. Has automatic cancellation.
> - **DisposableEffect**: When you need explicit cleanup (unregister listeners, release resources). Must include `onDispose`.
> - **SideEffect**: To sync Compose state to non-Compose systems on every recomposition. No key, no cleanup.

### Comparison Table

| Feature | LaunchedEffect | DisposableEffect | SideEffect |
|---------|---------------|-----------------|------------|
| Has key parameter | ✅ Yes | ✅ Yes | ❌ No |
| Runs coroutine | ✅ Yes | ❌ No | ❌ No |
| Cleanup (onDispose) | ❌ No (auto-cancel) | ✅ Yes | ❌ No |
| When it runs | On enter + key change | On enter + key change | Every recomposition |
| Use case | Async tasks | Listeners/resources | Sync state to external |

---

## 1.5 Compose Animation APIs

### animateXxxAsState (Value-based Animations)

These animate a **single value** smoothly when its target changes:

```kotlin
@Composable
fun AnimateColorExample() {
    var isSelected by remember { mutableStateOf(false) }
    
    // Animate color change
    val backgroundColor by animateColorAsState(
        targetValue = if (isSelected) Color.Green else Color.Red,
        animationSpec = tween(durationMillis = 500),
        label = "color"
    )
    
    // Animate size change
    val size by animateDpAsState(
        targetValue = if (isSelected) 200.dp else 100.dp,
        animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy),
        label = "size"
    )
    
    Box(
        modifier = Modifier
            .size(size)
            .background(backgroundColor, RoundedCornerShape(16.dp))
            .clickable { isSelected = !isSelected },
        contentAlignment = Alignment.Center
    ) {
        Text(
            text = if (isSelected) "Selected" else "Tap Me",
            color = Color.White
        )
    }
}
```

### AnimatedVisibility

Controls the **appearance and disappearance** of content with enter/exit transitions:

```kotlin
@Composable
fun AnimatedVisibilityExample() {
    var isVisible by remember { mutableStateOf(false) }
    
    Column(
        modifier = Modifier.padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Button(onClick = { isVisible = !isVisible }) {
            Text(if (isVisible) "Hide" else "Show")
        }
        
        Spacer(modifier = Modifier.height(16.dp))
        
        AnimatedVisibility(
            visible = isVisible,
            enter = fadeIn(animationSpec = tween(500)) +
                    slideInVertically(initialOffsetY = { -it }),
            exit = fadeOut(animationSpec = tween(500)) +
                   slideOutVertically(targetOffsetY = { -it })
        ) {
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                elevation = CardDefaults.cardElevation(8.dp)
            ) {
                Text(
                    "I appear and disappear with animation!",
                    modifier = Modifier.padding(24.dp),
                    style = MaterialTheme.typography.bodyLarge
                )
            }
        }
    }
}
```

### Crossfade

Smoothly transitions between different content using a **crossfade animation**:

```kotlin
@Composable
fun CrossfadeExample() {
    var currentPage by remember { mutableStateOf("Home") }
    
    Column {
        Row(horizontalArrangement = Arrangement.SpaceEvenly) {
            Button(onClick = { currentPage = "Home" }) { Text("Home") }
            Button(onClick = { currentPage = "Profile" }) { Text("Profile") }
            Button(onClick = { currentPage = "Settings" }) { Text("Settings") }
        }
        
        Crossfade(
            targetState = currentPage,
            animationSpec = tween(500),
            label = "page_crossfade"
        ) { page ->
            when (page) {
                "Home" -> Text("🏠 Home Page", style = MaterialTheme.typography.headlineLarge)
                "Profile" -> Text("👤 Profile Page", style = MaterialTheme.typography.headlineLarge)
                "Settings" -> Text("⚙️ Settings Page", style = MaterialTheme.typography.headlineLarge)
            }
        }
    }
}
```

### AnimatedContent

Animates between different **content** based on a state change (more powerful than Crossfade):

```kotlin
@Composable
fun AnimatedContentExample() {
    var count by remember { mutableIntStateOf(0) }
    
    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        AnimatedContent(
            targetState = count,
            transitionSpec = {
                if (targetState > initialState) {
                    // Counting up: slide up + fade in
                    slideInVertically { it } + fadeIn() togetherWith
                    slideOutVertically { -it } + fadeOut()
                } else {
                    // Counting down: slide down + fade in
                    slideInVertically { -it } + fadeIn() togetherWith
                    slideOutVertically { it } + fadeOut()
                }
            },
            label = "counter"
        ) { targetCount ->
            Text(
                text = "$targetCount",
                style = MaterialTheme.typography.displayLarge
            )
        }
        
        Row {
            Button(onClick = { count-- }) { Text("-") }
            Spacer(modifier = Modifier.width(16.dp))
            Button(onClick = { count++ }) { Text("+") }
        }
    }
}
```

> **Viva Q:** What is the difference between Crossfade and AnimatedContent?
> `Crossfade` only supports fade transitions between content. `AnimatedContent` supports fully customizable transitions (slide, fade, scale, etc.) and lets you define different transitions based on the state direction (e.g., slide up when increasing, slide down when decreasing).

---

## 1.6 Custom Composable Design Patterns

### Slot API Pattern

The **Slot API** pattern lets composables accept other composables as parameters:

```kotlin
@Composable
fun CustomCard(
    title: @Composable () -> Unit,           // Slot for title
    content: @Composable () -> Unit,          // Slot for content
    actions: @Composable RowScope.() -> Unit, // Slot for action buttons
    modifier: Modifier = Modifier
) {
    Card(modifier = modifier.fillMaxWidth()) {
        Column(modifier = Modifier.padding(16.dp)) {
            // Title slot
            ProvideTextStyle(MaterialTheme.typography.headlineSmall) {
                title()
            }
            Spacer(modifier = Modifier.height(8.dp))
            // Content slot
            ProvideTextStyle(MaterialTheme.typography.bodyMedium) {
                content()
            }
            Spacer(modifier = Modifier.height(16.dp))
            // Actions slot
            Row(
                modifier = Modifier.fillMaxWidth(),
                horizontalArrangement = Arrangement.End,
                content = actions
            )
        }
    }
}

// Usage
@Composable
fun SlotApiUsage() {
    CustomCard(
        title = { Text("My Custom Card") },
        content = { Text("This card uses the Slot API pattern for flexibility.") },
        actions = {
            TextButton(onClick = { }) { Text("Cancel") }
            Button(onClick = { }) { Text("OK") }
        }
    )
}
```

### Modifier Chain Pattern

Always make composables accept a `Modifier` parameter for external customization:

```kotlin
@Composable
fun CustomButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,   // Always accept modifier
    enabled: Boolean = true
) {
    Button(
        onClick = onClick,
        modifier = modifier           // Apply modifier first
            .height(48.dp),
        enabled = enabled
    ) {
        Text(text)
    }
}
```

### State Hoisting Pattern

Lift state up to the caller for testability and reusability:

```kotlin
// Stateless (hoisted) composable — preferred
@Composable
fun CounterDisplay(
    count: Int,
    onIncrement: () -> Unit,
    onDecrement: () -> Unit,
    modifier: Modifier = Modifier
) {
    Row(
        modifier = modifier,
        verticalAlignment = Alignment.CenterVertically
    ) {
        IconButton(onClick = onDecrement) {
            Icon(Icons.Default.Remove, contentDescription = "Decrement")
        }
        Text("$count", style = MaterialTheme.typography.headlineMedium)
        IconButton(onClick = onIncrement) {
            Icon(Icons.Default.Add, contentDescription = "Increment")
        }
    }
}

// Stateful wrapper
@Composable
fun CounterScreen() {
    var count by remember { mutableIntStateOf(0) }
    CounterDisplay(
        count = count,
        onIncrement = { count++ },
        onDecrement = { count-- }
    )
}
```

> **Viva Q:** What is State Hoisting in Jetpack Compose?
> State Hoisting is a pattern where you move state from a composable to its caller, making the composable **stateless**. The composable receives the current state value and event callbacks as parameters. This improves testability, reusability, and follows the unidirectional data flow principle.

---

## 1.7 UI Performance Optimization

### remember

`remember` caches a value across recompositions:

```kotlin
@Composable
fun ExpensiveCalculation(items: List<Int>) {
    // ❌ Bad: recalculates every recomposition
    val total = items.sum()
    
    // ✅ Good: only recalculates when 'items' changes
    val total = remember(items) { items.sum() }
    
    Text("Total: $total")
}
```

### derivedStateOf

Use `derivedStateOf` when the derived state should only update when the **result** changes:

```kotlin
@Composable
fun SearchList(items: List<String>) {
    var query by remember { mutableStateOf("") }
    
    // Only recomposes when the filtered list actually changes
    val filteredItems by remember(items) {
        derivedStateOf {
            items.filter { it.contains(query, ignoreCase = true) }
        }
    }
    
    OutlinedTextField(
        value = query,
        onValueChange = { query = it },
        label = { Text("Search") }
    )
    
    LazyColumn {
        items(filteredItems) { item ->
            Text(item, modifier = Modifier.padding(8.dp))
        }
    }
}
```

### LazyColumn with Stable Keys

Always provide stable keys to `LazyColumn` items for efficient recomposition:

```kotlin
@Composable
fun EfficientList(users: List<User>) {
    LazyColumn {
        items(
            items = users,
            key = { user -> user.id }  // Stable unique key
        ) { user ->
            UserItem(user = user)
        }
    }
}
```

### Avoid Unnecessary Recompositions

```kotlin
// ❌ Bad: Lambda is recreated every recomposition
@Composable
fun BadExample(viewModel: MyViewModel) {
    Button(onClick = { viewModel.doSomething() }) {
        Text("Click")
    }
}

// ✅ Good: Lambda is remembered
@Composable
fun GoodExample(viewModel: MyViewModel) {
    val onClick = remember { { viewModel.doSomething() } }
    Button(onClick = onClick) {
        Text("Click")
    }
}
```

> **Viva Q:** What is the purpose of `derivedStateOf` and when should you use it?
> `derivedStateOf` creates a state object whose value is derived from other state objects. It only triggers recomposition when the **derived result** changes, not every time the source state changes. Use it when you have frequently changing state but the derived value changes less often (e.g., "show scroll-to-top button when scrolled past item 10").

---

## 1.8 Responsive UI Development

### WindowSizeClass

Material 3 provides `WindowSizeClass` to categorize screen sizes:

```kotlin
// In your Activity
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val windowSizeClass = calculateWindowSizeClass(this)
            MyApp(windowSizeClass)
        }
    }
}

@Composable
fun MyApp(windowSizeClass: WindowSizeClass) {
    when (windowSizeClass.widthSizeClass) {
        WindowWidthSizeClass.Compact -> {
            // Phone layout — single pane
            PhoneLayout()
        }
        WindowWidthSizeClass.Medium -> {
            // Tablet layout — navigation rail
            TabletLayout()
        }
        WindowWidthSizeClass.Expanded -> {
            // Desktop/large tablet — two pane
            DesktopLayout()
        }
    }
}
```

### Adaptive Layouts with BoxWithConstraints

```kotlin
@Composable
fun AdaptiveLayout() {
    BoxWithConstraints {
        if (maxWidth < 600.dp) {
            // Narrow screen: stack vertically
            Column {
                ContentPanel(modifier = Modifier.fillMaxWidth())
                DetailPanel(modifier = Modifier.fillMaxWidth())
            }
        } else {
            // Wide screen: side by side
            Row {
                ContentPanel(modifier = Modifier.weight(1f))
                DetailPanel(modifier = Modifier.weight(1f))
            }
        }
    }
}
```

> **Viva Q:** What is WindowSizeClass and why is it used?
> `WindowSizeClass` is a Material 3 API that categorizes screen widths into Compact, Medium, and Expanded. It helps developers create responsive layouts that adapt to phones, tablets, and desktops without hardcoding pixel breakpoints.

---

## 1.9 Practical Example: Material 3 App with Animations

A complete app demonstrating Material 3 components, bottom sheets, dialogs, side effects, and animations:

```kotlin
package com.example.material3demo

import android.os.Bundle
import android.util.Log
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
        setContent {
            MaterialTheme {
                Material3DemoApp()
            }
        }
    }
}

data class Task(val id: Int, val title: String, val isDone: Boolean)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Material3DemoApp() {
    // State
    var tasks by remember {
        mutableStateOf(
            listOf(
                Task(1, "Learn Material 3", false),
                Task(2, "Master Animations", false),
                Task(3, "Build Amazing UI", false)
            )
        )
    }
    var showBottomSheet by remember { mutableStateOf(false) }
    var showDialog by remember { mutableStateOf(false) }
    var newTaskTitle by remember { mutableStateOf("") }
    var selectedTab by remember { mutableIntStateOf(0) }
    var taskToDelete by remember { mutableStateOf<Task?>(null) }

    // Side Effect: Log task count on every recomposition
    SideEffect {
        Log.d("Material3Demo", "Current task count: ${tasks.size}")
    }

    // LaunchedEffect: Show snackbar when all tasks are done
    val snackbarHostState = remember { SnackbarHostState() }
    val allDone = tasks.all { it.isDone } && tasks.isNotEmpty()
    LaunchedEffect(allDone) {
        if (allDone) {
            snackbarHostState.showSnackbar("🎉 All tasks completed!")
        }
    }

    Scaffold(
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TopAppBar(
                title = { Text("Task Manager") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        bottomBar = {
            NavigationBar {
                NavigationBarItem(
                    icon = { Icon(Icons.Default.List, contentDescription = "Tasks") },
                    label = { Text("Tasks") },
                    selected = selectedTab == 0,
                    onClick = { selectedTab = 0 }
                )
                NavigationBarItem(
                    icon = { Icon(Icons.Default.Info, contentDescription = "About") },
                    label = { Text("About") },
                    selected = selectedTab == 1,
                    onClick = { selectedTab = 1 }
                )
            }
        },
        floatingActionButton = {
            AnimatedVisibility(
                visible = selectedTab == 0,
                enter = scaleIn(),
                exit = scaleOut()
            ) {
                FloatingActionButton(onClick = { showBottomSheet = true }) {
                    Icon(Icons.Default.Add, contentDescription = "Add Task")
                }
            }
        }
    ) { paddingValues ->
        // Animated content switching between tabs
        Crossfade(
            targetState = selectedTab,
            label = "tab_content",
            modifier = Modifier.padding(paddingValues)
        ) { tab ->
            when (tab) {
                0 -> TaskListScreen(
                    tasks = tasks,
                    onToggle = { task ->
                        tasks = tasks.map {
                            if (it.id == task.id) it.copy(isDone = !it.isDone) else it
                        }
                    },
                    onDelete = { task ->
                        taskToDelete = task
                        showDialog = true
                    }
                )
                1 -> AboutScreen()
            }
        }
    }

    // Bottom Sheet for adding tasks
    if (showBottomSheet) {
        ModalBottomSheet(
            onDismissRequest = { showBottomSheet = false }
        ) {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(24.dp)
            ) {
                Text(
                    "Add New Task",
                    style = MaterialTheme.typography.headlineSmall
                )
                Spacer(modifier = Modifier.height(16.dp))
                OutlinedTextField(
                    value = newTaskTitle,
                    onValueChange = { newTaskTitle = it },
                    label = { Text("Task title") },
                    modifier = Modifier.fillMaxWidth()
                )
                Spacer(modifier = Modifier.height(16.dp))
                Button(
                    onClick = {
                        if (newTaskTitle.isNotBlank()) {
                            val newId = (tasks.maxOfOrNull { it.id } ?: 0) + 1
                            tasks = tasks + Task(newId, newTaskTitle, false)
                            newTaskTitle = ""
                            showBottomSheet = false
                        }
                    },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("Add Task")
                }
                Spacer(modifier = Modifier.height(32.dp))
            }
        }
    }

    // Alert Dialog for delete confirmation
    if (showDialog && taskToDelete != null) {
        AlertDialog(
            onDismissRequest = { showDialog = false },
            icon = { Icon(Icons.Default.Delete, contentDescription = null) },
            title = { Text("Delete Task") },
            text = { Text("Delete \"${taskToDelete!!.title}\"?") },
            confirmButton = {
                TextButton(onClick = {
                    tasks = tasks.filter { it.id != taskToDelete!!.id }
                    showDialog = false
                    taskToDelete = null
                }) { Text("Delete") }
            },
            dismissButton = {
                TextButton(onClick = {
                    showDialog = false
                    taskToDelete = null
                }) { Text("Cancel") }
            }
        )
    }
}

@Composable
fun TaskListScreen(
    tasks: List<Task>,
    onToggle: (Task) -> Unit,
    onDelete: (Task) -> Unit
) {
    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(items = tasks, key = { it.id }) { task ->
            AnimatedVisibility(
                visible = true,
                enter = fadeIn() + slideInHorizontally()
            ) {
                TaskCard(task = task, onToggle = onToggle, onDelete = onDelete)
            }
        }
    }
}

@Composable
fun TaskCard(task: Task, onToggle: (Task) -> Unit, onDelete: (Task) -> Unit) {
    val cardColor by animateColorAsState(
        targetValue = if (task.isDone)
            MaterialTheme.colorScheme.primaryContainer
        else
            MaterialTheme.colorScheme.surfaceVariant,
        label = "card_color"
    )

    Card(
        modifier = Modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(containerColor = cardColor)
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Checkbox(
                checked = task.isDone,
                onCheckedChange = { onToggle(task) }
            )
            Spacer(modifier = Modifier.width(12.dp))
            Text(
                text = task.title,
                style = MaterialTheme.typography.bodyLarge,
                modifier = Modifier.weight(1f)
            )
            IconButton(onClick = { onDelete(task) }) {
                Icon(Icons.Default.Delete, contentDescription = "Delete")
            }
        }
    }
}

@Composable
fun AboutScreen() {
    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        Card(modifier = Modifier.padding(24.dp)) {
            Column(
                modifier = Modifier.padding(24.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text("Task Manager", style = MaterialTheme.typography.headlineMedium)
                Spacer(modifier = Modifier.height(8.dp))
                Text("Built with Material 3 & Jetpack Compose")
                Text("Version 1.0.0")
            }
        }
    }
}
```

---

## Summary

| Topic | Key Takeaway |
|-------|-------------|
| Material 3 | Use `MaterialTheme`, dynamic colors, and M3 components (TopAppBar, NavigationBar, Card, Chip, FAB) |
| Bottom Sheets | `ModalBottomSheet` for overlay content; manage visibility with boolean state |
| Dialogs | `AlertDialog` for confirmations; `Dialog` for custom layouts |
| LaunchedEffect | Coroutine-based side effect; re-runs on key change; auto-cancels |
| DisposableEffect | Side effect with cleanup (`onDispose`); for listeners/resources |
| SideEffect | Runs every recomposition; syncs Compose to external systems |
| Animations | `animateXxxAsState`, `AnimatedVisibility`, `Crossfade`, `AnimatedContent` |
| Design Patterns | Slot API, Modifier chain, State hoisting |
| Performance | `remember`, `derivedStateOf`, stable keys in LazyColumn |
| Responsive UI | `WindowSizeClass`, `BoxWithConstraints` for adaptive layouts |
