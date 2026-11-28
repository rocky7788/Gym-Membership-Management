# Gym Membership Management Android Application

A full-stack web and Android application built to digitize commercial gym operations, including member onboarding, subscription and expiry tracking, renewal management, white-label branding, and automated WhatsApp billing receipts and reminders.

## Key Features

- **Member & Subscription Management:** Streamlined member onboarding, plan tracking, and membership expiry/renewal workflows.
- **Real-Time Cloud Sync:** Instant multi-device data synchronization powered by Firebase Realtime Database.
- **Authentication & Access Control:** Secure sign-in and account management via Firebase Authentication.
- **Automated WhatsApp Workflows:** Quick generation of customer fee receipts and renewal reminders via WhatsApp.
- **Configurable White-Label Branding:** Customizable gym branding and header logo (`www/logo.jpeg`) bundled inside the web and Android app.
- **Native Android Packaging:** Wrapped with Capacitor and built in Android Studio (`android/`) for Android deployment.

## Tech Stack

- **Frontend & Web:** HTML5, CSS3, JavaScript (ES6+)
- **Mobile Runtime:** Capacitor, Android Studio, Gradle
- **Backend & Cloud:** Firebase Authentication, Firebase Realtime Database
- **Version Control:** Git, GitHub

## Project Structure

```text
pr factory/
├── android/               # Capacitor Android project & Gradle configuration
├── www/                   # Web app source files (index.html, logo.jpeg, assets)
├── .gitignore             # Ignored build artifacts, dependencies, and secrets
├── capacitor.config.json  # Capacitor configuration (webDir: "www")
├── package.json           # Project scripts and dependencies
└── package-lock.json      # Exact dependency lockfile
