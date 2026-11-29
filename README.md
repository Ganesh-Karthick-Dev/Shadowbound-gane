# Shadowbound

**A dark-fantasy dungeon adventure.**

Shadowbound is an Android-focused rebrand and development project built on the open-source Flutter game foundation of [Darkness Dungeon](https://github.com/RafaelBarbosatec/darkness_dungeon).

> **Development status:** Pre-release. Android debug build has been installed and manually tested on a physical device. The game is not yet published on Google Play.

## Current Android identity

- App name: Shadowbound
- Android application ID: `com.ganeshkarthick.shadowbound`
- Staging application ID: `com.ganeshkarthick.shadowbound.dev`
- Visual direction: dark fantasy, gothic environments and violet magical effects

## Build locally

This repository uses Flutter and a Dart workspace. The Flutter SDK version is specified in `.fvmrc`.

```bash
flutter pub get
flutter build apk --debug --no-tree-shake-icons --flavor staging
```

The staging debug APK is generated at:

```
build/app/outputs/flutter-apk/app-staging-debug.apk
```

A GitHub Actions workflow is configured at `.github/workflows/shadowbound-android-debug.yml` to validate and build the staging debug APK.

## Release readiness

Before a public commercial release, the project still needs:

- Final original Shadowbound artwork, app icon and store screenshots.
- A complete review of third-party code, fonts, images, sound effects and music licenses, including commercial-use permissions.
- Privacy and data-safety review, plus a privacy policy if required by the app's data practices.
- Release signing configuration and a production Android App Bundle (AAB).
- Device testing, performance checks and Google Play policy compliance.
- Google Play Console registration and any required testing track.

Do not treat the current debug build as a production release.

## Credits and licensing

This project is based on the open-source [Darkness Dungeon](https://github.com/RafaelBarbosatec/darkness_dungeon) project. Original project authors and copyright notices are retained in [LICENSE](./LICENSE).

The repository's MIT license applies subject to its terms. It does not automatically establish the commercial-use rights of every bundled third-party asset or dependency. Asset and dependency provenance must be checked before distribution or monetization.

## License

See [LICENSE](./LICENSE).
