### Q: My buttons appear, but they don't do anything!

This is the most common problem and has several causes. Check them in this order:

1.  **Did you use the Two-Step Build?**
    You *must* use the `buildResourceBundle()` and `buildJsonParam()` methods. Adding everything to `addExtras()` will not work.
    
    ```kotlin
    // CORRECT
    val resourceBundle = builder.buildResourceBundle()
    val jsonParam = builder.buildJsonParam()

    val notification = NotificationCompat.Builder(context, CHANNEL_ID)
        .addExtras(resourceBundle) // Step 1
        .build()
    
    notification.extras.putString("miui.focus.param", jsonParam) // Step 2
    ```

2.  **Did you set the correct `actionIntentType`?**
    When creating your `HyperAction`, you must tell the builder what kind of `PendingIntent` you are using.
    * `1` = `PendingIntent.getActivity()`
    * `2` = `PendingIntent.getBroadcast()`
    * `3` = `PendingIntent.getService()`
    If this number is wrong, the system will try to launch the intent incorrectly and it will fail.

3.  **(For Broadcasts) Is your receiver registered?**
    If you use `actionIntentType = 2`, you *must* register your `BroadcastReceiver` in the `AndroidManifest.xml` and ensure the action string in your `Intent` (e.g., "MY_UNIQUE_ACTION_STRING") *exactly* matches the action string in the manifest's `<intent-filter>`.

### Q: My notification sends, but the island doesn't appear.

The system will only show an island notification if you provide the **minimum required components**. You must set:
1.  A **Panel** style (e.g., `.setBaseInfo(...)` or `.setChatInfo(...)`)
2.  An **Expanded Island** style (e.g., `.setBigIslandInfo(...)` or `.setBigIslandCountdown(...)`)
3.  A **Summary Island** style (e.g., `.setSmallIslandIcon(...)` or `.setSmallIslandCircularProgress(...)`)

If you are missing any one of these three, the system will fall back to a standard Android notification.

### Q: What's the difference between `setContentIntent` and a `HyperAction`?

* `setContentIntent`: This is a standard `NotificationCompat.Builder` method. It handles what happens when the user taps the **main body** of the notification panel in the shade.
* `HyperAction`: This is for creating the **clickable buttons** (with icons, text, or progress) inside the notification panel.

### Q: What's the difference between `setSmallWindowTarget` and an Action?

* `setSmallWindowTarget`: This enables a special Xiaomi feature. It does *not* create a button. It allows the user to **press and drag** the island from the lock screen or home screen to open your app in a small floating window.
* `HyperAction`: This creates a button that the user **taps**.

### Q: My app crashes (or SystemUI crashes) when I update a notification frequently!

This is a known issue. The official Xiaomi HyperIsland implementation is **not always null-safe**. If you send many updates very quickly (e.g., updating a timer every second), you can trigger a null-pointer crash in the Xiaomi SystemUI.

We are constantly working to improve the library to be safer, but some crashes may be unavoidable due to the underlying Xiaomi code.

### Q: The color of my progress button (`isProgressButton = true`) won't change!

We are aware of this. The Xiaomi documentation uses different JSON key names for colors in different places (e.g., `colorProgress` vs. `colorReach`). We are using the keys specified for action buttons, but it appears Xiaomi's implementation may not be honoring them correctly. We are investigating this issue.

### Q: Can I use animation icons like Xiaomi do with their official apps?

Yes, we are currently working on implementing this functionality but it requires more testing and understanding about how Xiaomi handles icons animations.

### Q: Can I update the notification and hyperisland without triggering the system to show it like the first time?

Yes, you will be able, right now we are working on identifying all the required steps for the system to update it correctly.

### Q: Can I pause a timer?

Xiaomi specifies on their own documentation that you will be able to stop any timer, but right now we weren't able to achieve this functionality. We are constantly working on improving the library to support all the functionalities.

### Q: Why my live update notification doesn't work with hyperisland?

Xiaomi implementation of Live updates makes the system display a live update as their own separate component. If you promote the notification to live update the system will not show the hyperisland. You need to use the Xiaomi owns progress step to achieve something similar with the support of hyperisland. Right now we are working on adding the progress step.

Live updates show on the lock screen, but they don't appear on the hyperisland.