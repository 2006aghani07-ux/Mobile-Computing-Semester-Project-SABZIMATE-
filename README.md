# Mobile-Computing-Semester-Project-SABZIMATE-
# SabziMate

**Your Shop. Your Hisab. Your SabziMate.**

SabziMate is a khata (ledger) app for vegetable and fruit shops, built with Flutter and Firebase. It supports English and Urdu.

## Features

- Email/password and Google sign-in, with email verification
- Sales, udhar (customer credit) and payments
- Customer records and balances
- Purchases and suppliers
- Expenses and waste tracking
- Stock and daily prices
- Voice entry
- Reports, including a monthly report
- Phone notifications: daily summary, payment reminders, low stock, monthly report
- Search, shop and personal profiles, backup and restore
- Records saved on the phone and synced to Cloud Firestore

## Technology

| Part | Used |
|---|---|
| App | Flutter, Dart |
| Login | Firebase Authentication |
| Cloud database | Cloud Firestore |
| Local storage | shared_preferences |
| Voice | speech_to_text, built-in parser (Gemini optional) |

## Requirements

- Flutter with Dart 3.14.2 or newer
- Android phone with USB debugging enabled
- Internet for the first build and for sign-in

## Run on an Android phone

```
flutter pub get
flutter devices
flutter run --release
```

## Firebase setup (only for a new Firebase project)

1. Add an Android app and place `google-services.json` in `android/app/`.
2. Update `lib/firebase_options.dart` to match.
3. Enable Email/Password and Google sign-in, and create a Firestore database.
4. Add the SHA-1 of your signing key in Firebase.
5. Publish the rules: `firebase deploy --only firestore:rules`

## Project structure

- `lib/core` - models, services, sync, notifications, translations
- `lib/features` - one folder for each area of the app
- `lib/shared/widgets` - reusable widgets
- `test` - automated tests
- `firestore.rules` - database access rules

## Testing


flutter analyze
flutter test

## Security

Do not share `android/key.properties` or the `.jks` keystore, and do not upload them to GitHub.
