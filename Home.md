MultiButton is button library for Android. This library provides multiple button styles and is written all in Kotlin.

 * Easy to use
 * Lightweight
 * Customizable
 * Material Design

# Button Designs
Here are the available button designs and their Wiki pages:

 * Speed Dial Button -[Wiki page](https://github.com/rmayobre/MultiButton/wiki/Expandable-Floating-Action-Button)
 * Floating action button (FAB) - [Wiki page](https://github.com/rmayobre/MultiButton/wiki/Floating-Action-Button)
 * Expandable floating action button - [Wiki page](https://github.com/rmayobre/MultiButton/wiki/Speed-Dial-Button)

# Examples
XML example code
```xml
<com.multibutton.library.speeddial.SpeedDial
    android:id="@+id/speedDialButton"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:collapsedIcon="@drawable/ic_add_white"
    app:expandedIcon="@drawable/ic_add_white"
    app:collapseAnim="@anim/fab_rotate_backward"
    app:expandAnim="@anim/fab_rotate_forward"
    app:showAnim="@anim/fab_slide_up"
    app:hideAnim="@anim/fab_slide_down"/>
```
Kotlin example code
```kotlin
val button: SpeedDial = findViewById<SpeedDial>(R.id.speedDialButton).apply {

    /* Builder style design. */

    addAction(
        SpeedDialAction.Builder(context)
            .setId(R.id.button1)
            .setImage(R.drawable.ic_android_white)
            .setLabel("button 1")
            .setShowAnimation(R.anim.fab_fade_in)
            .setHideAnimation(R.anim.fab_fade_out)
            .build())
    addAction(
        SpeedDialAction.Builder(context)
            .setId(R.id.button2)
            .setImage(R.drawable.ic_android_white)
            .setLabel("button 2")
            .setShowAnimation(R.anim.fab_fade_in)
            .setHideAnimation(R.anim.fab_fade_out)
            .build())
}
```