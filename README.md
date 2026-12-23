# EssenYemek

A Flutter app for ordering weekly meal kits, with Firebase behind it. It is a prototype and was not released.

## What works

- Sign-up and sign-in with e-mail, Google or Apple
- Choosing diet preferences and allergens
- Browsing meals, with details for each meal
- Building a weekly plan and creating an order from it
- Order history with a status for each order
- Editing the profile and deleting the account

The interface is in Turkish.

## What is missing

- There is no payment step.
- There is no admin panel. Meals are added with a script.
- Tests cover the services and a few widgets. Most screens have none.
- The Firestore rules were written for a prototype and need a review before real use.

## Running it

You need Flutter and your own Firebase project with Authentication and Firestore turned on.

```bash
git clone https://github.com/esN2k/EssenYemek.git
cd EssenYemek
flutter pub get
dart pub global activate flutterfire_cli
flutterfire configure --project=your-firebase-project-id
flutter run
```

`flutterfire configure` creates `lib/firebase_options.dart` and the platform files. They are in `.gitignore`.

`lib/scripts/seed_database.dart` adds 33 sample meals. The current rules block creating meals from a client, so allow it in your own test project while you run the script:

```bash
flutter run lib/scripts/seed_database.dart
```

## Tests

```bash
flutter test
flutter test integration_test/     # needs a device or emulator
```

## Where things are

- `lib/sayfalar/`: screens
- `lib/backend/`: plan, order and meal services, and the Firestore models
- `lib/bilesenlercomp/`: shared widgets
- `firebase/`: Firestore rules and indexes
- `docs/`: architecture and data model

The project started in FlutterFlow and continued as code.

## License

All rights reserved.
