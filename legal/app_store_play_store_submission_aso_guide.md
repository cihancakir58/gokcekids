# Gokce Kids App Store and Google Play Submission Guide

Last updated: 2026-05-07

This guide is prepared for **Gokce Kids: Learning Games** based on the current Flutter project state.

App name: Gokce Kids  
Full ASO name: Gokce Kids: Learning Games  
Bundle/package ID: `com.gokcekids.learninggames`  
Privacy Policy URL: `https://cihancakir58.github.io/gokcekids/privacy-policy.html`

Important: Store privacy answers must match the final uploaded build. If you add ads, analytics, active Firebase SDK packages, Supabase, accounts, purchases, push notifications, external links, crash reporting, or online content, update these answers before uploading.

## Current App Assessment

The current app appears to be an offline children-focused learning app with:

- ABC, numbers, colors, shapes, animals, birds, fruits, vegetables, vehicles, flowers
- Local images and local audio files
- Local learner/age selections
- Local mini games, scores, stickers, badges, and rewards
- No account creation
- No login
- No ads
- No analytics SDK
- No in-app purchases or subscriptions
- No camera, microphone, contacts, photos, calendar, or location access
- No user-generated public content
- No chat, messaging, or social features

Current technical caveat:

- Android manifest currently includes `android.permission.INTERNET`.
- The app uses `google_fonts` in a few screens.
- Firebase configuration files are present:
  - `android/app/google-services.json`
  - `ios/Runner/GoogleService-Info.plist`

For the cleanest App Store and Google Play privacy declaration, remove unnecessary network access and bundle all fonts locally before the final release build.

## Firebase Status

Firebase configuration files are present in the project, but the current code review shows **Firebase SDK is not active yet**.

Currently not found:

- `firebase_core` in `pubspec.yaml`
- `firebase_analytics` in `pubspec.yaml`
- `firebase_auth` in `pubspec.yaml`
- `cloud_firestore` in `pubspec.yaml`
- `firebase_storage` in `pubspec.yaml`
- `firebase_crashlytics` in `pubspec.yaml`
- `firebase_messaging` in `pubspec.yaml`
- Android `com.google.gms.google-services` Gradle plugin
- Dart `Firebase.initializeApp()`
- Firebase imports in `lib/`

Store declaration impact for the current state:

- Firebase Analytics: No
- Firebase Crashlytics: No
- Firebase Auth: No
- Firestore: No
- Firebase Storage runtime usage: No
- Firebase Cloud Messaging / push notifications: No
- Data collected through Firebase: No, based on the current code state

Important distinction:

- Having `google-services.json` and `GoogleService-Info.plist` means the app has Firebase project configuration files.
- It does **not** by itself mean Firebase SDK is running, collecting analytics, authenticating users, sending crash reports, or uploading data.
- If any Firebase package/plugin is added later, reassess App Store privacy labels and Google Play Data Safety before uploading the final build.

## Recommended Final Build Permissions

### iOS Permissions

For the current app, do **not** add any iOS permission usage strings unless a real feature needs them.

Do not add:

- Camera permission
- Microphone permission
- Photo Library permission
- Location permission
- Contacts permission
- Calendar permission
- Bluetooth permission
- Tracking permission / AppTrackingTransparency
- Push Notification permission
- Health permission

Recommended App Store answer:

- App does not request sensitive device permissions.
- App does not use tracking.
- App does not collect data.

### Android Permissions

Current Android permission:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Recommended for final child-safe offline build:

- Remove `android.permission.INTERNET` if the app does not need network access.
- Do not request `com.google.android.gms.permission.AD_ID`.
- Do not request location permissions.
- Do not request camera, microphone, contacts, phone, SMS, calendar, storage, or notification permissions.

Recommended Android final permissions:

- No dangerous permissions.
- No advertising ID permission.
- No location permission.
- No camera/microphone permission.

If you keep `INTERNET`:

- It is not a runtime permission, but it may create review questions.
- You must be able to explain why the app needs internet.
- If any online service receives data, update Google Play Data Safety and App Store privacy answers.

Best release recommendation:

- Bundle fonts locally.
- Remove the `google_fonts` dependency if it is only used for downloadable fonts.
- Remove Android `INTERNET` permission if there is no online feature.

## App Store Connect Answers

### App Information

Primary category:

- Education

Secondary category:

- Games or Kids

Kids Category:

- Select only if the final build fully complies with Apple Kids Category requirements.
- The current app design is suitable for children, but make sure there are no external links, ads, tracking, analytics, or purchase flows.

Age rating suggestion:

- 4+

Content notes:

- No violence
- No sexual content
- No profanity
- No gambling
- No user-generated content
- No unrestricted web access

### Privacy Policy URL

Use:

```text
https://cihancakir58.github.io/gokcekids/privacy-policy.html
```

### App Privacy

Question: Does this app collect data?

Recommended answer for clean final build:

- No, we do not collect data from this app.

Question: Does this app use data for tracking?

- No

Question: Does this app use third-party advertising?

- No

Question: Does this app use third-party analytics?

- No

Question: Does this app use crash reporting?

- No, if you have not added a crash reporting SDK.

Question: Does this app use Firebase?

- Firebase config files are present, but Firebase SDK usage is not active in the current app code.
- For App Store privacy purposes, answer based on active data collection, not just config file presence.
- If `firebase_analytics`, `firebase_crashlytics`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, or `firebase_messaging` is added, update this section before submission.

Data types:

- Contact Info: Not collected
- Health and Fitness: Not collected
- Financial Info: Not collected
- Location: Not collected
- Sensitive Info: Not collected
- Contacts: Not collected
- User Content: Not collected
- Browsing History: Not collected
- Search History: Not collected
- Identifiers: Not collected
- Purchases: Not collected
- Usage Data: Not collected
- Diagnostics: Not collected by the app
- Other Data: Not collected

Important Apple note:

- Apple defines collection as data transmitted off the device in a way that you or a third party can access beyond servicing the immediate request. On-device-only data does not need to be declared as collected.
- You are responsible for the practices of third-party SDKs included in the app.

### App Review Notes

Suggested text:

```text
Gokce Kids: Learning Games is a child-friendly educational app for learning ABC, numbers, colors, shapes, animals, fruits, vegetables, vehicles, birds, flowers, and simple listening activities. The app does not require login, does not include ads, does not include in-app purchases, does not include social features, and does not collect personal information from children.
```

## Google Play Console Answers

### App Category

Category:

- Education

Tags:

- Educational
- Preschool
- Kids
- Learning

### Target Audience and Content

Recommended target age groups:

- Ages 5 and under
- Ages 6-8

Only choose the age ranges that match your final store positioning and content.

Does the app appeal to children?

- Yes

Does the app contain ads?

- No

Does the app have in-app purchases?

- No

Does the app contain user-generated content?

- No

Does the app allow users to communicate or exchange information?

- No

Does the app share location?

- No

Families policy recommendation:

- Ensure all content is appropriate for children.
- Do not include external links unless they are behind a parent gate.
- Do not include ads or analytics unless they are child-compliant and disclosed.

### Data Safety

Question: Does your app collect or share any of the required user data types?

Recommended answer for clean final build:

- No

Data types:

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

Data sharing:

- No data shared

Data encryption in transit:

- If no user data is collected/transmitted, state that user data is not collected.

Data deletion:

- No account is created.
- No server-side user data is stored.
- Users can clear local app data by deleting the app or clearing app storage.

Firebase note:

- Current project has Firebase config files, but no active Firebase Flutter SDK usage was found.
- Keep Google Play Data Safety as "No data collected/shared" only if the final binary still does not transmit data to Firebase or any other service.
- If Firebase Analytics, Crashlytics, Auth, Firestore, Storage, or Messaging is activated, update Data Safety according to the exact Firebase product and data types used.

### Content Rating

Expected result:

- Everyone / suitable for young children

Answer carefully:

- Violence: None
- Fear: None
- Sexual content: None
- Language: None
- Controlled substances: None
- Gambling: None
- User interaction: None
- Digital purchases: None
- Location sharing: No

## ASO Metadata - English

### App Name Options

Recommended:

```text
Gokce Kids: Learning Games
```

Alternative options:

```text
Gokce Kids Preschool Games
Gokce Kids ABC Learning
Gokce Kids Educational Games
```

### App Store Subtitle Options

Use one:

```text
ABC, Numbers & Kids Games
Preschool Learning Games
Fun ABC and Number Games
```

### Google Play Short Description

Recommended:

```text
Fun preschool learning games for ABC, numbers, colors, shapes, animals, sounds, and first words.
```

Alternative:

```text
ABC, numbers, colors, shapes, animals, and first words in fun learning games for kids.
```

### App Store Promotional Text

```text
Playful preschool learning with ABC, numbers, colors, shapes, animals, sounds, stickers, and simple mini games made for young learners.
```

### Keywords - App Store

Apple keyword field should be comma-separated and avoid spaces where possible.

Recommended:

```text
kids learning,preschool games,abc games,number games,colors,shapes,animals,toddler learning,kindergarten,phonics,educational games
```

Alternative shorter set:

```text
kids,preschool,abc,numbers,colors,shapes,animals,toddler,kindergarten,phonics,learning,games
```

### Google Play Keyword Themes

Use naturally in title, short description, and long description:

- kids learning games
- preschool learning games
- ABC games for kids
- number games for kids
- toddler learning
- kindergarten learning
- colors and shapes
- animal sounds
- first words
- educational games for kids

Do not keyword-stuff. Keep the description readable.

## Google Play Full Description - English

```text
Gokce Kids: Learning Games helps young children explore early learning through colorful, simple, and playful activities.

Children can practice ABC, numbers, colors, shapes, animals, birds, fruits, vegetables, vehicles, flowers, and first words with friendly visuals and audio pronunciation. Mini games encourage listening, matching, counting, and recognition skills in a calm child-friendly experience.

Designed for toddlers, preschoolers, and kindergarten learners, Gokce Kids keeps learning simple, visual, and fun.

Features:

- ABC and letter practice
- Counting and number games
- Colors, shapes, animals, and first words
- Fruits, vegetables, vehicles, birds, and flowers
- Audio pronunciation activities
- Mini games for listening and matching
- Stickers, badges, and playful rewards
- Age-level choices for toddlers, preschool, and kindergarten
- No account required
- No third-party ads in the current version

Gokce Kids is designed for families who want a simple educational app for preschool and early learners.
```

## App Store Description - English

```text
Gokce Kids: Learning Games is a playful early learning app for children to explore ABC, numbers, colors, shapes, animals, and first words.

With colorful visuals, friendly audio, and simple mini games, children can listen, match, count, and recognize everyday learning topics at their own pace.

What children can learn:

- ABC letters
- Numbers and counting
- Colors and shapes
- Animals and animal sounds
- Fruits, vegetables, vehicles, birds, and flowers
- First words and listening practice

Why families may like it:

- Simple child-friendly design
- Age-level learning choices
- Stickers, badges, and fun rewards
- No account required
- No third-party ads in the current version
- Built for preschool and early learning

Gokce Kids makes early learning feel bright, calm, and fun.
```

## Screenshot Captions - English

Use short captions on screenshots:

```text
Learn ABC with playful sounds
Count numbers from 1 to 10
Explore colors and shapes
Discover animals and first words
Listen, match, and play
Earn stickers and badges
Choose an age level
Fun preschool learning
```

## What's New Text

For first release:

```text
Welcome to Gokce Kids: Learning Games. This first release includes ABC, numbers, colors, shapes, animals, fruits, vegetables, vehicles, birds, flowers, audio activities, mini games, stickers, and learning rewards.
```

## Support URL

Use either:

```text
https://cihancakir58.github.io/gokcekids/
```

or:

```text
https://github.com/cihancakir58/gokcekids/issues
```

For a public consumer app, a simple support page or support email is more professional than GitHub Issues.

## Release Checklist Before Upload

Complete this before uploading builds:

- Replace support email with a real support email if available.
- Confirm Privacy Policy URL opens publicly.
- Remove Android `INTERNET` permission if no network feature exists.
- Bundle Google fonts locally or replace `google_fonts` usage with included asset fonts.
- Confirm no `AD_ID` permission exists.
- Confirm no ads SDK exists.
- Confirm no analytics SDK exists.
- Confirm no crash reporting SDK exists unless disclosed.
- Confirm Firebase config files exist only as configuration and no Firebase SDK is active, or disclose the exact Firebase products/data types used.
- Confirm no Supabase/network backend exists unless disclosed.
- Confirm no external links are accessible to children without a parent gate.
- Confirm App Store privacy answers say "No data collected" only if final binary truly does not transmit user data.
- Confirm Google Play Data Safety says "No data collected/shared" only if final binary truly does not transmit user data.
- Keep screenshots child-friendly and do not show misleading features.

## Official Policy References

- Apple App Privacy Details: https://developer.apple.com/app-store/app-privacy-details/
- Apple App Store Connect Privacy Policy URL requirement: https://developer.apple.com/help/app-store-connect/reference/app-privacy
- Google Play Families Policy: https://support.google.com/googleplay/android-developer/answer/9898834
- Google Play Families overview: https://play.google.com/console/about/programs/families/
