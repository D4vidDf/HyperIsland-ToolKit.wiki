Making buttons work in HyperIsland is the most complex part. It requires three things:
1.  A `HyperAction` object containing your `PendingIntent`.
2.  The `actionKeys` list in `setChatInfo` or `setBaseInfo` to make the button appear.
3.  The correct two-step build process (`buildResourceBundle` + `buildJsonParam`).

This guide explains how to create the `HyperAction` correctly.

## The `HyperAction` Class

The `HyperAction` tells the builder *what* to do when a button is clicked. You create it and pass it to the builder using `.addAction()`.

The most important parameter is **`actionIntentType`**:
* **`1`** = `PendingIntent.getActivity()`
* **`2`** = `PendingIntent.getBroadcast()`
* **`3`** = `PendingIntent.getService()`

You **must** provide the correct type for your `PendingIntent`, or it will not fire.

### 1. Icon Buttons (Type 0)

This creates a standard button with an icon and (optionally) text.

```kotlin
// Create the PendingIntent
val openAppIntent = PendingIntent.getActivity(
    context, 0, Intent(context, MainActivity::class.java),
    PendingIntent.FLAG_IMMUTABLE
)

// Create the HyperAction
val appOpenAction = HyperAction(
    key = "my_app_open_key",
    title = "Open App",
    context = context,
    drawableRes = R.drawable.ic_open_in_new, // Your icon
    pendingIntent = openAppIntent,
    actionIntentType = 1 // 1 for Activity
)
```

### 2. Text-Only Buttons (Type 2)

This creates a button with only text. The builder automatically handles the placeholder icon.

```Kotlin
// Create the PendingIntent
val closeIntent = PendingIntent.getBroadcast(
    context, 1, Intent(context, MyReceiver::class.java).setAction("CLOSE_ACTION"),
    PendingIntent.FLAG_IMMUTABLE
)

// Create the HyperAction
val closeAction = HyperAction(
    key = "my_close_key",
    title = "Close", // The text to show
    pendingIntent = closeIntent,
    actionIntentType = 2, // 2 for Broadcast
    actionBgColor = "#FF3B30" // Optional: set a background color
)
```
### 3. Progress Buttons (Type 1)

This creates a button with a circular progress ring. The `title` is ignored.

```Kotlin
// Create the PendingIntent
val stopIntent = PendingIntent.getBroadcast(
    context, 2, Intent(context, MyReceiver::class.java).setAction("STOP_ACTION"),
    PendingIntent.FLAG_IMMUTABLE
)

// Create the HyperAction
val stopAction = HyperAction(
    key = "my_stop_key",
    title = null, // Title is ignored for progress buttons
    context = context,
    drawableRes = R.drawable.ic_stop, // Your icon
    pendingIntent = stopIntent,
    actionIntentType = 2, // 2 for Broadcast
    isProgressButton = true, // This makes it a progress button
    progress = 40,
    progressColor = "#FFC700"
)
```

## Using a BroadcastReceiver
For any action that doesn't just open your app, you must use a BroadcastReceiver.

1. **Create your Receiver:**

```Kotlin
class NotificationActionReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        // Your logic here
    }
}
```
2. **Register it in** `AndroidManifest.xml`:

```XML
<receiver
    android:name=".NotificationActionReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="MY_UNIQUE_ACTION_STRING" />
    </intent-filter>
</receiver>
```