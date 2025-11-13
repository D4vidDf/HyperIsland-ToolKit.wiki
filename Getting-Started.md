# Getting Started

This guide will walk you through installing the library and building your first basic HyperIsland notification.

## 1. Add the Dependency

(Instructions to be added once the library is published to Maven Central)

```gradle
implementation("io.github.d4viddf:hyperisland-kit:VERSION")
```
## 2. Check for Support
Before sending any notification, you should always check if the user's device supports HyperIsland.

```Kotlin
import io.github.d4viddf.hyperisland_kit.HyperIslandNotification

if (!HyperIslandNotification.isSupported(context)) {
    // This device doesn't support HyperIsland.
    // Send a standard Android notification instead.
    return
}
```
## 3. Build a Notification (The Two-Step Process)
This is the most critical part of the library. Building a HyperIsland notification requires two steps:

`buildResourceBundle()`: Creates the Bundle containing your PendingIntents (actions) and Icons (pictures). This is passed to `.addExtras()`.

`buildJsonParam()`: Creates the JSON String that describes the layout. This is added to the notification after it is built.

Here is a full example of a basic notification:

```Kotlin
import androidx.core.app.NotificationCompat
import io.github.d4viddf.hyperisland_kit.HyperIslandNotification
import io.github.d4viddf.hyperisland_kit.HyperPicture
import io.github.d4viddf.hyperisland_kit.models.ImageTextInfoLeft
import io.github.d4viddf.hyperisland_kit.models.PicInfo
import io.github.d4viddf.hyperisland_kit.models.TextInfo

// --- 1. Define your resources ---
const val PIC_KEY_APP = "pic.app.icon"
val appPicture = HyperPicture(PIC_KEY_APP, context, R.drawable.ic_my_app_icon)

// Create the builder
val hyperIslandBuilder = HyperIslandNotification
    .Builder(context, "myDemoApp", "My App is running")
    
    // 1. Set the expanded panel (in the notification shade)
    .setBaseInfo(
        title = "App is Running",
        content = "Tap to open",
        pictureKey = PIC_KEY_APP
    )
    
    // 2. Set the expanded island (when you tap the small island)
    .setBigIslandInfo(
        ImageTextInfoLeft(
            picInfo = PicInfo(type = 1, pic = PIC_KEY_APP),
            textInfo = TextInfo(title = "App", content = "Running")
        )
    )
    
    // 3. Set the summary island (the small pill)
    .setSmallIslandIcon(PIC_KEY_APP)
    
    // 4. Add all pictures used
    .addPicture(appPicture)
    
// --- 2. Build the two separate components ---
val resourceBundle = hyperIslandBuilder.buildResourceBundle()
val jsonParam = hyperIslandBuilder.buildJsonParam()

// --- 3. Create the notification ---
val notification = NotificationCompat.Builder(context, YOUR_CHANNEL_ID)
    .setSmallIcon(R.drawable.ic_stat_notification)
    .setContentTitle("App is Running")
    .setContentText("Tap to open.")
    // Add the resource bundle (Actions + Pics) here
    .addExtras(resourceBundle)
    .build()

// --- 4. (CRITICAL) Add the JSON parameter AFTER building ---
notification.extras.putString("miui.focus.param", jsonParam)

// --- 5. Send the notification ---
NotificationManagerCompat.from(context).notify(123, notification)
```