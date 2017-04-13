The SDK and some of it's dependencies require certain permissions. This page gives an overview over what's required and why.

* `android.permission.INTERNET`

   That's probably obvious. The SDK can't access the SchedJoules API without Internet.
* `android.permission.ACCESS_FINE_LOCATION` (optional)

   The SDK will work without it, but some features may not be available (like picking the "current location"). By default the SDK requests this permission for SDK level 23+. If your app doesn't have this permission and your target SDK level is 22 or lower you might want to remove this from the Manifest with the following entry:

    ```xml
  <uses-permission-sdk-23 tools:node="removeAll"/>
    ```
    Otherwise the user will have to confirm this at install time on Android 6+ devices.
