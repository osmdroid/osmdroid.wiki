This wiki entry attempts to provide a quick, 
functional introduction to getting Location updates in 
an Android Application that uses OSMDroid (for Kotlin users).

To do this, it:
1. Presents a project which interested developers can download and run on their own machine.
2. Provides a high-level description of what an application needs to do in order to collect the current location of a device and use it in an application with OSMDroid.
3. Annotates some of the code in the example project to explicitly label what each part is doing.

# Getting the Example Project

This page will discuss 
[a publicly available OSMDroid project available on GitHub](https://github.com/kwesiRutledge/MapOsmdroidKotlinExample).
It is highly recommended that you clone the repository and run it to 
gain a better intuition of how it works.

It should be possible to run the project after cloning it and opening it in Android Studio.
When working, you should observe that the current longitude and latitude is displayed along with four
different buttons below it.


# High-Level Description of Application

The project is an application that primarily shows the map of the 
area surrounding the current location of the device along with the 
current latitude and longitude of the device as well as four different
 buttons. The four buttons:

1. Create a Marker at the current location/gps coordinates,
2. Draws a circle of a pre-defined area around the current location/gps coordinates,
3. Enables the compass layer available through OSMDroid, and
4. Draws a line using multiple points saved during operation.

A summary of how it works is that it specifies 
how frequently it would like to receive updates by creating a `LocationCallback()` 
object and queries a connected client (the `FusedLocationProviderClient()`) 
which produces location updates at the desired specifications. 
With the `FusedLocationProviderClient()`’s callback updating a local position 
variable called lastLocation, the main activity simply adds layers to its 
OSMDroid map which do things such as draw a point at lastLocation, or 
draw a line where one endpoint is lastLocation, draw a circle with a center 
of lastLocation, etc.

# Useful Concepts

- Adding the current position to the map (and any number of other symbols) is done by adding on a layer to your OSMDroid map (in this case, the map property which has type MapView).
- The current location is provided by the android built-in type FusedLocationClientProvider. But you will need to create a request and a callback in order for it to regularly update the location.
- With the proper settings, a FusedLocationClientProvider will update one of the private variables in your activity at regular intervals without the need to make requests immediately before data is needed. In other words, if the FusedLocationClientProvider is initialized properly, your code can assume that a private variable in the activity (in this case it is called lastLocation) is always up-to-date with the devices current location.
- When the activity is paused, stopped, or their inverses (started, etc.), the location updates from FusedLocationClientProvider should be halted (or started again) when possible.

# Detailed Code Annotation

## Initialization

<details>
  <summary> Declare Member Variables for Main Activity</summary>

  ```
    private var activityResultLauncher: ActivityResultLauncher<Array<String>>
    private lateinit var fusedLocationClient: FusedLocationProviderClient //https://developer.android.com/training/location/retrieve-current
    private var lastLoction: Location? = null 
    private var locationCallback: LocationCallback
    private var locationRequest: LocationRequest
    private var requestingLocationUpdates = false

    companion object {
        val REQUEST_CHECK_SETTINGS = 20202
    }
  ```

  The following variables are the first few defined in the main activity. They can be better explained through looking into the
  Android Developers documentation:
  * activityResultLauncher: ?
  * fusedLocationProviderClient ([Related Tutorial On Getting the Last Known Location of the Device](https://developer.android.com/training/location/retrieve-current)): ?
  * location: This is a Location object. It's similar to GPS Coordinates and is a built-in type from android (see earlier import `import android.location.Location`)
  * locationCallback: ?

</details>

<details>
  <summary>init Statement</summary>

  ```
	init {
        locationRequest = LocationRequest.create()
            .apply { //https://stackoverflow.com/questions/66489605/is-constructor-locationrequest-deprecated-in-google-maps-v2
                interval = 1000 //can be much higher
                fastestInterval = 500
                smallestDisplacement = 10f //10m
                priority = LocationRequest.PRIORITY_HIGH_ACCURACY
                maxWaitTime = 1000
            }
        locationCallback = object : LocationCallback() {
            override fun onLocationResult(locationResult: LocationResult?) {
                locationResult ?: return
                for (location in locationResult.locations) {
                    // Update UI with location data
                    updateLocation(location) //MY function
                }
            }
        }

        this.activityResultLauncher = registerForActivityResult(
            ActivityResultContracts.RequestMultiplePermissions()
        ) { result ->
            var allAreGranted = true
            for (b in result.values) {
                allAreGranted = allAreGranted && b
            }

            Timber.d("Permissions granted $allAreGranted")
            if (allAreGranted) {
                initCheckLocationSettings()
                //initMap() if settings are ok
            }
        }
    }
  ```

  The init block is [used to initialize properties of the enclosing class which might require nontrivial operations](https://developer.android.com/kotlin/common-patterns#init). We will see that several of the properties of the MainActivity class require complicated initializations.

This init block does a few things:

1. It creates the locationRequest member variable.
    1. This member variable will be used in the future to create requests for the location of the device.
    2. The locationRequest variable will be an object of type [LocationRequest](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest). It defines (i) the interval at which the location is requested (in milliseconds), (ii) the fastest time interval at which the location is requested (in milliseconds), (iii) the smallest distance between location updates, (iv) the priority of the request, and (v) the maximum wait time for the request.
2. It creates the locationCallback member variable.
    1. This defines a new [LocationCallback](https://developers.google.com/android/reference/com/google/android/gms/location/LocationCallback?hl=en) object. 
        1. “Used for receiving notifications from the [FusedLocationProviderApi](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderApi) when the device location has changed or can no longer be determined. The methods are called if the [LocationCallback](https://developers.google.com/android/reference/com/google/android/gms/location/LocationCallback) has been registered with the location client using the [FusedLocationProviderApi.requestLocationUpdates(GoogleApiClient, LocationRequest, LocationCallback, Looper)](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderApi#requestLocationUpdates(com.google.android.gms.common.api.GoogleApiClient,%20com.google.android.gms.location.LocationRequest,%20com.google.android.gms.location.LocationCallback,%20android.os.Looper)) method.”
        2. The object itself overrides a single member function `onLocationResult(locationResult : LocationResult)` as directed in the above description.
    2. The LocationCallback object will return:
        1. Null, if the input locationResult is null.
        2. Otherwise, it updates the User Interface with values coming from the most LocationResult input. (Using the `updateLocation()` member function.)
    3. Because we have chosen to override the `onLocationResult()` member function, this should be called whenever “device location is available.”
3. Defines `activityResultLauncher`, the member variable.
    1. The member variable is defined by the `registerForActivityResult()` function which registers the potential callback activity. This is required for any activity that we know we will launch from this activity and want to receive results from.
        
        > For this reason, the Activity Result APIs decouple the result callback from the place in your code where you launch the other activity. As the result callback needs to be available when your process and activity are recreated, the callback must be unconditionally registered every time your activity is created, even if the logic of launching the other activity only happens based on user input or other business logic.
        > 
        1. The output of this function is an ActivityResultLauncher which is used to launch the separate activity at a later time.
    2. The input to the function is `ActivityResultContracts.RequestMultiplePermissions()` which is a special set of contracts.
    3. It appears that these lines make it so that the member variable activityResultLauncher() is an ActivityResultLauncher for the RequestMultiplePermissions() activity. Thus, when the `launch()` command is later called on this member variable, it retrieves the proper permissions for the application.

</details>

<details>
	<summary>More Member Variables</summary>

```
private lateinit var binding: ActivityMainBinding
val rnd = Random()
lateinit var map: MapView
var startPoint: GeoPoint = GeoPoint(46.55951, 15.63970);
lateinit var mapController: IMapController
var marker: Marker? = null
var path1: Polyline? = null
```

This portion of the code is declaring more member variables which will be important later.

- binding:
    - A generated binding class “... links the layout variables with the views within the layout... A binding class is generated for each layout file. By default, the name of the class is based on the name of the layout file, converting it to Pascal case and adding the *Binding* suffix to it... [the name of our file is] `activity_main.xml` so the corresponding generated class is `ActivityMainBinding`”
- rnd: “An instance of this class is used to generate a stream of pseudorandom numbers.”
- map: The map view which will be where the OSM Tile visual data is displayed.
- startPoint: A GeoPoint object (e.g. long-lat coordinates) which will be used initially in the application.
- mapController: A controller object which can be used to add layers (i.e. draw things) on the map.
- marker: A marker object which can be used to place an image at a given location on the map.
- path1: A polyline object which has data that can be defined using the buttons in the app.

</details>

## Activity Member Functions

<details>
	<summary>onCreate()</summary>
	
```
override fun onCreate(savedInstanceState: Bundle?) {
super.onCreate(savedInstanceState)
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree()) //Init report type
}
val br: BroadcastReceiver = LocationProviderChangedReceiver()
val filter = IntentFilter(LocationManager.PROVIDERS_CHANGED_ACTION)
registerReceiver(br, filter)

//LocalBroadcastManager.getInstance(this).registerReceiver(locationProviderChange)
Configuration.getInstance()
    .load(applicationContext, this.getPreferences(Context.MODE_PRIVATE))
binding = ActivityMainBinding.inflate(layoutInflater) //ADD THIS LINE

map = binding.map
map.setTileSource(TileSourceFactory.MAPNIK)
map.setMultiTouchControls(true)
mapController = map.controller
setContentView(binding.root)
val appPerms = arrayOf(
    Manifest.permission.ACCESS_FINE_LOCATION,
    Manifest.permission.ACCESS_NETWORK_STATE,
    Manifest.permission.READ_EXTERNAL_STORAGE,
    Manifest.permission.WRITE_EXTERNAL_STORAGE,
    Manifest.permission.INTERNET
)
activityResultLauncher.launch(appPerms)
}
```

At a high level, this function (called whenever the app is started for the first time in a session) seems to:

- Check if there is a saved instance state (i.e. old data on the app).
    - “If its process needs to be killed, when the user navigates back to the activity (making it visible on the screen again), its [onCreate(Bundle)](https://developer.android.com/reference/android/app/Activity#onCreate(android.os.Bundle)) method will be called with the savedInstanceState it had previously supplied in [onSaveInstanceState(Bundle)](https://developer.android.com/reference/android/app/Activity#onSaveInstanceState(android.os.Bundle)) so that it can restart itself in the same state as the user last left it.”
- Define a LocationProviderChangedReceiver() object which seems to get updated whenever the  location provider changes (i.e. between GPS and Network).
    - This is a custom class which is a subclass of BroadcastReceiver().
- Registers the intent filter with the custom broadcast receiver LocationProviderChangedReceiver().
    - Thus, whenever the PROVIDERS_CHANGED_ACTION action occurs, this broadcast receiver will do something.
- Defines the ActivityMainBinding object binding using the [inflate()](https://developer.android.com/reference/android/databinding/DataBindingUtil#inflate(android.view.LayoutInflater,%20int,%20android.view.ViewGroup,%20boolean,%20android.databinding.DataBindingComponent)) function.
- Defines the map using the binding which was just inflated.
    - Sets tile source to MAPNIK (others are available as well).
    - Sets multi touch controls on.
- Attaches the map’s controller element to the member variable mapController.
- Requests permissions using the `launch()` method of the ActivityResultLauncher object.

</details>

<details>
	<summary>onResume()</summary>

```
override fun onResume() {
    super.onResume()
    binding.map.onResume()
}
```

No need to discuss; Remember to mention that map should always execute this onResume() command.

</details>

<details>
	<summary>onPause()</summary>
	
```
override fun onPause() {
    super.onPause()
    if (requestingLocationUpdates) {
        requestingLocationUpdates = false
        stopLocationUpdates()
    }
    binding.map.onPause()
}
```

This function will stop location updates whenever the activity enters the ‘Pause’ state.

</details>

<details>
	<summary>onStart()</summary>

```
override fun onStart() {
      super.onStart()
      EventBus.getDefault().register(this);
  }
```

This registers the activity on something called the EventBus whenever `onStart()` is called.

The EventBus is a [third party library](https://github.com/greenrobot/EventBus) designed to “simplify communication between Activities, Fragments, Threads, Services, etc.” Read more of that project’s documentation to understand how that works.
</details>

<details>
  <summary>onStop()</summary>
	
```
override fun onStop() {
      super.onStop()
      EventBus.getDefault().unregister(this);
  }
```

This function unregisters the main activity whenever onStop() is called.

</details>

<details>
	<summary>onMsg()</summary>

```
@Subscribe(threadMode = ThreadMode.MAIN)
fun onMsg(status: MyEventLocationSettingsChange) {
    if (status.on) {
        initMap()
    } else {
        Timber.i("Stop something")
    }
}
```

The @Subscribe() directive comes from Greenrobot’s EventBus library. It defines onMsg() as being subscribed to the bus with ThreadMode.MAIN, for any event that is pushed onto the bus this function should be called.
</details>

<details>
	<summary>onActivityResult()</summary>
	
```
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
      super.onActivityResult(requestCode, resultCode, data)
      Timber.d("Settings onActivityResult for $requestCode result $resultCode")
      if (requestCode == REQUEST_CHECK_SETTINGS) {
          if (resultCode == RESULT_OK) {
              initMap()
          }
      }
  }
```

This function appears to define what happens if this activity is asked for a result? Check when onActivityResult() is called. When returned successfully with the REQUEST_CHECK_SETTINGS code, the map is initialized.

</details>

## Helper Functions