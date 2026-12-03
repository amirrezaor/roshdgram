# RoshdGram

Independent messaging app starter. Android build target: **arm64-v8a only**.

## Current implementation
- Access-code onboarding (60-character user codes, 70-character owner code)
- One-time code redemption through a Supabase Edge Function
- Username and display-name registration
- Supabase anonymous session persistence on the device
- Persian-first Flutter UI

The current milestone implements onboarding and profile creation. Chat delivery, file transfer, and full admin screens are not yet implemented.

## Backend
Supabase project: configure the app with the public project URL and publishable key. Never put a Supabase service-role/secret key in the mobile app.

Enable **Anonymous Sign-Ins** in Supabase Authentication settings before testing. Anonymous accounts are device-bound: uninstalling the app, clearing its data, or losing the device can make the account unrecoverable unless account recovery is added.

## Build
```bash
flutter pub get
flutter build apk --release --target-platform android-arm64 \
  --dart-define=SUPABASE_URL=https://oebghdluwthxfbrjfqgh.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
```

GitHub Actions builds the ARM64 APK on pushes to `main` and publishes it as a workflow artifact.

## Security
Plaintext access codes are distributed privately and must never be committed to this public repository. Only SHA-256 hashes are stored in the database.
