# Grama-Waste Tracker Android App

A ready-to-open Android Studio MVP for the village waste collection tracker idea.

## Features included

- Live Google Map screen
- Moving `Kachara Gaadi` tractor marker using simulated real-time route data
- Arrival alert notification when the tractor is about 5 minutes away
- Blackspot report button that opens the camera and saves a GPS pin locally
- Admin map mode to view reported blackspot pins
- Kannada-first UI labels
- Waste segregation guide for Wet, Dry, and Reject waste

## Install and run on your laptop

1. Install Android Studio from https://developer.android.com/studio
2. Open Android Studio.
3. Click `Open` and select this folder:
   `C:\Users\drushya.hd\Documents\Codex\2026-05-06\android-app-development-using-genai-grama`
4. Wait for Gradle Sync to finish. Android Studio will download dependencies.
5. Create a Google Maps API key:
   - Go to Google Cloud Console.
   - Enable `Maps SDK for Android`.
   - Create an API key.
6. Add the key to `gradle.properties`:

```properties
MAPS_API_KEY=YOUR_REAL_GOOGLE_MAPS_API_KEY
```

7. Connect an Android phone with USB debugging, or start an emulator.
8. Press the green `Run` button in Android Studio.

## Important notes

- The app runs as a student demo using simulated tractor coordinates.
- Blackspot reports are stored only while the app is open.
- To make it production-ready, connect Firebase Realtime Database for tractor coordinates and Firebase Storage/Firestore for blackspot photos.

## Firebase upgrade plan

Use this structure in Firebase Realtime Database:

```json
{
  "tractor": {
    "lat": 12.97160,
    "lng": 77.59460,
    "updatedAt": 1778050000000
  },
  "blackspots": {
    "reportId": {
      "lat": 12.97250,
      "lng": 77.59580,
      "photoUrl": "https://...",
      "status": "OPEN",
      "createdAt": 1778050000000
    }
  }
}
```

Recommended Firebase dependencies to add later:

```gradle
implementation platform('com.google.firebase:firebase-bom:33.8.0')
implementation 'com.google.firebase:firebase-database'
implementation 'com.google.firebase:firebase-storage'
```

Then add `google-services.json` inside the `app/` folder and apply the Google Services Gradle plugin.

