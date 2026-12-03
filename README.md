# WhatsApp Contact Saver (Android)

A Kotlin + Jetpack Compose Android app that listens for message notifications from WhatsApp (`com.whatsapp`) and WhatsApp Business (`com.whatsapp.w4b`), then adds eligible new senders to the device Contacts provider.

## Behavior

- Listens only to the two selected WhatsApp package names, and each app can be enabled/disabled separately.
- Requires the user to grant Android Notification Access and Contacts read/write permission.
- Skips notification group summaries, notifications marked as group conversations, and notifications with a MessagingStyle conversation title (commonly group chats). Only message-category or MessagingStyle notifications are considered.
- Checks Contacts by phone number first when a number is exposed; it also checks exact display-name matches when a clear name is exposed. Existing matches are left untouched.
- Saves a clear sender display name when one is available. If the notification only exposes a phone number or an unknown label, it saves `Cus N` and attaches the number if available. For an eligible message notification with no usable sender details, fallback can be a name-only `Cus N` entry; this is best-effort and does not verify identity.
- Uses a 40-second in-memory cooldown by notification/thread key and provider lookups to reduce duplicates. The counter is persisted in app-private SharedPreferences and advances only after a contact insertion succeeds.
- Shows the local save log, with dialer, WhatsApp chat, rename and CSV export actions. Rename updates the created raw contact and the local log.

## Build in Android Studio

Minimum supported Android version is Android 9 (API 28). The project includes the Gradle 8.7 wrapper.

1. Open this `whatsapp-contact-saver` folder in a recent Android Studio version.
2. Use JDK 17 and install Android SDK Platform 35 (the project uses Android Gradle Plugin 8.6.1).
3. Allow Gradle sync to download dependencies.
4. Select the `app` run configuration and run on an Android phone or emulator. For real WhatsApp notifications, install WhatsApp and/or WhatsApp Business on the test device and sign in as usual.
5. From the app, grant Contacts permission, enable the desired WhatsApp source switches, then enable **WhatsApp Contact Saver** under Android **Settings → Notifications → Device & app notifications / Notification access** (wording varies by device maker).

Build an APK from the project root with:

```sh
./gradlew assembleDebug
```

The wrapper downloads Gradle 8.7 on first run. Output is normally `app/build/outputs/apk/debug/app-debug.apk`. To build in the cloud and download the APK artifact to a phone, follow [GITHUB_APK_GUIDE.md](GITHUB_APK_GUIDE.md). GitHub Actions produces a debug-signed APK for testing/sideloading, not a Play Store release.

## Important platform limitations

Android exposes notification content only to a listener that the device user has explicitly approved. WhatsApp can redact notification previews, hide phone numbers, change notification structure between app versions, or provide a profile/chat title without a verified phone number. Notification listener access does not expose WhatsApp's private chat database, and this app does not scrape that database. Therefore sender extraction is best-effort: names/numbers may be missing or ambiguous, and a displayed name is not proof of identity.

Group filtering is heuristic because WhatsApp controls the notification metadata. A one-to-one notification may be skipped if Android marks it as a conversation with a title, while group notifications should be ignored whenever WhatsApp supplies the group marker. The app deliberately avoids parsing arbitrary message-body text as a phone number to reduce false contact creation.

This project writes contacts locally on the device. Android account synchronization behavior (Google/device/SIM contacts) depends on the account and Contacts provider configuration selected by Android.
