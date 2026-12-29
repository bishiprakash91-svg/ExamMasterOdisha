# ExamMaster Odisha — Android starter project

A native Android Jetpack Compose starter app with:
- Home dashboard and exam categories
- Demo mock test flow with countdown timer
- Multiple-choice questions and score result
- English/Hindi/Odia language selector UI
- Free/Premium presentation (premium is a placeholder, not a payment system)

## Open and run
1. Install Android Studio (stable version) and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Let Gradle sync. Use JDK 17.
4. Run on an Android device or emulator.

## Build an APK
Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Build a Play Store AAB
1. Build > Generate Signed Bundle / APK.
2. Choose Android App Bundle.
3. Create and safely store a release signing key.
4. Build the release bundle. Never share the keystore or passwords.
5. Upload the `.aab` in Google Play Console.

## Important production work still required
This is a functional starter/demo, not a finished commercial service. Before publishing:
- Replace sample questions with licensed, verified, syllabus-specific content.
- Implement real translations for every screen (current selector is a UI starter).
- Add a backend, secure login, cloud question bank, admin dashboard and data backup if required.
- Implement Google Play Billing for digital premium features; do not unlock paid content based only on local UI state.
- Add privacy policy, Data safety disclosures, content rating, app access instructions, support contact and store listing.
- Test on supported devices, accessibility, offline/error states and current Play target API requirements.
- Review Google Play policies and account/testing requirements.

No API keys, payment credentials or user data are included.
