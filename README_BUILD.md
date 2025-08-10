Daily Rewards Quiz Ak - Build & Upload Guide

1. Install Flutter & Android SDK.
2. Create Firebase project and add Android app with package id `com.aadilakalam.dailyrewardsquiz`.
3. Download `google-services.json` and place into `android/app/`.
4. Update `lib/constants.dart` AdMob and admin placeholders.
5. Run `flutter pub get`.
6. Test on device: `flutter run`.
7. Build release AAB: `flutter build appbundle --release`.
8. Use Google Play Console to upload AAB, set content rating, privacy policy URL, and screenshots.
