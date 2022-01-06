This wiki entry attempts to provide a quick, functional introduction to getting Location updates in an Android Application that uses OSMDroid (for Kotlin users).

To do this, it:
1. Presents a project which interested developers can download and run on their own machine.
2. Provides a high-level description of what an application needs to do in order to collect the current location of a device and use it in an application with OSMDroid.
3. Annotates some of the code in the example project to explicitly label what each part is doing.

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

## Helper Functions