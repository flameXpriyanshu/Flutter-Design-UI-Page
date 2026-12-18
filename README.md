<h1 align="center">Flutter Design UI Page</h1>

<p align="center">
  A social media profile page UI built with Flutter.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Status-UI%20Prototype-orange" alt="Status: UI prototype">
</p>

---

## Overview

This project is a front-end design exercise in Flutter. It recreates a social media style profile screen with an app bar, profile statistics and a feed of image posts. All content is static placeholder data, with no backend or authentication.

## Screenshot

<p align="center">
  <img src="https://user-images.githubusercontent.com/103518761/204960032-5b2f9507-be5b-468a-b6d6-25e9e686be9a.png" alt="Profile page" width="320">
</p>

## Features

- Custom app bar with a search icon
- Profile section showing posts, followers and following counts
- Feed of image posts with like and comment icons
- Reusable widgets for the app bar, profile, posts and shared styles

## Tech Stack

| Component | Version |
|---|---|
| Flutter | Stable channel (the project was created with the Dart 2.12 era SDK) |
| Dart SDK constraint | `>=2.12.0 <3.0.0` |
| cupertino_icons | ^1.0.2 |
| App version | 1.0.0+1 |

## Project Structure

```
.
├── main.dart         # App entry point (UiApp)
├── appBar.dart       # Custom app bar (MyAppBar)
├── profile.dart      # Profile header and stats (Profile)
├── post.dart         # Posts section (MyPosts)
├── singlePost.dart   # Single post card (singlePost)
├── myStyle.dart      # Shared text styles
└── pubspec.yaml      # Dependencies and metadata
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- An Android emulator, iOS simulator or a connected device

### Run

```bash
git clone https://github.com/flameXpriyanshu/Flutter-Design-UI-Page.git
cd Flutter-Design-UI-Page
flutter pub get
flutter run
```

### Known setup notes

- The Dart files currently sit in the repository root. Flutter expects them in a `lib/` folder, so move them there before running.
- The posts reference `assets/maskneon.jpg` and `assets/neondeath.jpg`. Add your own images with these names, then declare the `assets/` folder under the `flutter:` section of `pubspec.yaml`.
- The SDK constraint `<3.0.0` is outdated. Change it to `>=2.12.0 <4.0.0` to work with current Flutter versions.

## Roadmap

- Move source files into `lib/` and add the missing assets
- Update the SDK constraint and dependencies to current versions
- Add more screens and navigation

## Contributing

Suggestions and improvements are welcome. Please open an issue to discuss a change before submitting a pull request.

## License

No license has been added to this repository yet. Add a `LICENSE` file (for example MIT) if you want others to reuse the code.
