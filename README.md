# Cov-Cam for Android

Cov-Cam is a Java Android prototype that combines on-device audio event classification with readings from a Bluetooth Low Energy pulse oximeter. The audio pipeline uses TensorFlow Lite and a bundled YAMNet model.

## Code guide

- `MainActivity.java` connects the audio classifier and Bluetooth readings to the app screens.
- `BluetoothScanService.java` and `BloodOximeterDeviceService.java` handle device discovery and communication.
- `app/src/main/assets/` contains the audio model used by the prototype.

## Local setup

Open the project in Android Studio with the checked-in Gradle wrapper. A physical Android device with a microphone is needed to try the audio flow. The readings flow requires a compatible BLE oximeter. Android may request permissions for microphone and Bluetooth access.

The original app targets Android SDK 28. Build compatibility, hardware compatibility, and classification performance have yet to be reverified. This is historical prototype code for demonstration.
