# Unit 5: Location-Based Android Applications

## Key Definitions (Must Know for Viva)

| Term | Definition |
|------|------------|
| **Runtime Permission** | A permission that must be requested from the user at runtime (Android 6.0+), not just declared in the manifest. Location permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) are runtime permissions. |
| **Fused Location Provider** | Google Play Services API that intelligently combines GPS, Wi-Fi, cellular, and sensor data to provide the best location with minimal battery usage. |
| **Location Request** | A configuration object that specifies the desired accuracy (`PRIORITY_HIGH_ACCURACY`, `PRIORITY_BALANCED_POWER_ACCURACY`), update interval, and fastest update interval for location updates. |
| **Location Callback** | A callback interface that receives location updates from the Fused Location Provider. It triggers `onLocationResult` whenever a new location is available. |
| **Geocoding** | The process of converting a human-readable address (e.g., "Delhi, India") into geographic coordinates (latitude and longitude). |
| **Reverse Geocoding** | The process of converting geographic coordinates (latitude, longitude) into a human-readable address. Uses the `Geocoder` class. |
| **Google Maps Compose** | A Jetpack Compose library that provides composable functions (`GoogleMap`, `Marker`, `Polyline`, etc.) to embed and customize Google Maps in Compose UIs. |
| **Marker** | A pin or icon placed on a Google Map at a specific geographic coordinate to identify a point of interest. |
| **Camera Position** | The viewpoint of the map, defined by target (lat/lng), zoom level, tilt, and bearing. |
| **LatLng** | A data class representing a geographic coordinate with latitude and longitude values. |
| **ActivityResultContracts** | Android API for requesting permissions and handling activity results using a modern, type-safe contract pattern. |
| **Location-Aware Application** | An application that adapts its behavior, content, or functionality based on the user's current geographic location. |

---

## 5.1 Runtime Permissions

### Permission Types for Location

| Permission | Accuracy | Use Case |
|-----------|----------|----------|
| `ACCESS_COARSE_LOCATION` | ~100m (Wi-Fi/Cell tower) | City-level features, weather |
| `ACCESS_FINE_LOCATION` | ~1-10m (GPS) | Navigation, precise location |
| `ACCESS_BACKGROUND_LOCATION` | Any (background) | Geofencing, tracking (Android 10+) |

### Declaring in AndroidManifest.xml

```xml
<manifest>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <!-- Only if needed for background location -->
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
</manifest>
```

### Requesting Permissions in Compose

```kotlin
@Composable
fun LocationPermissionScreen(
    onPermissionGranted: @Composable () -> Unit
) {
    // Single permission
    val locationPermissionState = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestPermission()
    ) { isGranted ->
        if (isGranted) {
            // Permission granted — access location
        } else {
            // Permission denied — show rationale
        }
    }
    
    // Multiple permissions
    val multiplePermissionsState = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        val fineLocation = permissions[Manifest.permission.ACCESS_FINE_LOCATION] ?: false
        val coarseLocation = permissions[Manifest.permission.ACCESS_COARSE_LOCATION] ?: false
        
        if (fineLocation || coarseLocation) {
            // At least one location permission granted
        }
    }
    
    val context = LocalContext.current
    val hasPermission = ContextCompat.checkSelfPermission(
        context, Manifest.permission.ACCESS_FINE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED
    
    if (hasPermission) {
        onPermissionGranted()
    } else {
        Column(
            modifier = Modifier.fillMaxSize(),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Text("Location permission is required")
            Spacer(modifier = Modifier.height(16.dp))
            Button(onClick = {
                multiplePermissionsState.launch(
                    arrayOf(
                        Manifest.permission.ACCESS_FINE_LOCATION,
                        Manifest.permission.ACCESS_COARSE_LOCATION
                    )
                )
            }) {
                Text("Grant Permission")
            }
        }
    }
}
```

### Using Accompanist Permissions (Recommended)

```kotlin
// Dependency: implementation("com.google.accompanist:accompanist-permissions:0.34.0")

@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun LocationWithAccompanist() {
    val locationPermissionState = rememberPermissionState(
        Manifest.permission.ACCESS_FINE_LOCATION
    )
    
    when {
        locationPermissionState.status.isGranted -> {
            // Show location content
            Text("Permission granted! Showing location...")
        }
        locationPermissionState.status.shouldShowRationale -> {
            // Show rationale
            Column {
                Text("Location permission is needed to show your position on the map.")
                Button(onClick = { locationPermissionState.launchPermissionRequest() }) {
                    Text("Grant Permission")
                }
            }
        }
        else -> {
            // First time or permanently denied
            Button(onClick = { locationPermissionState.launchPermissionRequest() }) {
                Text("Request Location Permission")
            }
        }
    }
}
```

> **Viva Q:** What is the difference between `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`?
> `ACCESS_FINE_LOCATION` provides precise location (~1-10 meters) using GPS, Wi-Fi, and cell towers. `ACCESS_COARSE_LOCATION` provides approximate location (~100 meters) using only Wi-Fi and cell towers. Fine location uses more battery but is required for navigation and precise mapping.

---

## 5.2 Fused Location Provider

### What is Fused Location Provider?

The **Fused Location Provider** (part of Google Play Services) is the recommended way to get location on Android. It:

- Combines GPS, Wi-Fi, Bluetooth, and sensors for best accuracy
- Optimizes battery usage
- Provides a simple, unified API

### Setup

```kotlin
// Dependency
// implementation("com.google.android.gms:play-services-location:21.1.0")
```

### Getting Last Known Location

```kotlin
class LocationHelper(private val context: Context) {
    private val fusedLocationClient = LocationServices.getFusedLocationProviderClient(context)
    
    @SuppressLint("MissingPermission")
    suspend fun getLastLocation(): Location? = suspendCancellableCoroutine { continuation ->
        fusedLocationClient.lastLocation
            .addOnSuccessListener { location ->
                continuation.resume(location)
            }
            .addOnFailureListener { exception ->
                continuation.resumeWithException(exception)
            }
    }
}
```

### Getting Current Location (One-Shot)

```kotlin
@SuppressLint("MissingPermission")
suspend fun getCurrentLocation(): Location? = suspendCancellableCoroutine { continuation ->
    val request = CurrentLocationRequest.Builder()
        .setPriority(Priority.PRIORITY_HIGH_ACCURACY)
        .setDurationMillis(10000)
        .build()
    
    fusedLocationClient.getCurrentLocation(request, null)
        .addOnSuccessListener { location ->
            continuation.resume(location)
        }
        .addOnFailureListener { exception ->
            continuation.resumeWithException(exception)
        }
}
```

> **Viva Q:** Why should you use FusedLocationProviderClient instead of the Android LocationManager?
> `FusedLocationProviderClient` (from Google Play Services) is preferred because it: (1) Combines multiple location sources (GPS, Wi-Fi, cell) for best accuracy, (2) Automatically manages battery usage, (3) Provides a simpler API, (4) Handles provider switching automatically. `LocationManager` requires you to manually manage these aspects.

---

## 5.3 Location Updates

### Requesting Continuous Location Updates

```kotlin
class LocationService(private val context: Context) {
    private val fusedLocationClient = LocationServices.getFusedLocationProviderClient(context)
    private var locationCallback: LocationCallback? = null
    
    @SuppressLint("MissingPermission")
    fun startLocationUpdates(
        onLocationUpdate: (Location) -> Unit
    ) {
        val locationRequest = LocationRequest.Builder(
            Priority.PRIORITY_HIGH_ACCURACY,
            10000L  // Update interval: 10 seconds
        )
            .setMinUpdateIntervalMillis(5000L)   // Fastest interval: 5 seconds
            .setMinUpdateDistanceMeters(10f)       // Minimum distance: 10 meters
            .build()
        
        locationCallback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                result.lastLocation?.let { location ->
                    onLocationUpdate(location)
                }
            }
        }
        
        fusedLocationClient.requestLocationUpdates(
            locationRequest,
            locationCallback!!,
            Looper.getMainLooper()
        )
    }
    
    fun stopLocationUpdates() {
        locationCallback?.let {
            fusedLocationClient.removeLocationUpdates(it)
        }
    }
}
```

### Location Updates as Flow

```kotlin
@SuppressLint("MissingPermission")
fun locationFlow(
    context: Context,
    interval: Long = 10000L
): Flow<Location> = callbackFlow {
    val fusedClient = LocationServices.getFusedLocationProviderClient(context)
    
    val request = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, interval)
        .setMinUpdateIntervalMillis(interval / 2)
        .build()
    
    val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            result.lastLocation?.let { location ->
                trySend(location)
            }
        }
    }
    
    fusedClient.requestLocationUpdates(request, callback, Looper.getMainLooper())
    
    awaitClose {
        fusedClient.removeLocationUpdates(callback)
    }
}
```

### Using Location Updates in ViewModel

```kotlin
class LocationViewModel(application: Application) : AndroidViewModel(application) {
    private val _location = MutableStateFlow<Location?>(null)
    val location: StateFlow<Location?> = _location.asStateFlow()
    
    init {
        viewModelScope.launch {
            locationFlow(application, interval = 5000L).collect { location ->
                _location.value = location
            }
        }
    }
}
```

> **Viva Q:** What is LocationRequest and what parameters does it configure?
> `LocationRequest` configures how the app receives location updates: (1) **Priority** — accuracy level (HIGH_ACCURACY for GPS, BALANCED for Wi-Fi/cell), (2) **Interval** — desired time between updates in milliseconds, (3) **Fastest Interval** — minimum time between updates, (4) **Min Distance** — minimum displacement in meters before an update is triggered.

---

## 5.4 Geocoding and Reverse Geocoding

### Geocoding (Address → Coordinates)

```kotlin
suspend fun geocodeAddress(
    context: Context,
    addressString: String
): LatLng? = withContext(Dispatchers.IO) {
    try {
        val geocoder = Geocoder(context, Locale.getDefault())
        
        // Android 13+ (API 33+) uses callback
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            suspendCancellableCoroutine { continuation ->
                geocoder.getFromLocationName(addressString, 1) { addresses ->
                    val address = addresses.firstOrNull()
                    if (address != null) {
                        continuation.resume(LatLng(address.latitude, address.longitude))
                    } else {
                        continuation.resume(null)
                    }
                }
            }
        } else {
            @Suppress("DEPRECATION")
            val addresses = geocoder.getFromLocationName(addressString, 1)
            addresses?.firstOrNull()?.let {
                LatLng(it.latitude, it.longitude)
            }
        }
    } catch (e: Exception) {
        null
    }
}
```

### Reverse Geocoding (Coordinates → Address)

```kotlin
suspend fun reverseGeocode(
    context: Context,
    latitude: Double,
    longitude: Double
): String? = withContext(Dispatchers.IO) {
    try {
        val geocoder = Geocoder(context, Locale.getDefault())
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            suspendCancellableCoroutine { continuation ->
                geocoder.getFromLocation(latitude, longitude, 1) { addresses ->
                    val address = addresses.firstOrNull()
                    continuation.resume(address?.getAddressLine(0))
                }
            }
        } else {
            @Suppress("DEPRECATION")
            val addresses = geocoder.getFromLocation(latitude, longitude, 1)
            addresses?.firstOrNull()?.getAddressLine(0)
        }
    } catch (e: Exception) {
        null
    }
}

// Usage in Composable
@Composable
fun AddressDisplay(latitude: Double, longitude: Double) {
    var address by remember { mutableStateOf("Loading...") }
    val context = LocalContext.current
    
    LaunchedEffect(latitude, longitude) {
        address = reverseGeocode(context, latitude, longitude) ?: "Address not found"
    }
    
    Text("Address: $address")
}
```

> **Viva Q:** What is the difference between Geocoding and Reverse Geocoding?
> **Geocoding** converts a text address (e.g., "Connaught Place, New Delhi") into geographic coordinates (lat: 28.6315, lng: 77.2167). **Reverse Geocoding** does the opposite — converts coordinates into a human-readable address. Both use the Android `Geocoder` class.

---

## 5.5 Google Maps Compose

### Setup

**Step 1: Add dependencies**

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.google.maps.android:maps-compose:4.3.0")
    implementation("com.google.android.gms:play-services-maps:18.2.0")
}
```

**Step 2: Add API key to AndroidManifest.xml**

```xml
<application>
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="YOUR_GOOGLE_MAPS_API_KEY" />
</application>
```

### Basic Google Map

```kotlin
@Composable
fun BasicMapScreen() {
    val delhi = LatLng(28.6139, 77.2090)
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(delhi, 12f)
    }
    
    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    ) {
        Marker(
            state = MarkerState(position = delhi),
            title = "New Delhi",
            snippet = "Capital of India"
        )
    }
}
```

### Map Properties and UI Settings

```kotlin
@Composable
fun CustomizedMapScreen() {
    val location = LatLng(28.6139, 77.2090)
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(location, 14f)
    }
    
    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState,
        properties = MapProperties(
            mapType = MapType.NORMAL,        // NORMAL, SATELLITE, TERRAIN, HYBRID
            isMyLocationEnabled = true,       // Shows blue dot (needs permission)
            maxZoomPreference = 20f,
            minZoomPreference = 5f
        ),
        uiSettings = MapUiSettings(
            zoomControlsEnabled = true,
            compassEnabled = true,
            myLocationButtonEnabled = true,
            mapToolbarEnabled = true,
            scrollGesturesEnabled = true,
            zoomGesturesEnabled = true,
            tiltGesturesEnabled = true,
            rotationGesturesEnabled = true
        )
    ) {
        // Map content (markers, polylines, etc.)
    }
}
```

> **Viva Q:** What are the different MapType options in Google Maps Compose?
> 1. **NORMAL** — standard road map with streets and labels
> 2. **SATELLITE** — aerial/satellite imagery
> 3. **TERRAIN** — topographic map with elevation and natural features
> 4. **HYBRID** — satellite imagery overlaid with road labels and features

---

## 5.6 Markers and Map Customization

### Multiple Markers

```kotlin
@Composable
fun MultipleMarkersMap() {
    val places = listOf(
        PlaceInfo("India Gate", LatLng(28.6129, 77.2295)),
        PlaceInfo("Red Fort", LatLng(28.6562, 77.2410)),
        PlaceInfo("Qutub Minar", LatLng(28.5245, 77.1855)),
        PlaceInfo("Lotus Temple", LatLng(28.5535, 77.2588))
    )
    
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(LatLng(28.6, 77.23), 11f)
    }
    
    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    ) {
        places.forEach { place ->
            Marker(
                state = MarkerState(position = place.latLng),
                title = place.name,
                snippet = "Lat: ${place.latLng.latitude}, Lng: ${place.latLng.longitude}"
            )
        }
    }
}

data class PlaceInfo(val name: String, val latLng: LatLng)
```

### Custom Marker Icons

```kotlin
@Composable
fun CustomMarkerMap() {
    val context = LocalContext.current
    val customIcon = remember {
        BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_AZURE)
    }
    
    GoogleMap(modifier = Modifier.fillMaxSize()) {
        Marker(
            state = MarkerState(position = LatLng(28.6139, 77.2090)),
            title = "Custom Marker",
            icon = customIcon
        )
    }
}
```

### Marker Click Handling

```kotlin
@Composable
fun ClickableMarkersMap() {
    var selectedPlace by remember { mutableStateOf<String?>(null) }
    
    Column {
        selectedPlace?.let {
            Card(modifier = Modifier.padding(16.dp)) {
                Text("Selected: $it", modifier = Modifier.padding(16.dp))
            }
        }
        
        GoogleMap(modifier = Modifier.weight(1f)) {
            Marker(
                state = MarkerState(position = LatLng(28.6139, 77.2090)),
                title = "Delhi",
                onClick = { marker ->
                    selectedPlace = marker.title
                    true  // Return true to consume the click
                }
            )
        }
    }
}
```

### Polylines and Circles

```kotlin
@Composable
fun ShapesOnMap() {
    GoogleMap(modifier = Modifier.fillMaxSize()) {
        // Polyline (line connecting points)
        Polyline(
            points = listOf(
                LatLng(28.6139, 77.2090),
                LatLng(28.6562, 77.2410),
                LatLng(28.5535, 77.2588)
            ),
            color = Color.Blue,
            width = 5f
        )
        
        // Circle around a point
        Circle(
            center = LatLng(28.6139, 77.2090),
            radius = 1000.0,  // meters
            fillColor = Color.Blue.copy(alpha = 0.2f),
            strokeColor = Color.Blue,
            strokeWidth = 2f
        )
    }
}
```

> **Viva Q:** How do you handle marker click events in Google Maps Compose?
> Pass an `onClick` lambda to the `Marker` composable. The lambda receives the `Marker` object and should return `true` to consume the click (preventing the default info window) or `false` to show the default info window. Example: `onClick = { marker -> selectedPlace = marker.title; true }`

---

## 5.7 Location-Aware Applications

### Building a Location-Aware App

A **location-aware** app adapts its content based on the user's current location:

```kotlin
@Composable
fun LocationAwareScreen() {
    val context = LocalContext.current
    var currentLocation by remember { mutableStateOf<Location?>(null) }
    var nearbyPlaces by remember { mutableStateOf<List<Place>>(emptyList()) }
    var address by remember { mutableStateOf("Fetching...") }
    
    // Get location updates
    LaunchedEffect(Unit) {
        locationFlow(context, interval = 10000L).collect { location ->
            currentLocation = location
            
            // Reverse geocode
            address = reverseGeocode(
                context, location.latitude, location.longitude
            ) ?: "Unknown location"
            
            // Find nearby places (simulated)
            nearbyPlaces = findNearbyPlaces(location.latitude, location.longitude)
        }
    }
    
    Column(modifier = Modifier.padding(16.dp)) {
        currentLocation?.let { loc ->
            Card(modifier = Modifier.fillMaxWidth()) {
                Column(modifier = Modifier.padding(16.dp)) {
                    Text("Your Location", style = MaterialTheme.typography.titleMedium)
                    Text("Lat: ${loc.latitude}, Lng: ${loc.longitude}")
                    Text("Address: $address")
                    Text("Accuracy: ${loc.accuracy}m")
                }
            }
            
            Spacer(modifier = Modifier.height(16.dp))
            Text("Nearby Places", style = MaterialTheme.typography.titleLarge)
            
            LazyColumn {
                items(nearbyPlaces) { place ->
                    ListItem(
                        headlineContent = { Text(place.name) },
                        supportingContent = { Text("${place.distance}m away") }
                    )
                }
            }
        } ?: CircularProgressIndicator()
    }
}
```

> **Viva Q:** What is a location-aware application? Give an example.
> A location-aware application adapts its behavior based on the user's geographic location. Examples: (1) Weather apps showing local forecast, (2) Food delivery apps showing nearby restaurants, (3) Ride-sharing apps showing nearby drivers, (4) Navigation apps providing turn-by-turn directions.

---

## 5.8 Integration of Location Services with Local Data (Room)

### Saving Locations to Room Database

```kotlin
// Entity
@Entity(tableName = "saved_locations")
data class SavedLocation(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String,
    val latitude: Double,
    val longitude: Double,
    val address: String,
    val savedAt: Long = System.currentTimeMillis()
)

// DAO
@Dao
interface SavedLocationDao {
    @Query("SELECT * FROM saved_locations ORDER BY savedAt DESC")
    fun getAllLocations(): Flow<List<SavedLocation>>
    
    @Insert
    suspend fun insertLocation(location: SavedLocation)
    
    @Delete
    suspend fun deleteLocation(location: SavedLocation)
}

// ViewModel
class MapViewModel(application: Application) : AndroidViewModel(application) {
    private val dao = AppDatabase.getDatabase(application).savedLocationDao()
    
    val savedLocations: StateFlow<List<SavedLocation>> = dao.getAllLocations()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())
    
    fun saveCurrentLocation(name: String, lat: Double, lng: Double, address: String) {
        viewModelScope.launch {
            dao.insertLocation(
                SavedLocation(name = name, latitude = lat, longitude = lng, address = address)
            )
        }
    }
}
```

### Map with Saved Locations

```kotlin
@Composable
fun MapWithSavedLocations(viewModel: MapViewModel = viewModel()) {
    val savedLocations by viewModel.savedLocations.collectAsState()
    var showSaveDialog by remember { mutableStateOf(false) }
    var tappedPosition by remember { mutableStateOf<LatLng?>(null) }
    
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(LatLng(28.6139, 77.2090), 12f)
    }
    
    Scaffold(
        floatingActionButton = {
            FloatingActionButton(onClick = { /* Get current location */ }) {
                Icon(Icons.Default.MyLocation, contentDescription = "My Location")
            }
        }
    ) { paddingValues ->
        GoogleMap(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues),
            cameraPositionState = cameraPositionState,
            onMapLongClick = { latLng ->
                tappedPosition = latLng
                showSaveDialog = true
            }
        ) {
            // Show saved location markers
            savedLocations.forEach { location ->
                Marker(
                    state = MarkerState(
                        position = LatLng(location.latitude, location.longitude)
                    ),
                    title = location.name,
                    snippet = location.address
                )
            }
        }
    }
    
    // Save location dialog
    if (showSaveDialog && tappedPosition != null) {
        var name by remember { mutableStateOf("") }
        
        AlertDialog(
            onDismissRequest = { showSaveDialog = false },
            title = { Text("Save Location") },
            text = {
                OutlinedTextField(
                    value = name,
                    onValueChange = { name = it },
                    label = { Text("Location Name") }
                )
            },
            confirmButton = {
                Button(onClick = {
                    tappedPosition?.let { pos ->
                        viewModel.saveCurrentLocation(
                            name = name,
                            lat = pos.latitude,
                            lng = pos.longitude,
                            address = "Lat: ${pos.latitude}, Lng: ${pos.longitude}"
                        )
                    }
                    showSaveDialog = false
                }) { Text("Save") }
            },
            dismissButton = {
                TextButton(onClick = { showSaveDialog = false }) { Text("Cancel") }
            }
        )
    }
}
```

> **Viva Q:** How can location services be integrated with Room database?
> User locations can be saved as Room entities with latitude, longitude, address, and timestamp. The DAO exposes Flow-based queries so the map UI automatically updates when new locations are saved. This enables features like: favorite places, location history, offline map markers, and location-based notes.

---

## 5.9 Practical Example: Location Tracker with Maps

```kotlin
package com.example.locationtracker

import android.Manifest
import android.annotation.SuppressLint
import android.app.Application
import android.content.Context
import android.content.pm.PackageManager
import android.location.Geocoder
import android.location.Location
import android.os.Bundle
import android.os.Looper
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
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import androidx.activity.result.contract.ActivityResultContracts
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import com.google.android.gms.location.*
import com.google.android.gms.maps.model.CameraPosition
import com.google.android.gms.maps.model.LatLng
import com.google.maps.android.compose.*
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import java.util.Locale

// ViewModel
class LocationTrackerViewModel(application: Application) : AndroidViewModel(application) {
    private val fusedClient = LocationServices.getFusedLocationProviderClient(application)
    
    private val _currentLocation = MutableStateFlow<Location?>(null)
    val currentLocation: StateFlow<Location?> = _currentLocation.asStateFlow()
    
    private val _address = MutableStateFlow("Tap 'Start Tracking' to begin")
    val address: StateFlow<String> = _address.asStateFlow()
    
    private val _locationHistory = MutableStateFlow<List<LatLng>>(emptyList())
    val locationHistory: StateFlow<List<LatLng>> = _locationHistory.asStateFlow()
    
    private val _isTracking = MutableStateFlow(false)
    val isTracking: StateFlow<Boolean> = _isTracking.asStateFlow()
    
    private var locationCallback: LocationCallback? = null
    
    @SuppressLint("MissingPermission")
    fun startTracking() {
        val request = LocationRequest.Builder(
            Priority.PRIORITY_HIGH_ACCURACY, 5000L
        ).setMinUpdateIntervalMillis(3000L).build()
        
        locationCallback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                result.lastLocation?.let { location ->
                    _currentLocation.value = location
                    _locationHistory.update {
                        it + LatLng(location.latitude, location.longitude)
                    }
                    // Reverse geocode
                    viewModelScope.launch(Dispatchers.IO) {
                        try {
                            val geocoder = Geocoder(
                                getApplication<Application>(), Locale.getDefault()
                            )
                            @Suppress("DEPRECATION")
                            val addresses = geocoder.getFromLocation(
                                location.latitude, location.longitude, 1
                            )
                            _address.value = addresses?.firstOrNull()?.getAddressLine(0)
                                ?: "Address not found"
                        } catch (e: Exception) {
                            _address.value = "Geocoding failed"
                        }
                    }
                }
            }
        }
        
        fusedClient.requestLocationUpdates(request, locationCallback!!, Looper.getMainLooper())
        _isTracking.value = true
    }
    
    fun stopTracking() {
        locationCallback?.let { fusedClient.removeLocationUpdates(it) }
        _isTracking.value = false
    }
    
    fun clearHistory() {
        _locationHistory.value = emptyList()
    }
    
    override fun onCleared() {
        stopTracking()
        super.onCleared()
    }
}

// Main Activity
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                LocationTrackerApp()
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun LocationTrackerApp(viewModel: LocationTrackerViewModel = viewModel()) {
    val context = LocalContext.current
    val currentLocation by viewModel.currentLocation.collectAsState()
    val address by viewModel.address.collectAsState()
    val locationHistory by viewModel.locationHistory.collectAsState()
    val isTracking by viewModel.isTracking.collectAsState()
    var hasPermission by remember { mutableStateOf(false) }
    var selectedTab by remember { mutableIntStateOf(0) }
    
    // Check permission
    hasPermission = ContextCompat.checkSelfPermission(
        context, Manifest.permission.ACCESS_FINE_LOCATION
    ) == PackageManager.PERMISSION_GRANTED
    
    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        hasPermission = permissions.values.any { it }
    }
    
    if (!hasPermission) {
        // Permission request screen
        Column(
            modifier = Modifier.fillMaxSize(),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Icon(
                Icons.Default.LocationOn,
                contentDescription = null,
                modifier = Modifier.size(64.dp),
                tint = MaterialTheme.colorScheme.primary
            )
            Spacer(modifier = Modifier.height(16.dp))
            Text("Location Permission Required", style = MaterialTheme.typography.headlineSmall)
            Spacer(modifier = Modifier.height(8.dp))
            Text("This app needs location access to track your position.")
            Spacer(modifier = Modifier.height(24.dp))
            Button(onClick = {
                permissionLauncher.launch(
                    arrayOf(
                        Manifest.permission.ACCESS_FINE_LOCATION,
                        Manifest.permission.ACCESS_COARSE_LOCATION
                    )
                )
            }) {
                Text("Grant Permission")
            }
        }
        return
    }
    
    // Main app with permission granted
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Location Tracker") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                ),
                actions = {
                    IconButton(onClick = { viewModel.clearHistory() }) {
                        Icon(Icons.Default.Delete, contentDescription = "Clear History")
                    }
                }
            )
        },
        bottomBar = {
            NavigationBar {
                NavigationBarItem(
                    icon = { Icon(Icons.Default.Map, contentDescription = "Map") },
                    label = { Text("Map") },
                    selected = selectedTab == 0,
                    onClick = { selectedTab = 0 }
                )
                NavigationBarItem(
                    icon = { Icon(Icons.Default.Info, contentDescription = "Details") },
                    label = { Text("Details") },
                    selected = selectedTab == 1,
                    onClick = { selectedTab = 1 }
                )
            }
        }
    ) { paddingValues ->
        Column(modifier = Modifier.padding(paddingValues)) {
            // Tracking controls
            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(8.dp)
            ) {
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(12.dp),
                    horizontalArrangement = Arrangement.SpaceBetween,
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Column(modifier = Modifier.weight(1f)) {
                        Text(
                            if (isTracking) "📍 Tracking Active" else "⏸️ Tracking Stopped",
                            style = MaterialTheme.typography.titleSmall
                        )
                        Text(address, style = MaterialTheme.typography.bodySmall, maxLines = 1)
                    }
                    Button(
                        onClick = {
                            if (isTracking) viewModel.stopTracking()
                            else viewModel.startTracking()
                        }
                    ) {
                        Text(if (isTracking) "Stop" else "Start")
                    }
                }
            }
            
            // Tab content
            when (selectedTab) {
                0 -> {
                    // Map View
                    val mapCenter = currentLocation?.let {
                        LatLng(it.latitude, it.longitude)
                    } ?: LatLng(28.6139, 77.2090)
                    
                    val cameraPositionState = rememberCameraPositionState {
                        position = CameraPosition.fromLatLngZoom(mapCenter, 15f)
                    }
                    
                    // Move camera when location updates
                    LaunchedEffect(currentLocation) {
                        currentLocation?.let {
                            cameraPositionState.animate(
                                com.google.android.gms.maps.CameraUpdateFactory.newLatLng(
                                    LatLng(it.latitude, it.longitude)
                                )
                            )
                        }
                    }
                    
                    GoogleMap(
                        modifier = Modifier.fillMaxSize(),
                        cameraPositionState = cameraPositionState,
                        properties = MapProperties(mapType = MapType.NORMAL)
                    ) {
                        // Current location marker
                        currentLocation?.let {
                            Marker(
                                state = MarkerState(position = LatLng(it.latitude, it.longitude)),
                                title = "You are here",
                                snippet = address
                            )
                        }
                        
                        // Path polyline
                        if (locationHistory.size >= 2) {
                            Polyline(
                                points = locationHistory,
                                color = androidx.compose.ui.graphics.Color.Blue,
                                width = 5f
                            )
                        }
                    }
                }
                1 -> {
                    // Details View
                    LazyColumn(
                        modifier = Modifier.fillMaxSize(),
                        contentPadding = PaddingValues(16.dp)
                    ) {
                        item {
                            currentLocation?.let { loc ->
                                Card(modifier = Modifier.fillMaxWidth()) {
                                    Column(modifier = Modifier.padding(16.dp)) {
                                        Text("Current Location", style = MaterialTheme.typography.titleMedium)
                                        Text("Latitude: ${loc.latitude}")
                                        Text("Longitude: ${loc.longitude}")
                                        Text("Accuracy: ${loc.accuracy}m")
                                        Text("Speed: ${loc.speed} m/s")
                                        Text("Address: $address")
                                    }
                                }
                                Spacer(modifier = Modifier.height(16.dp))
                            }
                        }
                        item {
                            Text(
                                "Location History (${locationHistory.size} points)",
                                style = MaterialTheme.typography.titleMedium
                            )
                            Spacer(modifier = Modifier.height(8.dp))
                        }
                        items(locationHistory.reversed()) { latLng ->
                            ListItem(
                                headlineContent = { 
                                    Text("${latLng.latitude}, ${latLng.longitude}") 
                                },
                                leadingContent = {
                                    Icon(Icons.Default.LocationOn, contentDescription = null)
                                }
                            )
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
| Runtime Permissions | `ACCESS_FINE_LOCATION` (GPS, ~1-10m), `ACCESS_COARSE_LOCATION` (Wi-Fi/Cell, ~100m); request at runtime using `ActivityResultContracts` |
| Fused Location Provider | Best way to get location; combines GPS + Wi-Fi + Cell + sensors; battery efficient |
| Location Updates | `LocationRequest` configures priority, interval, distance; `LocationCallback` receives updates; convert to Flow for Compose |
| Geocoding | Address → Coordinates using `Geocoder.getFromLocationName()` |
| Reverse Geocoding | Coordinates → Address using `Geocoder.getFromLocation()` |
| Google Maps Compose | `GoogleMap`, `Marker`, `Polyline`, `Circle`; configure with `MapProperties` and `MapUiSettings` |
| Map Customization | MapType (NORMAL, SATELLITE, TERRAIN, HYBRID); custom markers; click handling |
| Location-Aware Apps | Apps that adapt content based on user's location (weather, nearby places, navigation) |
| Integration with Room | Save locations to Room DB; DAO returns Flow; map auto-updates with saved markers |
