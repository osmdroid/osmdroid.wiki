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

# Conceptual Lessons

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

  This init statement does a few things:

</details>

## Helper Functions