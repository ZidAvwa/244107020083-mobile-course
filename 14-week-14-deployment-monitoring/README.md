# Week 14 - Deployment and Monitoring

This project prepares Campus Notify beta build `1.0.0+2` and configures Firebase
Crashlytics and Analytics for release monitoring.

## Validate and build

Run in this directory:

```powershell
flutter pub get
dart format --output=none --set-exit-if-changed lib/main.dart lib/features/notifications/presentation/pages/debug_page.dart
flutter analyze --fatal-infos
flutter test --coverage
flutter build appbundle --release
```

The AAB is written to
`build/app/outputs/bundle/release/app-release.aab`. The current Android release
variant uses the debug signing configuration, so this artifact is for testing
only and must not be published to Google Play.

## Firebase monitoring

Android Firebase configuration is read from
`android/app/google-services.json`; Google Analytics must also be enabled for
the Firebase project. Startup reports uncaught Flutter and asynchronous errors
to Crashlytics and records a non-sensitive `app_started` Analytics event.

On a debug Android/iOS build, open **Debug** and tap **Send test crash** to
verify fatal crash reporting on a test device. Restart the app, then check the
Crashlytics dashboard. Never trigger this on a release build or a user's device.

## Beta distribution and evidence

Use the Play Console **Internal testing** track and share its opt-in link only
with testers. If Play Console access is unavailable, Firebase App Distribution
is a private alternative. Record the actual build, device/OS, test results,
findings, and distribution evidence in [docs/release-report.md](docs/release-report.md).
Do not claim a dashboard report or distribution that was not verified.

## Evidence to capture

Save actual screenshots in `screenshots/` using these names. Embed the captures
in this README as shown below. Do not upload the debug-signed AAB to Google Play.

- `week14-formatting.png` - formatting check output.
- `week14-analysis.png` - analyzer result.
- `week14-tests.png` - test result showing all 14 tests passed.
- `week14-aab-build.png` - successful AAB build and output path.
- `week14-device-test.png` - Campus Notify running on an Android device
  (reused from the same app's Week 10 evidence).
- `week14-distribution.png` - Firebase App Distribution release and tester
  status.

The distribution screenshot shows one tester invited, with zero accepted
invitations or downloads so far. The app has not yet been verified on a
tester's device. Crashlytics and Analytics dashboard screenshots can be added
after those events have been verified; see the release report for current
limitations.

![Dart formatting check](./screenshots/week14-formatting.png)

![Flutter analyzer result](./screenshots/week14-analysis.png)

![Flutter test results](./screenshots/week14-tests.png)

![Successful Android App Bundle build](./screenshots/week14-aab-build.png)

![Campus Notify running on an Android device](./screenshots/week14-device-test.png)

![Private beta distribution evidence](./screenshots/week14-distribution.png)
