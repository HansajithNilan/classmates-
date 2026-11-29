# Classmates

Classmates is a Flutter mobile application for homeschooling parents and carers. It brings community support, educational experiences, weekly planning, learning resources, and progress tracking together in one accessible place.

## Features

- Secure email, Google, and Apple authentication through Firebase Authentication
- Community feed for questions, advice, replies, and parent-to-parent support
- Connection codes for adding known parents and carers
- Curated educational experiences with category and age filters
- Saved experiences and direct scheduling into a family plan
- Weekly timetable for subjects, recurring activities, and upcoming events
- Subject-based learning resources with PDF preview, save, and download support
- Homeschooling guidance covering learning styles, planning, wellbeing, progress, and legal topics
- Parent profiles with recorded experiences and supporting attachments
- Premium subscriptions, purchase restoration, and subscription management through RevenueCat
- Community guidelines, reporting tools, privacy controls, and meetup safety guidance

## Screenshots

<p align="center">
  <img src="screenshots/IMG_6487.PNG" alt="Classmates experiences screen" width="30%" />
  <img src="screenshots/IMG_6484.PNG" alt="Classmates resources introduction" width="30%" />
  <img src="screenshots/IMG_6490.PNG" alt="Classmates profile screen" width="30%" />
</p>

## Technology Stack

- **Framework:** Flutter and Dart
- **Backend:** Firebase Authentication, Cloud Firestore, and Firebase Storage
- **Authentication:** Email/password, Google Sign-In, and Sign in with Apple
- **Subscriptions:** RevenueCat (`purchases_flutter`)
- **Documents:** PDF preview and file download support
- **Local storage:** Shared Preferences
- **UI:** Material Design and Google Fonts

## Project Structure

```text
lib/
├── main.dart                 # Application entry point
├── screens/
│   ├── onbarding/           # Splash, onboarding, sign-up, and login
│   ├── Home/                # Community feed and conversations
│   ├── Experiences/         # Discovery and experience details
│   ├── Timetable/           # Family plan and subject progress
│   ├── Resources/           # Subject resources and PDF viewer
│   └── Profile/             # Profile, connections, and settings
├── services/                # Authentication, profile, and purchase services
└── widgets/                 # Shared dialogs, messages, and UI components
```

## Prerequisites

Before running the project, install and configure:

- Flutter SDK compatible with Dart `^3.12.0`
- Android Studio or Xcode
- A Firebase project with Authentication, Firestore, and Storage enabled
- Google and Apple identity-provider configuration for social sign-in
- A RevenueCat project with a `premium` entitlement for subscription features

Confirm the local Flutter environment is ready:

```bash
flutter doctor
```

## Installation

1. Clone the repository and enter the project directory.

   ```bash
   git clone <repository-url>
   cd classmates-
   ```

2. Install Flutter dependencies.

   ```bash
   flutter pub get
   ```

3. Add the Firebase configuration files for your project:

   - Android: `android/app/google-services.json`
   - iOS: `ios/Runner/GoogleService-Info.plist`

4. Configure the RevenueCat Android and iOS public SDK keys in `lib/services/revenue_cat_service.dart`.

5. Run the application on a connected device or simulator.

   ```bash
   flutter run
   ```

> Subscription functionality is initialized only on Android and iOS. A physical device is recommended when testing purchases and platform sign-in flows.

## Firebase

The repository includes Firestore and Storage security rules. Deploy them with the Firebase CLI after selecting the correct Firebase project:

```bash
firebase use <project-id>
firebase deploy --only firestore:rules,storage
```

Ensure the required Firebase Authentication providers are enabled in the Firebase console before testing sign-in.

## Testing and Code Quality

Run the automated test suite:

```bash
flutter test
```

Run static analysis and format checks:

```bash
flutter analyze
dart format --output=none --set-exit-if-changed lib test
```

## Building

Create production builds with Flutter's standard build commands:

```bash
flutter build appbundle   # Android Play Store bundle
flutter build ipa         # iOS archive
```

Release signing, Firebase credentials, store listings, and subscription products must be configured for the target environment before distribution.

## Security

- Do not commit private service-account credentials, signing keys, or environment secrets.
- Firebase client configuration files identify the project but must still be paired with restrictive Firestore and Storage rules.
- RevenueCat public SDK keys may be used by the client; secret API keys must remain on a trusted server.
- Review and test the included security rules before deploying to production.

## Developer

Developed by **Nilan Hansajith**<br>
Full-Stack Web & Mobile App Developer

## License

This project is proprietary. All rights reserved.
