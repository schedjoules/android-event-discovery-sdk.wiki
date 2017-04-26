This page lists all options you have to customize the Event Discovery experience using this SDK.

# Test API coverage

To avoid presenting the discovery entry point to users in countries that are not supported yet, it's highly recommended to check API coverage before presenting the discovery entry point. The easiest way is by executing a `SimpleCoverageTest` when your Activity or Fragment is started.

In order to do so, you need to create a `Dovecote` and pass it to a `SimpleCoverageTest` like this:

```java
      // create a Dovecote to receive the Pigeon with the test result
      mCoverageDoveCote = new SerializableDovecote<>(context, "coveragetest", new Dovecote.OnPigeonReturnCallback<Boolean>()
        {
            @Override
            public void onPigeonReturn(@NonNull Boolean countrySupported)
            {
               // handle or store the result
               // countrySupported will be true if the current country is supported by the API and false otherwise
            }
        });
        // start the coverage test
        new SimpleCoverageTest(mCoverageDoveCote).execute(context);
```
The `Dovecote` takes a callback which is called when the test result arrives. You should store the result in the callback and use it to decide whether the entry point should be shown or not.

Note that you have to keep a reference to the `Dovecote` in order to destroy is properly when the Activity or Fragment is destroyed, otherwise it will keep receiving test results until the app is shut down completely.

To release the `Dovecote` call this when the Activity or Fragment is destroyed:

```java
        mCoverageDoveCote.dispose();
```

# Dark color scheme
            
By default the SDK runs with a light scheme. Since version 1.5 there is also a dark theme available.

To launch the SDK in a dark theme just pass `R.style.SchedJoules_Theme_Dark` to `withTheme(int)` like so:
```java
new BasicEventDiscovery()
    .withStart()
    .withTheme(R.style.SchedJoules_Theme_Dark)
    .start(context);
```

# Custom color scheme

~By default the SDK uses the SchedJoules primary and accent colors. However, you can easily override them with your own by overriding these colors in your `values/colors.xml` file~

As of SDK version 1.4 custom colors are no longer supported. However, it's planned to provide an alternate dark theme in future releases. An option to provide a custom theme is still being discussed.

# Intercept "Add to calendar" action

By default the SDK launches a normal `INSERT` `Intent` for events when the "add to calendar" action is clicked. Calendar apps might want to intercept it to make sure their own event editor is being launched.

Intercepting the intent is easy. Just add the following `intent-filter` to the event editor entry in your `AndroidManifest.xml`.

```xml
    <intent-filter>
        <category android:name="android.intent.category.DEFAULT" />
        <action android:name="schedjoules.event.intent.action.ADD_TO_CALENDAR"/>
    </intent-filter>
```
The intent contains the same extras as the normal `INSERT` `Intent` to add events. So your editor should be able to handle it out of the box.

However, the SDK adds one additional extra with the key `"schedjoules.event.intent.extra.UID"`. This extra contains the SchedJoules event UID. You can use the presence of this key to customize the editor even further (e.g. make date, time, title & location fields read-only). Also this UID allows you to launch the SDK event details screen later on (see below) and to retrieve a list of actions that we provide for this event. So ideally you also store the value of this extra with the event if possible.

# Launch SDK event details by event UID

If you store event UIDs of SchedJoules events you can launch the SDK Event details screen for an event from anywhere in your code. Just launch the details like so:

```Java
// eventUid is a String containing the event UID
new UidEventDetails(eventUid).show(context);
```