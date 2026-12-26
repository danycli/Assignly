<p align="center"><img src="docs/banner.svg" alt="Assignly: your COMSATS portal, in one place" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.7-5F52E8?style=for-the-badge" alt="Version 2.7">
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0 or newer">
  <img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Tech_Fusion_2026-1st_Prize-F6C343?style=for-the-badge" alt="1st prize at Tech Fusion 2026">
</p>

<p align="center">
  A native Android app for students of COMSATS University Islamabad, Abbottabad Campus.<br>
  Classes, attendance, marks, assignments, course files and fees, without opening the portal.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#build">Build</a> ·
  <a href="#privacy">Privacy</a>
</p>

---

## Features

<p align="center"><img src="docs/sign-in.png" alt="The sign-in page of Assignly" width="260"></p>

| Part | What it does |
|---|---|
| 🏠 **Home** | Your next classes, attendance and results at a glance |
| 📅 **Timetable** | Every day of the week, saved for offline use |
| ✅ **Attendance** | Per course and overall, with each lecture and the courses that fall short |
| 📝 **Assignments** | Sorted by status, with instructions to save and work to hand in |
| 📊 **Marks and results** | Quizzes, assignments, sessionals and finals, plus your GPA and CGPA |
| 🔗 **Hybrid courses** | Files, quizzes and assignments from the hybrid portal, after you tap Connect |
| 📁 **Course files** | Folders per course; open, share or delete several files at once |
| 💳 **Fees** | Challans and payment history |
| 🔔 **Notifications** | One for each new mark, classes 5 minutes ahead, deadlines 24, 6 and 1 hour ahead |
| 🔒 **App lock** | Fingerprint, face or PIN |
| 🎨 **Themes** | System, light, dark, blue and orange, with a 3D look |

## Install

1. Download the APK from the **Releases** page of this repository.
2. Open it on a phone with Android 7.0 or newer and allow the installation.
3. Sign in with your registration number and password.

> [!NOTE]
> Since version 2.6, Assignly has a new app ID and a new signing key. It installs **next to** Assignly 2.5 instead of updating it.
> Sign in to the new app, then uninstall the old one.

## How it works

Assignly reads three services of the university and joins them into one app:

- **The app service (MobiAPI)** gives courses, attendance, marks, the timetable and results as JSON.
- **The student portal** gives fees, course files and assignments. Its pages are read in the background with jsoup.
  If the portal wants to know that you are human, the app asks you to confirm it once. Only you can answer that question.
- **The hybrid portal** gives files, quizzes and assignments of hybrid courses. Its sign-in has an "I'm not a robot"
  box: tap **Connect** on the course and tick it. When the portal ends the session, connect again.

Whatever was read last is kept on the phone, so screens open at once and also work offline.

```mermaid
flowchart LR
    subgraph University
        API[MobiAPI]
        SIS[Student portal]
        HYB[Hybrid portal]
    end
    subgraph Data
        Client[ApiClient + ApiParser]
        Portal[PortalReader + PortalPages]
        Hybrid[HybridSite + HybridPages]
        Repo[(StudentRepository)]
        Store[(Saved on the phone)]
    end
    subgraph UI
        VM[ViewModels]
        Screen[Screens]
    end
    API --> Client --> Repo
    SIS --> Portal --> Repo
    HYB --> Hybrid --> Repo
    Repo <--> Store
    Repo -- StateFlow --> VM -- state --> Screen
    Screen -- actions --> VM --> Repo
    Worker[SyncWorker] --> Repo
    Worker --> News[Notifications]
```

**One source of truth.** `StudentRepository` holds the student's data as flows. Each screen has its own `ViewModel`
that turns them into state, and the screen only draws that state. Rotation, theme changes and background sync all go
through the same path.

```
app/src/main/java/com/danycli/assignly
├── data
│   ├── StudentRepository.kt   the single source of truth
│   ├── local                  session, encryption, settings, saved files
│   ├── model                  plain data classes
│   ├── portal                 reading the student and hybrid portals, handing in work
│   └── remote                 app service, update check, user counter
├── domain                     rules without Android, covered by unit tests
├── notifications              background sync, reminders, channels
└── ui                         one package per screen, plus common, theme and widget
```

**Built with** Kotlin, coroutines and Flow, AndroidX ViewModel, WorkManager, Material Components, Gson and jsoup.

## Build

You need JDK 17 or newer and the Android SDK 35.

```bash
./gradlew :app:assembleDebug        # app for testing, installs beside the real one
./gradlew :app:testDebugUnitTest    # unit tests
./gradlew :app:lintDebug            # Android's own checks
```

<details>
<summary><b>Signed release build</b></summary>

<br>

Put a `keystore.properties` file in the project folder. Git ignores it, and so it should stay.

```properties
storeFile=/path/to/assignly-release.jks
storePassword=...
keyAlias=assignly
keyPassword=...
```

Then run `./gradlew :app:assembleRelease`. Without the file, the release build stays unsigned.
Every later version must be signed with the same key, or phones refuse the update. Keep a backup of it.

</details>

## Privacy

- Your password is encrypted with a key from the Android Keystore and is sent only to the university.
- Timetable, marks and files stay on your phone. Backups to the cloud are switched off.
- Once a day the app tells the developer's server that it is in use. It sends a code made from your registration
  number, the app version and the install time, so that each student is counted once. Your name, number, password and
  marks are never sent. The code is a pseudonym: someone who knows a registration number could work out its code.

## Disclaimer

Assignly is a student project. It is not made, endorsed or supported by COMSATS University Islamabad. For anything
official, such as a deadline, a mark or a payment, the student portal has the last word.

> [!WARNING]
> **The source code in this repository is not what the published release is built with.**
> The code here is from version 2.5 and older. Every version since 2.6 is built from a separate, private code base, which
> [How it works](#how-it-works) and [Build](#build) describe. Building the code here does not give you the released app.
