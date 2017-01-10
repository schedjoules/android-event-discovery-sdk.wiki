This page lists all options you have to customize the Event Discovery experience using this SDK.

# Custom color scheme

By default the SDK uses the SchedJoules primary and accent colors. However, you can easily override them with your own by overriding these colors in your `values/colors.xml` file

```xml
    <!-- SchedJoules Event Discovery customization -->
    <color name="schedjoules_colorPrimary">@color/colorPrimary</color>
    <color name="schedjoules_colorPrimaryDark">@color/colorPrimaryDark</color>
    <color name="schedjoules_colorAccent">@color/colorAccent</color>
```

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