# StudyHive – Code Drop

This bundle contains Flutter UI + Firebase services + Cloud Functions to implement the core features of StudyHive:
- Phone auth (OTP), stay signed in, profile edits
- Hive: upload/download study materials
- Quizzes: manual builder + AI generator (Cloud Function)
- Challenges: weekly goals, study timer & sessions
- Friends: search & friend requests
- Feed: motivation posts with likes & saves
- Feedback, notifications, theme toggle

## How to use

1) **Merge with your existing Flutter project**
   - Copy the `lib/`, `firebase/`, and `functions/` folders into your project.
   - Ensure you already have `firebase_options.dart` (FlutterFire configured).

2) **Dependencies**
   ```bash
   flutter pub get
   ```

3) **Firebase Rules**
   ```bash
   firebase deploy --only firestore:rules,storage:rules
   ```

4) **Cloud Functions**
   - Set an API key for Gemini (optional; otherwise the function returns a mock quiz).
   ```bash
   cd functions
   npm i
   export GEMINI_API_KEY=YOUR_KEY
   npm run build
   firebase deploy --only functions
   ```

5) **Run the app**
   ```bash
   flutter run
   ```

## Notes
- Phone auth uses OTP. "Stay signed in" is handled by Firebase Auth persistence by default.
- FCM tokens are expected in `users/{uid}/private/fcm` document with field `token`. Make sure to save device token on app start (you can extend `NotificationService` to write it).
- Adjust Firestore/Storage rules to your sharing model.
- The AI quiz function tries to parse JSON from Gemini. If no key is set, it returns a mock quiz.
- The UI uses Material 3, rounded cards, icons, and Google Fonts for a friendly design.
- This code aligns with the functional requirements in your PDF (registration/login, materials CRUD, quizzes, challenges, friends, notifications, feedback, themes).

Generated on 2025-08-23T08:03:03.467194
