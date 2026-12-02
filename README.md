# JerseyHub 2.0

JerseyHub 2.0 is a Kotlin Android app for browsing jerseys. It includes sign-up and login screens and an admin interface for managing jersey records.

## Technology

- Kotlin and Jetpack Compose for the Android UI
- Firebase Authentication for sign-in and registration
- Firebase Realtime Database for app data

## Run locally

1. Open the repository in Android Studio and install Android SDK 35 if prompted.
2. Create a development Firebase project and register an Android app with the application ID `com.example.jerseyhub20`.
3. Enable Email/Password in Firebase Authentication and configure a Realtime Database for development. Use database rules appropriate for your test accounts.
4. Download your Firebase project's `google-services.json` and place it in the `app/` directory.
5. Sync Gradle and run the `app` configuration on an emulator or device running Android 7.0 (API 24) or later.

The app uses your Firebase project when run with its configuration. Use test accounts and sample jersey records for local development.
