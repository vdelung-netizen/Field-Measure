Field Measure
Field Measure is an Android ARCore app for quick field measurement estimates. It uses a live AR camera view, detected real-world surfaces, feature points, anchors, and ARCore hit testing to estimate the distance between two points.

Created by Vernon DeLung
Created on May 2, 2026

What It Does
Field Measure lets you line up a center crosshair with a real-world point, press Set Point, move the phone to another point, and press Set Point again. The app draws the measurement in AR and displays the result in feet and inches rounded to the nearest 1/8 inch.

This is intended for field estimates and rough layout checks. Critical dimensions should always be verified with a tape measure, laser, or other calibrated measuring tool.

Features
Live ARCore camera view
Center crosshair aiming
Set Point button placement
Point A and Point B AR anchors
Live distance preview from Point A to the crosshair before Point B is locked
AR measurement line between points
Feet/inches display rounded to nearest 1/8 inch
Tracking status indicator
Reset measurement
Save measurement with note and screenshot
Saved measurement history
Instructions page
About page
Custom launcher icon
How It Works
Open Field Measure.
Press Start Measuring.
Move the phone slowly so ARCore can scan the area.
Aim the center crosshair at the first point.
Press Set Point.
Move the phone toward the second point.
Watch the live distance update at the top of the screen.
Aim the crosshair at the second point.
Press Set Point again to lock the final measurement.
Use Reset to start over or Save to store the measurement.
Accuracy Notice
Field Measure gives AR-based estimated measurements. ARCore estimates 3D positions using camera tracking, motion sensors, detected planes, feature points, and device movement. Measurements can drift or vary depending on lighting, texture, distance, surface quality, and phone hardware.

For best results:

Move slowly.
Use good lighting.
Scan the area first.
Aim at visible textured surfaces.
Avoid shiny glass, mirrors, and blank walls.
Keep both points on the actual object surface.
Verify critical dimensions manually.
Technology
Kotlin
Android SDK
ARCore Android SDK
OpenGL ES rendering
Minimum SDK: 24
Package: com.example.fieldmeasure
ARCore Requirement
Field Measure requires an ARCore-capable Android device. A normal Android emulator is not recommended for testing this app because ARCore needs real camera motion, sensor data, and physical-world tracking.

The manifest declares:

Camera permission
AR camera hardware requirement
ARCore required metadata
Build Instructions
Open the project in Android Studio:

D:\Android\AndroidStudioProjects\FieldMeasure
Or build from PowerShell:

cd D:\Android\AndroidStudioProjects\FieldMeasure
$env:JAVA_HOME='D:\Android\Android Studio\jbr'
.\gradlew.bat assembleDebug
The debug APK will be created at:

app\build\outputs\apk\debug\app-debug.apk
Project Structure
com.example.fieldmeasure
├── MainActivity.kt
├── MeasureActivity.kt
├── SavedMeasurementsActivity.kt
├── InstructionsActivity.kt
├── AboutActivity.kt
├── ar
│   ├── ArMeasureView.kt
│   ├── ArSessionManager.kt
│   ├── BackgroundRenderer.kt
│   ├── LineRenderer.kt
│   ├── MeasurementRenderer.kt
│   ├── PointRenderer.kt
│   └── ShaderUtil.kt
├── data
│   └── MeasurementStore.kt
├── model
│   └── MeasurementModels.kt
├── ui
│   ├── BlueprintBackgroundView.kt
│   ├── CrosshairView.kt
│   └── Ui.kt
└── util
    ├── DistanceUtils.kt
    ├── FractionUtils.kt
    └── ScreenshotUtils.kt
Current Version
This first version focuses on straight-line AR measurements:

Set Point A
Preview live distance to crosshair
Set Point B
Display feet/inches
Reset
Save
Future additions could include chain measuring, area measuring, export, job names, room names, gallery saving, flashlight controls, and horizontal/vertical-only measurement modes.
