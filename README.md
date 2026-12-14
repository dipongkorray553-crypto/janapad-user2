# JANAPAD User

**A local community Android app for Patgram Upazila, Lalmonirhat, Bangladesh.**

## Overview

JANAPAD (`com.janapad.user`) is a Kotlin + Jetpack Compose app backed by Firebase Authentication, Cloud Firestore and Cloud Messaging. It connects people in a upazila with local news, services, marketplace posts, blood donors, jobs and citizen reports, with an admin approval flow for public content. The repository ships the project as a ZIP snapshot.

## Features

- **Authentication** — email/password sign-up, login, password reset and profile management.
- **Home dashboard** — pinned news, service grid, latest posts, emergency 999 button and area selector.
- **News & notices** board with category filters and share.
- **Public posts with admin approval** — user posts stay `pending` until approved; authors see status and rejection reasons.
- **Blood donor service** — filtered by group and area; phone numbers are hidden until the donor consents (`consentToShowPhone`).
- **Local jobs** with search, details and call/email application.
- Push notifications via Firebase Cloud Messaging.

> Feature list as documented by the project's own README; not independently verified by a build in this repository.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Splashscreen |
| Backend | Firebase Auth, Firestore, Cloud Messaging |
| Storage | DataStore Preferences |
| Build | Gradle, GitHub Actions |

- Package: `com.janapad.user`
- Min SDK 26 · Compile SDK 35
- Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS`

## Repository contents

- `janapad-user-android.zip` → `janapad-user-android/janapad-user/` — full project source with `build.yml` workflow.

## Getting started

1. Extract the ZIP.
2. Add your own `google-services.json`.
3. Open in Android Studio (JDK 17, SDK 35) or run the **build** workflow.
4. Pair with **JANAPAD Admin** for content moderation.

## Security notes

- Firestore rules must enforce the pending/approved workflow and donor phone consent.
- No Firebase configuration is committed in this repository.

## Developer

**DIPONGKOR** · App Developer | Web Developer | AI Enthusiast
[GitHub](https://github.com/dipongkorray553-crypto)
