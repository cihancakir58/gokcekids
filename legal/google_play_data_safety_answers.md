# Google Play Data Safety Answers

Last updated: 2026-05-07

Use these answers only if the final release build matches the current reviewed implementation: no accounts, no ads, no analytics, no purchases, no location, no camera/microphone/contacts/photos access, and no personal data collection.

## Privacy Policy

Privacy Policy URL: https://cihancakir58.github.io/gokcekids/privacy-policy.html

## Data Collection and Sharing

Does your app collect or share any of the required user data types?

Recommended answer for the final privacy-clean build:

- No

Important: Before selecting "No", bundle fonts locally and remove unnecessary network access if the app does not need it. The current Android project includes `android.permission.INTERNET`, and some screens use `google_fonts`.

## Data Encryption

If no user data is collected or transmitted:

- Data is not collected or transmitted by the app.

If any network feature is added later:

- Confirm data is encrypted in transit.

## Data Deletion

If no account and no server-side data exist:

- Users are not required to create an account.
- No server-side personal data is stored by the app.
- Local app data can be cleared by deleting the app or clearing app storage from device settings.

## Data Types

Recommended selections if the current app remains privacy-clean:

- Location: Not collected
- Personal info: Not collected
- Financial info: Not collected
- Health and fitness: Not collected
- Messages: Not collected
- Photos and videos: Not collected
- Audio files: Not collected
- Files and docs: Not collected
- Calendar: Not collected
- Contacts: Not collected
- App activity: Not collected
- Web browsing: Not collected
- App info and performance: Not collected by the app
- Device or other IDs: Not collected

## Children and Families Policy Notes

Recommended declarations:

- Target audience includes children.
- App content is educational and age appropriate.
- No third-party ads in the current implementation.
- No user-generated public content.
- No social interaction or chat.
- No precise location collection.
- No personal information requested from children.
- No in-app purchases in the current implementation.

## Future Feature Warning

If you add Firebase, Supabase, analytics, crash reporting, advertising, subscriptions, purchases, accounts, push notifications, external links, or online content, update this file and the Google Play Data Safety form before publishing.
