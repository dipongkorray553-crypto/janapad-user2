<div align="center">

# JANAPAD User

**A local community Android app for Patgram Upazila, Lalmonirhat, Bangladesh.**

![Developer](https://img.shields.io/badge/Developer-DIPONGKOR-2F6BFF?style=for-the-badge)
![Role](https://img.shields.io/badge/App%20Developer%20%7C%20Web%20Developer%20%7C%20AI%20Enthusiast-3DE0FF?style=flat-square&color=3DE0FF)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## Overview

JANAPAD (`com.janapad.user`) is a Kotlin + Jetpack Compose app backed by Firebase Authentication, Cloud Firestore and Cloud Messaging. It connects local people with news, services, posts, blood donors, jobs and citizen reports, with an admin approval flow for public content. Shipped as a ZIP snapshot.

## Features

- Email/password auth, registration, password reset and profile management.
- Home dashboard with pinned news, service grid, area selector and emergency 999 button.
- News & notices board with category filters and sharing.
- Public posts with admin approval (`pending` → `approved`/`rejected`) and visible rejection reasons.
- Blood donor directory with group/area filters; phone numbers hidden unless the donor consented (`consentToShowPhone`).
- Local jobs with search, details and call/email application.
- Firebase Cloud Messaging notifications.

> Feature list follows the project's own README; not independently verified by a build in this repository.

## Technology stack

| Layer | Technology |
|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3, Splashscreen |
| Backend | Firebase Auth, Firestore, Cloud Messaging |
| Storage | DataStore Preferences |
| Build | Gradle, GitHub Actions (`build.yml`) |

- Min SDK 26 · Compile SDK 35 · Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS`

## Project structure

```
janapad-user-android.zip → janapad-user-android/janapad-user/
  app/src/main/java/...   32 Kotlin sources
  app/src/main/res/       Compose/resources
  .github/workflows/      build.yml
```

## Installation

1. Extract the ZIP.
2. Add your own `google-services.json`.
3. Open in Android Studio (JDK 17, SDK 35) or run the **build** workflow.
4. Pair with **JANAPAD Admin** for moderation.

## Configuration

| Item | Location |
|---|---|
| Firebase client config | `app/google-services.json` (supply yourself) |
| FCM | Firebase Console (enable messaging) |
| Firestore rules | Firebase Console — enforce approval + donor consent |

No credentials are committed.

## Usage

Register/sign in, set your area, browse news/services, submit posts, find donors and jobs, and report local issues. Approved content appears in the public feed.

## Security notes

- Firestore rules must enforce the pending/approved workflow and donor phone consent.
- No Firebase configuration is committed in this repository.

## Build and deployment

`.github/workflows/build.yml` produces the debug APK artifact.

## Roadmap

No roadmap is declared in the current source.

## Contributing

Issues and PRs welcome; keep privacy consent logic intact.

## Developer

**DIPONGKOR** · App Developer | Web Developer | AI Enthusiast
[GitHub](https://github.com/dipongkorray553-crypto)
