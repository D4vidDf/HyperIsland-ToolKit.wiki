Here is a "cookbook" of examples for building common notification layouts.

**Note:** All examples assume you are using the correct [two-step build process](https://github.com/D4vidDf/HyperIsland-ToolKit/wiki/Getting-Started) (using `buildResourceBundle` and `buildJsonParam`).

## Example 1: Countdown Timer

This shows a timer counting down in the `chatInfo` panel and the `bigIsland`.

```kotlin
val countdownTime = System.currentTimeMillis() + TimeUnit.MINUTES.toMillis(15)
val countdownTimer = TimerInfo(
    timerType = -1, // -1 for countdown
    timerWhen = countdownTime,
    timerTotal = System.currentTimeMillis(),
    timerSystemCurrent = System.currentTimeMillis()
)
val pic = HyperPicture("pic.timer", context, R.drawable.ic_timer)

val builder = HyperIslandNotification
    .Builder(context, "demoApp", "Timer")
    .setChatInfo(
        title = "Pizza in oven",
        timer = countdownTimer,
        pictureKey = "pic.timer"
    )
    .setBigIslandCountdown(countdownTime, "pic.timer")
    .setSmallIslandIcon("pic.timer")
    .addPicture(pic)

// ... build and send notification ...

```

## Example 2: Linear Progress Bar
This adds a progress bar to the bottom of the `chatInfo` panel.

```Kotlin
val pic = HyperPicture("pic.upload", context, R.drawable.ic_upload)

val builder = HyperIslandNotification
    .Builder(context, "demoApp", "Uploading")
    .setChatInfo(
        title = "Uploading file...",
        content = "60% complete",
        pictureKey = "pic.upload"
    )
    .setProgressBar(60, "#007AFF") // Set progress and color
    .setBigIslandInfo(
        ImageTextInfoLeft(...) // A simple info panel
    )
    .setSmallIslandIcon("pic.upload")
    .addPicture(pic)
    
// ... build and send notification ...
```
## Example 3: Circular Progress (Island)
This shows a circular progress bar on the island itself.

```Kotlin
val pic = HyperPicture("pic.download", context, R.drawable.ic_download)

val builder = HyperIslandNotification
    .Builder(context, "demoApp", "Downloading")
    .setChatInfo(
        title = "Downloading...",
        content = "75% complete",
        pictureKey = "pic.download"
    )
    .setBigIslandProgressCircle(
        pictureKey = "pic.download",
        title = "Downloading",
        progress = 75,
        color = "#34C759"
    )
    .setSmallIslandCircularProgress(
        pictureKey = "pic.download",
        progress = 75,
        color = "#34C759"
    )
    .addPicture(pic)
    
// ... build and send notification ...
```
## Example 4: Multi-Action Notification
This shows how to combine multiple buttons (a progress button and a text-only button).

```Kotlin
// --- 1. Define Keys ---
const val ACTION_KEY_STOP = "action.stop"
const val ACTION_KEY_CLOSE = "action.close"
const val PIC_KEY_APP = "pic.app"

// --- 2. Create PendingIntents (Broadcast) ---
val stopIntent = createBroadcastIntent(context, 1, "STOP_ACTION", ...)
val closeIntent = createBroadcastIntent(context, 2, "CLOSE_ACTION", ...)

// --- 3. Create HyperActions ---
val stopAction = HyperAction(
    key = ACTION_KEY_STOP,
    title = null, // Progress button
    context = context,
    drawableRes = R.drawable.ic_stop,
    pendingIntent = stopIntent,
    actionIntentType = 2, // 2 for Broadcast
    isProgressButton = true,
    progress = 40
)

val closeAction = HyperAction(
    key = ACTION_KEY_CLOSE,
    title = "Close", // Text-only button
    pendingIntent = closeIntent,
    actionIntentType = 2, // 2 for Broadcast
    actionBgColor = "#FF3B30"
)

val appPicture = HyperPicture(PIC_KEY_APP, context, R.drawable.ic_app_icon)

// --- 4. Build Notification ---
val builder = HyperIslandNotification
    .Builder(context, "demoApp", "Multi-Action")
    .setChatInfo(
        title = "Multi-Action Demo",
        content = "Stop or Close",
        pictureKey = PIC_KEY_APP,
        // --- Pass BOTH keys here ---
        actionKeys = listOf(ACTION_KEY_STOP, ACTION_KEY_CLOSE)
    )
    .setBigIslandInfo(
        ImageTextInfoLeft(...) // Simple info panel
    )
    .setSmallIslandIcon(PIC_KEY_APP)
    .addAction(stopAction) // Add first action
    .addAction(closeAction) // Add second action
    .addPicture(appPicture)
    
// ... build and send notification ...
```