# Walkthrough - Experiment 2: Activity Lifecycle

I have successfully implemented the Android Activity Lifecycle methods in `MainActivity.kt`.

## Changes Made

### [MainActivity.kt](file:///C:/Users/santh/AndroidStudioProjects/MyApplication/app/src/main/java/com/example/myapplication/MainActivity.kt)

- Added overrides for all major lifecycle methods: `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onRestart`, and `onDestroy`.
- Each method now includes:
    - A **Logcat** message with the tag `LifecycleDemo`.
    - A **Toast** message for visual feedback on the device/emulator.

```kotlin
override fun onStart() {
    super.onStart()
    Log.d(TAG, "onStart called")
    Toast.makeText(this, "onStart called", Toast.LENGTH_SHORT).show()
}
```

## How to Verify

1. **Run the app** on an emulator or physical device.
2. **Observe Toasts**: You should see "onCreate called", "onStart called", and "onResume called" sequentially as the app opens.
3. **Check Logcat**: Filter by `LifecycleDemo` to see the method execution order.
4. **Test Lifecycle States**:
    - Press the **Home** button: `onPause` -> `onStop`.
    - **Reopen** the app: `onRestart` -> `onStart` -> `onResume`.
    - Press the **Back** button: `onPause` -> `onStop` -> `onDestroy`.

> [!TIP]
> Use the "Logcat" tab in Android Studio and search for `LifecycleDemo` to see the logs clearly.
