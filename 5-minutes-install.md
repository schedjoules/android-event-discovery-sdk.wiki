Getting started with the SchedJoules Event Discovery SDK is easy. Just follow these steps to get it running in 5 minutes.

# Prerequisites

* AndroidStudio 2.x
* an existing Android project

Also check the [[Requirements]].

# Step 1: Update Gradle build files

## Add dependency

At present the SDK can be pulled in via [jitpack.io](https://jitpack.io). To make use of that add the `https://jitpack.io` maven repository to your project Gradle file (the `build.gradle` in the root of your project directory). It should look like this:

```gradle
allprojects {
    repositories {
        jcenter()
        // … optionally other repositories here …
        // add jitpack.io if not already in here:
        maven { url "https://jitpack.io" }
    }
}
```
Now add SchedJoules `android-event-discovery-sdk` to the dependencies of your project Gradle file (the `build.gradle` in your application module directory).

```gradle
dependencies {
    compile 'com.android.support:appcompat-v7:23.4.0'
    // all the other dependencies here
    compile 'com.github.schedjoules:android-event-discovery-sdk:1.0'
}
```

## Enable data binding

At present the SDK uses data binding for certain screens. This may change but for the time being you have to enable this in your application Gradle build file (the `build.gradle` in your application module directory).

Add the following snippet to the `android` section of that file:

```gradle
    dataBinding {
        enabled = true
    }
```

## Add packagingOptions

Some libraries contain conflicting files in `META-INF`. The following directive will make sure they are removed.

```gradle
  packagingOptions {
        exclude 'META-INF/DEPENDENCIES.txt'
        exclude 'META-INF/LICENSE.txt'
        exclude 'META-INF/NOTICE.txt'
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/DEPENDENCIES'
        exclude 'META-INF/notice.txt'
        exclude 'META-INF/license.txt'
        exclude 'META-INF/dependencies.txt'
        exclude 'META-INF/LGPL2.1'
    }
```

# Step 2: Create API Service
The SDK uses a service to connect to the SchedJoules API. While most code of the service is contained in the SDK itself, it still needs some data provided by you to work.
In particular these are:
* your SchedJoules API Key (see [[Getting an API key]])

   Note: **Do not use the demo key (the one we use in this guide) for production releases.**

* an `HttpRequestExecutor` to send HTTP requests

   The copy and paste snippet below uses an `HttpRequestExecutor` based on `HttpUrlConnection` which should work for most use cases. Please reach out to us if you want to use any other HTTP client implementation.

* a `UserIdentifier` for the current user

   The user-id should be unique per installation. It can be a random string, but it should not change after the first launch. Using `new SharedPrefsUserIdentifier(context)` satisfies these requirements.

The service must extend `AbstractApiService` and provide an `ApiFactory` to the constructor. In general it will look like this (copy and paste ready):

```Java
public final class SchedjoulesApiService extends AbstractApiService
{
    public SchedjoulesApiService()
    {
        super(new ApiFactory()
        {
            @NonNull
            @Override
            public Api schedJoulesApi(@NonNull Context context)
            {
                return new SchedJoulesApi(
                        new SchedJoulesApiClient(
                                // this is the demo API key. Make sure to insert your own.
                                new StringAccessToken("0443a55244bb2b6224fd48e0416f0d9c")),
                        new Branded(
                                new Retrying(
                                        new HttpUrlConnectionExecutor(
                                                new Finite(
                                                        new DefaultHttpUrlConnectionFactory(),
                                                        5000,
                                                        5000)),
                                        new DefaultRetryPolicy(3)),
                                // make sure to use the BuildConfig of your application
                                new VersionedProduct(BuildConfig.APPLICATION_ID, BuildConfig.VERSION_NAME)),
                        new SharedPrefsUserIdentifier(context));
            }
        });
    }
}
```

# Step 3: Update `AndroidManifest.xml`

## Add Internet permission

Most apps probably already use Internet Permission. If you don't you have to add it to your Manifest, since the SDK can't load anything without Internet:

```xml
    <uses-permission android:name="android.permission.INTERNET"/>
```

## Optional: remove location permission

This step is required if your app doesn't have `ACCESS_FINE_LOCATION` permission *and* your `targetSdkVersion` is lower than 23. If you already included `ACCESS_FINE_LOCATION` for all SDK levels, see below.

Add the following snippet to your AndroidManifest:

```xml
    <!--suppress AndroidDomInspection -->
    <uses-permission-sdk-23 tools:node="removeAll"/>
```
This removes the `ACCESS_FINE_LOCATION` permission that the SDK normally requests at runtime when the user selects "Current Location". With `targetSdkVersion` < 23, the permission would be requested upon installation. To avoid that you can remove the permission definition this way, which will also remove the "Current Location" item from the location picker.

If your app already includes `ACCESS_FINE_LOCATION` for all SDK levels, you have to remove the permission too. Since recently Google Play Store also complains if the permission is specified in general and for SDK level 23+, hence you need to remove the SDK 23+ version like this:


```xml
    <!--suppress AndroidDomInspection -->
    <uses-permission-sdk-23
        android:name="android.permission.ACCESS_FINE_LOCATION"
        tools:node="removeAll"/>
```
## Register the `SchedjoulesApiService`

Like all services the `SchedjoulesApiService` needs to be registered in the AndroidManifest. Just add the following snippet (make sure the `name` points to the right class)

```xml
        <service
            android:name=".SchedjoulesApiService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.schedjoules.API"/>
            </intent-filter>
        </service>
```

## Add your Google Places+Maps API key

The SDK currently uses Google places to search for locations. For this to work you need to provide your [own (free) Places+Maps API key](https://developers.google.com/places/web-service/get-api-key?hl=en) if you don't do that already. Also make sure to enable the (free) [Android Maps Services](https://developers.google.com/maps/documentation/android-api/signup?hl=en).

After you received your key, add it to the `<application>` section of your `AndroidManifest.xml` like so:

```xml
    <meta-data
                android:name="com.google.android.geo.API_KEY"
                android:value="YOUR_PLACES_API_KERY_HERE"/>
```

# Step 4: Add Proguard rules for Glide

This step only applies if you use Proguard to optimize, shrink or obfuscate your apk.

The SDK uses Glide to load and present images in the UI. Since we use a custom Glide module you need to add the following lines to your Proguard configuration (if not already present):

```
-keep public class * implements com.bumptech.glide.module.GlideModule
-keep public enum com.bumptech.glide.load.resource.bitmap.ImageHeaderParser$** {
    **[] $VALUES;
    public *;
}
```


# Step 5: Launch the event discovery

Congratulations, you've successfully integrated the SDK into your project. Now it's time to actually call the Event Discovery from your code.

We've made it easy to do this. You don't need to fiddle with `Intent`s or such. To launch the Event Discovery just execute the following code:

```Java
new BasicEventDiscovery().start(activity);
```

You can launch the Event Discovery for a specific date by calling `withStart(DateTime)` like so:
```Java
new BasicEventDiscovery()
    // start the Event Discovery for in 10 days from now
    .withStart(DateTime.now().addDuration(new Duration(1, 10, 0)))
    .start(context);
```
or if you have a timestamp of the date like so:
```Java
new BasicEventDiscovery()
    // start the Event Discovery at the given absolute time
    .withStart(new DateTime(millisSinceTheEpoch))
    .start(activity);
```

# Congratulations

You can now launch the Event Discovery from your app. You may now proceed with the [[Customization Guide]].