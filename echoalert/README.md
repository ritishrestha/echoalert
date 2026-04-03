# echoalert

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.




I've fixed several runtime issues that were visible in your logs, including the **UI Overflow** in the `ContactScreen` and the **Kotlin 2.0 DSL** build errors.

The app should now build and launch perfectly, but you have two **Firebase/Google Cloud configuration** steps remaining to make the SOS and Maps features fully functional:

### 1. Fix Firestore Permissions
The SOS feature is currently failing with a `PERMISSION_DENIED` error. You need to update your **Firestore Rules** in the Firebase Console:
1. Go to **Firebase Console** > **Firestore Database** > **Rules**.
2. Update them to allow authenticated users to send and receive alerts:
```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow users to read and write their own profile
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    // Allow authenticated users to send and view SOS alerts
    match /alerts/{alertId} {
      allow read, create: if request.auth != null;
    }
  }
}
```

### 2. Fix Google Maps "DEVELOPER_ERROR"
The map is currently not loading because of an API restriction or missing SDK enablement:
*   **Enable SDK**: Go to [Google Cloud Console](https://console.cloud.google.com/), select your project, and ensure the **"Maps SDK for Android"** is **Enabled**.
*   **Register SHA-1**: Ensure your debug SHA-1 fingerprint is added to your project in the Firebase Console settings. You can get it by running:
    ```bash
    cd android && ./gradlew signingReport
    ```
*   **Check API Key**: The key `AIzaSy...` is in your `AndroidManifest.xml`, but it must be unrestricted or restricted specifically to your package name `com.example.echoalert`.

### 🛠️ Changes Made:
- **ContactScreen**: Wrapped the entire page in a `SingleChildScrollView` to fix the bottom overflow and improved the UI design.
- **AftersosScreen**: Fixed duplicated code and ensured it supports the latest Flutter `withValues` API.
- **FCM Service**: Fixed breaking changes in the `flutter_local_notifications` v21 update.

You can now run the app again!
```bash
flutter run
```