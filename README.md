# Sorriso24H — Client Application

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

A mobile client for an academic dental emergency assistance platform, developed with Flutter and Firebase.

## Overview

Sorriso24H explores how mobile technology could support communication between users and dental care professionals during urgent situations. This repository contains the client application, whose entry screen lets the user begin reporting an emergency.

## Technical scope

- Mobile interface for initiating an emergency report.
- Firebase initialization and camera integration at application startup.
- Dependencies for authentication, cloud data storage and file storage.
- Device capabilities including camera access, image selection, maps, location and permissions, as declared in the application dependencies.

These integrations support the project concept; their complete end-to-end behavior depends on the corresponding configuration and services.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Flutter / Dart | Mobile interface and application logic |
| Firebase Core | Firebase initialization |
| Firebase Auth | Authentication integration |
| Cloud Firestore | Cloud database integration |
| Firebase Storage | File storage integration |
| Google Maps Flutter / Geolocator | Maps and device location |
| Camera / Image Picker | Image acquisition |

## Project structure

```text
.
├── android/             # Android platform project
├── ios/                 # iOS platform project
├── lib/                 # Flutter application source
│   └── main.dart        # Initialization and entry screen
├── test/                # Test directory
└── pubspec.yaml         # Dependencies and SDK constraints
```

## Getting started

Requirements: Flutter with a compatible Dart SDK (the project declares Dart >=3.0.1 and <4.0.0), an Android emulator or device with camera support, Git and an appropriately configured Firebase project.

```bash
git clone https://github.com/B1lue/sorriso24hcliente.git
cd sorriso24hcliente
flutter pub get
```

Review the Firebase configuration for your target platform, configure a suitable test Firebase project and any required Google Maps API key, and grant the required device permissions. Do not reuse credentials for services you are not authorized to access.

```bash
flutter run
```

The application expects an available camera at startup. Older dependencies may need a compatible Flutter SDK or migration before the project builds.

## Project status and future improvements

Academic prototype, not a live emergency response service. Potential improvements include documented environment setup, stronger input validation, error handling for unavailable device capabilities, accessibility and automated tests.

Use synthetic data during development and demonstrations. Real health information requires appropriate privacy, access-control and security measures.
