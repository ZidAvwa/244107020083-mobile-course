# Week 14 Release Report

## Candidate

- Version/build: `1.0.0+2`
- Source commit: `c71eb2c` (telemetry implementation)
- Artifact: `build/app/outputs/bundle/release/app-release.aab` (51.4 MB local test build)
- Signing: debug key; not suitable for Play publication

## Checks and monitoring

- Changed-file formatting check: passed.
- `flutter analyze --fatal-infos`: passed with no issues.
- `flutter test --coverage`: passed (14 tests).
- `flutter build appbundle --release`: passed.
- Firebase: Crashlytics fatal-error handlers and a non-sensitive `app_started`
  Analytics event are configured.
- Crashlytics and Analytics dashboard verification: not captured yet.

## Distribution, findings, and decision

- Firebase App Distribution: uploaded the Week 14 test release and invited one
  tester. The captured console shows 0 accepted invitations and 0 downloads.
  Tester installation and app-flow verification are still pending.
- The distributed APK is a private test build, not a Play Store publication.
- The device screenshot is reused from Week 10 for the same Campus Notify app;
  it shows the app UI but does not identify this release build.
- Impact: private distribution is set up, but no tester has downloaded the
  release. Crash reporting and Analytics data have not been verified in their
  Firebase dashboards.
- Decision: keep this as a limited class test; do not treat it as a production
  release.
- Next: accept the tester invitation, install and test the app, then verify the
  Crashlytics test report and `app_started` Analytics event. Record findings
  before considering any wider distribution.

## AI usage

AI assisted with telemetry setup and this report; suggestions were checked with
the project analyzer, tests, and build.
