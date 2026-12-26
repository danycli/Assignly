<p align="center"><img src="docs/hero-android.webp" alt="Assignly for Android: a graduation cap with the objects of the app circling around it" width="100%"></p>

<p align="center">
  <a href="https://github.com/danycli/Assignly/releases/latest"><img src="https://img.shields.io/github/v/release/danycli/Assignly?display_name=release&style=for-the-badge&label=Android&color=5F52E8" alt="Latest Android release"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android: 7.0+">
  <img src="https://img.shields.io/badge/Kotlin-2-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin: 2">
  <img src="https://img.shields.io/badge/Tech_Fusion_2026-1st_Prize-F6C343?style=for-the-badge" alt="Tech Fusion 2026: 1st Prize">
</p>

<p align="center">
  A native Android app for students of <b>COMSATS University Islamabad, Abbottabad Campus</b>.<br>
  Classes, attendance, marks, assignments, course files and fees, without opening the portal.
</p>

<p align="center">
  <a href="https://github.com/danycli/Assignly/releases/latest"><img src="https://img.shields.io/badge/Download-for_Android-0E9384?style=for-the-badge&logo=android&logoColor=white" alt="Download: for Android"></a>
  <a href="https://github.com/danycli/AssignlyDesktop/releases/latest"><img src="https://img.shields.io/badge/Download-for_Windows-2686DC?style=for-the-badge" alt="Download: for Windows"></a>
  <a href="https://www.assignly.site"><img src="https://img.shields.io/badge/Visit-assignly.site-5F52E8?style=for-the-badge" alt="Visit: assignly.site"></a>
</p>

<p align="center">
  <a href="#features"><b>Features</b></a> ·
  <a href="#install"><b>Install</b></a> ·
  <a href="#how-it-works"><b>How it works</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#privacy"><b>Privacy</b></a> ·
  <a href="#source-code"><b>Source code</b></a>
</p>

---

## Features

<table>
<tr>
<td align="center" valign="top" width="20%"><a href="docs/3d/cap.stl"><img src="docs/3d/cap.webp" width="120" alt="Home"></a><br><b>Home</b><br><sub>Next classes, attendance and results at a glance</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/clock.stl"><img src="docs/3d/clock.webp" width="120" alt="Timetable"></a><br><b>Timetable</b><br><sub>The whole week, also offline</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/ring.stl"><img src="docs/3d/ring.webp" width="120" alt="Attendance"></a><br><b>Attendance</b><br><sub>Each lecture, and how you stand in every course</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/clipboard.stl"><img src="docs/3d/clipboard.webp" width="120" alt="Assignments"></a><br><b>Assignments</b><br><sub>Sorted, with instructions to save and work to hand in</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/bars.stl"><img src="docs/3d/bars.webp" width="120" alt="Marks and results"></a><br><b>Marks and results</b><br><sub>Quizzes to finals, GPA and CGPA</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="20%"><a href="docs/3d/books.stl"><img src="docs/3d/books.webp" width="120" alt="Course files"></a><br><b>Course files</b><br><sub>One folder per course, open or share several</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/box.stl"><img src="docs/3d/box.webp" width="120" alt="Hybrid courses"></a><br><b>Hybrid courses</b><br><sub>Their files, quizzes and assignments, after you connect</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/coins.stl"><img src="docs/3d/coins.webp" width="120" alt="Fees"></a><br><b>Fees</b><br><sub>Challans and payment history</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/bell.stl"><img src="docs/3d/bell.webp" width="120" alt="Notifications"></a><br><b>Notifications</b><br><sub>New marks, classes and deadlines</sub></td>
<td align="center" valign="top" width="20%"><a href="docs/3d/lock.stl"><img src="docs/3d/lock.webp" width="120" alt="App lock"></a><br><b>App lock</b><br><sub>Fingerprint, face or PIN</sub></td>
</tr>
</table>

<p align="center"><sub>These are the objects from the app itself. <b>Click one to open its 3D model</b>, then drag to turn it.</sub></p>

<details>
<summary><b>📱 See the sign-in page</b></summary>

<br>

<p align="center"><img src="docs/sign-in.png" alt="The sign-in page of Assignly" width="260"></p>

</details>

<details>
<summary><b>🎨 Themes</b></summary>

<br>

System, light, dark, blue and orange, all with the same 3D look.

</details>

## Install

1. Download the APK from the [latest release](https://github.com/danycli/Assignly/releases/latest).
2. Open it on a phone with Android 7.0 or newer and allow the installation.
3. Sign in with your registration number and password.

> [!NOTE]
> Since version 2.6, Assignly has a new app ID and a new signing key. It installs **next to** Assignly 2.5 instead of updating it.
> Sign in to the new app, then uninstall the old one.

**On a computer?** Get [Assignly for Windows](https://github.com/danycli/AssignlyDesktop).

## How it works

Assignly reads three services of the university and joins them into one app. Whatever was read last is kept on the
phone, so screens open at once and also work offline.

<p align="center"><img src="docs/flow-android.svg" alt="Data flows from the three university services through their readers into one repository, and from there to the screens and notifications" width="100%"></p>

| Service | What comes from it | How it is read |
|---|---|---|
| **App service** | Courses, attendance, marks, timetable, results | JSON |
| **Student portal** | Assignments, course files, fees | Its pages, unseen in the background |
| **Hybrid portal** | Files, quizzes and assignments of hybrid courses | Its pages, after you tap **Connect** |

**Open a question to see the answer:**

<details>
<summary><b>🔔 How does Assignly know that I have a new mark?</b></summary>

<br>

```mermaid
sequenceDiagram
    autonumber
    participant W as SyncWorker
    participant U as App service
    participant P as Student portal
    participant H as Hybrid portal
    participant S as What you know
    actor You
    par at the same time
        W->>U: courses, then the marks of each
        U-->>W: JSON
    and
        W->>P: assignments, files, fees
        P-->>W: pages
    end
    opt if you connected it
        W->>H: hybrid courses, one after the other
        H-->>W: pages
    end
    W->>S: compare with what you already know
    S-->>W: only what is new
    W->>You: one notification for each new mark
    Note over W,You: The first sync only takes notes, so old marks are never announced as new
```

It runs every 1 to 24 hours, as you choose in Settings.

</details>

<details>
<summary><b>🤖 What if the portal asks whether I am human?</b></summary>

<br>

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Reading: unseen
    Reading --> UpToDate: pages arrived
    Reading --> Waiting: portal asks if you are human
    Waiting --> Reading: you confirm it
    Waiting --> SavedData: not now
    UpToDate --> Reading: next update
    SavedData --> Reading: next update
    UpToDate: Up to date
    SavedData: Saved data
    Waiting: Waits for you
```

Only a button in the app tells you that the portal is waiting. Assignly never answers such a check for you, and never opens the portal on its own.

</details>

<details>
<summary><b>📤 What happens when I hand in a file?</b></summary>

<br>

```mermaid
flowchart TB
    A([You pick<br>a file]) --> B{Upload form<br>found?}
    B -- no --> X[Nothing is<br>sent, and you<br>are told]
    B -- yes --> C[The file goes<br>to the<br>university]
    C --> D{Did the portal<br>confirm it?}
    D -- yes --> E([Handed in])
    D -- no --> X2[You see what<br>the portal<br>said]
    D -- unclear --> F[Read its list<br>of assignments]
    F -- it is there --> E
    F -- still unclear --> G([Check it on<br>the portal])
    classDef good fill:#0E9384,color:#fff,stroke:#0b7468
    classDef warn fill:#D08308,color:#fff,stroke:#a56703
    class E good
    class G,X,X2 warn
```

</details>

<details>
<summary><b>⏰ When do reminders come?</b></summary>

<br>

```mermaid
timeline
    title Reminders come from saved data, so they work offline
    24 hours before : Deadline
    6 hours before : Deadline
    1 hour before : Deadline
    5 minutes before : Class
```

</details>

## Architecture

```mermaid
flowchart TB
    subgraph University
        API[App service]
        SIS[Student portal]
        HYB[Hybrid portal]
    end
    subgraph Data
        Client[ApiClient<br>ApiParser]
        Portal[PortalReader<br>PortalPages]
        Hybrid[HybridSite<br>HybridPages]
        Repo[(Student<br>Repository)]
        Store[(Saved on<br>the phone)]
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
    classDef uni fill:#2686DC,color:#fff,stroke:#1c67aa
    classDef core fill:#5F52E8,color:#fff,stroke:#4236c4
    classDef news fill:#0E9384,color:#fff,stroke:#0b7468
    class API,SIS,HYB uni
    class Repo core
    class Worker,News news
```

**One source of truth.** `StudentRepository` holds the student's data as flows. Each screen has its own `ViewModel` that
turns them into state, and the screen only draws that state. Rotation, theme changes and background sync all take the same path.

<details>
<summary><b>📂 How the code is arranged</b></summary>

<br>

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

</details>

<details>
<summary><b>🧰 Built with</b></summary>

<br>

Kotlin, coroutines and Flow, AndroidX ViewModel, WorkManager, Material Components, Gson and jsoup. The 3D objects are drawn by the app's own code, without a 3D library.

</details>

## Turn it yourself

This is the cap from the app as a real 3D model. **Drag it, zoom it, look underneath.**

```stl
solid assignly_cap
facet normal 0 0 -1
outer loop
vertex 3.56 -9.77 -12.4
vertex 0 -10.4 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.09 -0.53 -0.84
outer loop
vertex 0 -10.4 -12.4
vertex 3.56 -9.77 -12.4
vertex 0 -12 -11.4
endloop
endfacet
facet normal 0.09 -0.53 -0.84
outer loop
vertex 4.1 -11.28 -11.4
vertex 0 -12 -11.4
vertex 3.56 -9.77 -12.4
endloop
endfacet
facet normal 0.17 -0.98 0.08
outer loop
vertex 0 -12 -11.4
vertex 4.1 -11.28 -11.4
vertex 0 -11.2 -1.6
endloop
endfacet
facet normal 0.17 -0.98 0.08
outer loop
vertex 3.83 -10.52 -1.6
vertex 0 -11.2 -1.6
vertex 4.1 -11.28 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -11.2 -1.6
vertex 3.83 -10.52 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.68 -7.97 -12.4
vertex 3.56 -9.77 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.27 -0.46 -0.84
outer loop
vertex 3.56 -9.77 -12.4
vertex 6.68 -7.97 -12.4
vertex 4.1 -11.28 -11.4
endloop
endfacet
facet normal 0.27 -0.46 -0.84
outer loop
vertex 7.71 -9.19 -11.4
vertex 4.1 -11.28 -11.4
vertex 6.68 -7.97 -12.4
endloop
endfacet
facet normal 0.5 -0.86 0.08
outer loop
vertex 4.1 -11.28 -11.4
vertex 7.71 -9.19 -11.4
vertex 3.83 -10.52 -1.6
endloop
endfacet
facet normal 0.5 -0.86 0.08
outer loop
vertex 7.2 -8.58 -1.6
vertex 3.83 -10.52 -1.6
vertex 7.71 -9.19 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.83 -10.52 -1.6
vertex 7.2 -8.58 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.01 -5.2 -12.4
vertex 6.68 -7.97 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.41 -0.34 -0.84
outer loop
vertex 6.68 -7.97 -12.4
vertex 9.01 -5.2 -12.4
vertex 7.71 -9.19 -11.4
endloop
endfacet
facet normal 0.41 -0.34 -0.84
outer loop
vertex 10.39 -6 -11.4
vertex 7.71 -9.19 -11.4
vertex 9.01 -5.2 -12.4
endloop
endfacet
facet normal 0.76 -0.64 0.08
outer loop
vertex 7.71 -9.19 -11.4
vertex 10.39 -6 -11.4
vertex 7.2 -8.58 -1.6
endloop
endfacet
facet normal 0.76 -0.64 0.08
outer loop
vertex 9.7 -5.6 -1.6
vertex 7.2 -8.58 -1.6
vertex 10.39 -6 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.2 -8.58 -1.6
vertex 9.7 -5.6 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.24 -1.81 -12.4
vertex 9.01 -5.2 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.5 -0.18 -0.84
outer loop
vertex 9.01 -5.2 -12.4
vertex 10.24 -1.81 -12.4
vertex 10.39 -6 -11.4
endloop
endfacet
facet normal 0.5 -0.18 -0.84
outer loop
vertex 11.82 -2.08 -11.4
vertex 10.39 -6 -11.4
vertex 10.24 -1.81 -12.4
endloop
endfacet
facet normal 0.94 -0.34 0.08
outer loop
vertex 10.39 -6 -11.4
vertex 11.82 -2.08 -11.4
vertex 9.7 -5.6 -1.6
endloop
endfacet
facet normal 0.94 -0.34 0.08
outer loop
vertex 11.03 -1.94 -1.6
vertex 9.7 -5.6 -1.6
vertex 11.82 -2.08 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.7 -5.6 -1.6
vertex 11.03 -1.94 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.24 1.81 -12.4
vertex 10.24 -1.81 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.54 0 -0.84
outer loop
vertex 10.24 -1.81 -12.4
vertex 10.24 1.81 -12.4
vertex 11.82 -2.08 -11.4
endloop
endfacet
facet normal 0.54 0 -0.84
outer loop
vertex 11.82 2.08 -11.4
vertex 11.82 -2.08 -11.4
vertex 10.24 1.81 -12.4
endloop
endfacet
facet normal 1 0 0.08
outer loop
vertex 11.82 -2.08 -11.4
vertex 11.82 2.08 -11.4
vertex 11.03 -1.94 -1.6
endloop
endfacet
facet normal 1 0 0.08
outer loop
vertex 11.03 1.94 -1.6
vertex 11.03 -1.94 -1.6
vertex 11.82 2.08 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.03 -1.94 -1.6
vertex 11.03 1.94 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 9.01 5.2 -12.4
vertex 10.24 1.81 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.5 0.18 -0.84
outer loop
vertex 10.24 1.81 -12.4
vertex 9.01 5.2 -12.4
vertex 11.82 2.08 -11.4
endloop
endfacet
facet normal 0.5 0.18 -0.84
outer loop
vertex 10.39 6 -11.4
vertex 11.82 2.08 -11.4
vertex 9.01 5.2 -12.4
endloop
endfacet
facet normal 0.94 0.34 0.08
outer loop
vertex 11.82 2.08 -11.4
vertex 10.39 6 -11.4
vertex 11.03 1.94 -1.6
endloop
endfacet
facet normal 0.94 0.34 0.08
outer loop
vertex 9.7 5.6 -1.6
vertex 11.03 1.94 -1.6
vertex 10.39 6 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 11.03 1.94 -1.6
vertex 9.7 5.6 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.68 7.97 -12.4
vertex 9.01 5.2 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.41 0.34 -0.84
outer loop
vertex 9.01 5.2 -12.4
vertex 6.68 7.97 -12.4
vertex 10.39 6 -11.4
endloop
endfacet
facet normal 0.41 0.34 -0.84
outer loop
vertex 7.71 9.19 -11.4
vertex 10.39 6 -11.4
vertex 6.68 7.97 -12.4
endloop
endfacet
facet normal 0.76 0.64 0.08
outer loop
vertex 10.39 6 -11.4
vertex 7.71 9.19 -11.4
vertex 9.7 5.6 -1.6
endloop
endfacet
facet normal 0.76 0.64 0.08
outer loop
vertex 7.2 8.58 -1.6
vertex 9.7 5.6 -1.6
vertex 7.71 9.19 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 9.7 5.6 -1.6
vertex 7.2 8.58 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.56 9.77 -12.4
vertex 6.68 7.97 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.27 0.46 -0.84
outer loop
vertex 6.68 7.97 -12.4
vertex 3.56 9.77 -12.4
vertex 7.71 9.19 -11.4
endloop
endfacet
facet normal 0.27 0.46 -0.84
outer loop
vertex 4.1 11.28 -11.4
vertex 7.71 9.19 -11.4
vertex 3.56 9.77 -12.4
endloop
endfacet
facet normal 0.5 0.86 0.08
outer loop
vertex 7.71 9.19 -11.4
vertex 4.1 11.28 -11.4
vertex 7.2 8.58 -1.6
endloop
endfacet
facet normal 0.5 0.86 0.08
outer loop
vertex 3.83 10.52 -1.6
vertex 7.2 8.58 -1.6
vertex 4.1 11.28 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 7.2 8.58 -1.6
vertex 3.83 10.52 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 10.4 -12.4
vertex 3.56 9.77 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal 0.09 0.53 -0.84
outer loop
vertex 3.56 9.77 -12.4
vertex 0 10.4 -12.4
vertex 4.1 11.28 -11.4
endloop
endfacet
facet normal 0.09 0.53 -0.84
outer loop
vertex 0 12 -11.4
vertex 4.1 11.28 -11.4
vertex 0 10.4 -12.4
endloop
endfacet
facet normal 0.17 0.98 0.08
outer loop
vertex 4.1 11.28 -11.4
vertex 0 12 -11.4
vertex 3.83 10.52 -1.6
endloop
endfacet
facet normal 0.17 0.98 0.08
outer loop
vertex 0 11.2 -1.6
vertex 3.83 10.52 -1.6
vertex 0 12 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.83 10.52 -1.6
vertex 0 11.2 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.56 9.77 -12.4
vertex 0 10.4 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.09 0.53 -0.84
outer loop
vertex 0 10.4 -12.4
vertex -3.56 9.77 -12.4
vertex 0 12 -11.4
endloop
endfacet
facet normal -0.09 0.53 -0.84
outer loop
vertex -4.1 11.28 -11.4
vertex 0 12 -11.4
vertex -3.56 9.77 -12.4
endloop
endfacet
facet normal -0.17 0.98 0.08
outer loop
vertex 0 12 -11.4
vertex -4.1 11.28 -11.4
vertex 0 11.2 -1.6
endloop
endfacet
facet normal -0.17 0.98 0.08
outer loop
vertex -3.83 10.52 -1.6
vertex 0 11.2 -1.6
vertex -4.1 11.28 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 11.2 -1.6
vertex -3.83 10.52 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.68 7.97 -12.4
vertex -3.56 9.77 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.27 0.46 -0.84
outer loop
vertex -3.56 9.77 -12.4
vertex -6.68 7.97 -12.4
vertex -4.1 11.28 -11.4
endloop
endfacet
facet normal -0.27 0.46 -0.84
outer loop
vertex -7.71 9.19 -11.4
vertex -4.1 11.28 -11.4
vertex -6.68 7.97 -12.4
endloop
endfacet
facet normal -0.5 0.86 0.08
outer loop
vertex -4.1 11.28 -11.4
vertex -7.71 9.19 -11.4
vertex -3.83 10.52 -1.6
endloop
endfacet
facet normal -0.5 0.86 0.08
outer loop
vertex -7.2 8.58 -1.6
vertex -3.83 10.52 -1.6
vertex -7.71 9.19 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.83 10.52 -1.6
vertex -7.2 8.58 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.01 5.2 -12.4
vertex -6.68 7.97 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.41 0.34 -0.84
outer loop
vertex -6.68 7.97 -12.4
vertex -9.01 5.2 -12.4
vertex -7.71 9.19 -11.4
endloop
endfacet
facet normal -0.41 0.34 -0.84
outer loop
vertex -10.39 6 -11.4
vertex -7.71 9.19 -11.4
vertex -9.01 5.2 -12.4
endloop
endfacet
facet normal -0.76 0.64 0.08
outer loop
vertex -7.71 9.19 -11.4
vertex -10.39 6 -11.4
vertex -7.2 8.58 -1.6
endloop
endfacet
facet normal -0.76 0.64 0.08
outer loop
vertex -9.7 5.6 -1.6
vertex -7.2 8.58 -1.6
vertex -10.39 6 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 8.58 -1.6
vertex -9.7 5.6 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.24 1.81 -12.4
vertex -9.01 5.2 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.5 0.18 -0.84
outer loop
vertex -9.01 5.2 -12.4
vertex -10.24 1.81 -12.4
vertex -10.39 6 -11.4
endloop
endfacet
facet normal -0.5 0.18 -0.84
outer loop
vertex -11.82 2.08 -11.4
vertex -10.39 6 -11.4
vertex -10.24 1.81 -12.4
endloop
endfacet
facet normal -0.94 0.34 0.08
outer loop
vertex -10.39 6 -11.4
vertex -11.82 2.08 -11.4
vertex -9.7 5.6 -1.6
endloop
endfacet
facet normal -0.94 0.34 0.08
outer loop
vertex -11.03 1.94 -1.6
vertex -9.7 5.6 -1.6
vertex -11.82 2.08 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.7 5.6 -1.6
vertex -11.03 1.94 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.24 -1.81 -12.4
vertex -10.24 1.81 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.54 0 -0.84
outer loop
vertex -10.24 1.81 -12.4
vertex -10.24 -1.81 -12.4
vertex -11.82 2.08 -11.4
endloop
endfacet
facet normal -0.54 0 -0.84
outer loop
vertex -11.82 -2.08 -11.4
vertex -11.82 2.08 -11.4
vertex -10.24 -1.81 -12.4
endloop
endfacet
facet normal -1 0 0.08
outer loop
vertex -11.82 2.08 -11.4
vertex -11.82 -2.08 -11.4
vertex -11.03 1.94 -1.6
endloop
endfacet
facet normal -1 0 0.08
outer loop
vertex -11.03 -1.94 -1.6
vertex -11.03 1.94 -1.6
vertex -11.82 -2.08 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.03 1.94 -1.6
vertex -11.03 -1.94 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -9.01 -5.2 -12.4
vertex -10.24 -1.81 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.5 -0.18 -0.84
outer loop
vertex -10.24 -1.81 -12.4
vertex -9.01 -5.2 -12.4
vertex -11.82 -2.08 -11.4
endloop
endfacet
facet normal -0.5 -0.18 -0.84
outer loop
vertex -10.39 -6 -11.4
vertex -11.82 -2.08 -11.4
vertex -9.01 -5.2 -12.4
endloop
endfacet
facet normal -0.94 -0.34 0.08
outer loop
vertex -11.82 -2.08 -11.4
vertex -10.39 -6 -11.4
vertex -11.03 -1.94 -1.6
endloop
endfacet
facet normal -0.94 -0.34 0.08
outer loop
vertex -9.7 -5.6 -1.6
vertex -11.03 -1.94 -1.6
vertex -10.39 -6 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.03 -1.94 -1.6
vertex -9.7 -5.6 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -6.68 -7.97 -12.4
vertex -9.01 -5.2 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.41 -0.34 -0.84
outer loop
vertex -9.01 -5.2 -12.4
vertex -6.68 -7.97 -12.4
vertex -10.39 -6 -11.4
endloop
endfacet
facet normal -0.41 -0.34 -0.84
outer loop
vertex -7.71 -9.19 -11.4
vertex -10.39 -6 -11.4
vertex -6.68 -7.97 -12.4
endloop
endfacet
facet normal -0.76 -0.64 0.08
outer loop
vertex -10.39 -6 -11.4
vertex -7.71 -9.19 -11.4
vertex -9.7 -5.6 -1.6
endloop
endfacet
facet normal -0.76 -0.64 0.08
outer loop
vertex -7.2 -8.58 -1.6
vertex -9.7 -5.6 -1.6
vertex -7.71 -9.19 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -9.7 -5.6 -1.6
vertex -7.2 -8.58 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.56 -9.77 -12.4
vertex -6.68 -7.97 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.27 -0.46 -0.84
outer loop
vertex -6.68 -7.97 -12.4
vertex -3.56 -9.77 -12.4
vertex -7.71 -9.19 -11.4
endloop
endfacet
facet normal -0.27 -0.46 -0.84
outer loop
vertex -4.1 -11.28 -11.4
vertex -7.71 -9.19 -11.4
vertex -3.56 -9.77 -12.4
endloop
endfacet
facet normal -0.5 -0.86 0.08
outer loop
vertex -7.71 -9.19 -11.4
vertex -4.1 -11.28 -11.4
vertex -7.2 -8.58 -1.6
endloop
endfacet
facet normal -0.5 -0.86 0.08
outer loop
vertex -3.83 -10.52 -1.6
vertex -7.2 -8.58 -1.6
vertex -4.1 -11.28 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.2 -8.58 -1.6
vertex -3.83 -10.52 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 -10.4 -12.4
vertex -3.56 -9.77 -12.4
vertex 0 0 -12.4
endloop
endfacet
facet normal -0.09 -0.53 -0.84
outer loop
vertex -3.56 -9.77 -12.4
vertex 0 -10.4 -12.4
vertex -4.1 -11.28 -11.4
endloop
endfacet
facet normal -0.09 -0.53 -0.84
outer loop
vertex 0 -12 -11.4
vertex -4.1 -11.28 -11.4
vertex 0 -10.4 -12.4
endloop
endfacet
facet normal -0.17 -0.98 0.08
outer loop
vertex -4.1 -11.28 -11.4
vertex 0 -12 -11.4
vertex -3.83 -10.52 -1.6
endloop
endfacet
facet normal -0.17 -0.98 0.08
outer loop
vertex 0 -11.2 -1.6
vertex -3.83 -10.52 -1.6
vertex 0 -12 -11.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.83 -10.52 -1.6
vertex 0 -11.2 -1.6
vertex 0 0 -1.6
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 22.91 0 0.4
vertex 22.91 0 -2
vertex 0 22.91 0.4
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 22.91 0 -2
vertex 0 22.91 -2
vertex 0 22.91 0.4
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -22.91 0 0.4
vertex -22.91 0 -2
vertex 0 -22.91 0.4
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -22.91 0 -2
vertex 0 -22.91 -2
vertex 0 -22.91 0.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -22.91 0 0.4
vertex 0 -22.91 0.4
vertex 0 22.91 0.4
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -22.91 0.4
vertex 22.91 0 0.4
vertex 0 22.91 0.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 -22.91 -2
vertex -22.91 0 -2
vertex 22.91 0 -2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -22.91 0 -2
vertex 0 22.91 -2
vertex 22.91 0 -2
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 0 -22.91 0.4
vertex 0 -22.91 -2
vertex 22.91 0 0.4
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 0 -22.91 -2
vertex 22.91 0 -2
vertex 22.91 0 0.4
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 0 22.91 0.4
vertex 0 22.91 -2
vertex -22.91 0 0.4
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 0 22.91 -2
vertex -22.91 0 -2
vertex -22.91 0 0.4
endloop
endfacet
facet normal 0.26 -0.97 0
outer loop
vertex 0 -2.6 0.4
vertex 1.3 -2.25 0.4
vertex 0 -2.6 1.8
endloop
endfacet
facet normal 0.26 -0.97 0
outer loop
vertex 1.3 -2.25 1.8
vertex 0 -2.6 1.8
vertex 1.3 -2.25 0.4
endloop
endfacet
facet normal 0.1 -0.36 0.93
outer loop
vertex 0 -2.6 1.8
vertex 1.3 -2.25 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 1.3 -2.25 0.4
vertex 2.25 -1.3 0.4
vertex 1.3 -2.25 1.8
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 2.25 -1.3 1.8
vertex 1.3 -2.25 1.8
vertex 2.25 -1.3 0.4
endloop
endfacet
facet normal 0.26 -0.26 0.93
outer loop
vertex 1.3 -2.25 1.8
vertex 2.25 -1.3 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 2.25 -1.3 0.4
vertex 2.6 0 0.4
vertex 2.25 -1.3 1.8
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 2.6 0 1.8
vertex 2.25 -1.3 1.8
vertex 2.6 0 0.4
endloop
endfacet
facet normal 0.36 -0.1 0.93
outer loop
vertex 2.25 -1.3 1.8
vertex 2.6 0 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 2.6 0 0.4
vertex 2.25 1.3 0.4
vertex 2.6 0 1.8
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 2.25 1.3 1.8
vertex 2.6 0 1.8
vertex 2.25 1.3 0.4
endloop
endfacet
facet normal 0.36 0.1 0.93
outer loop
vertex 2.6 0 1.8
vertex 2.25 1.3 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 2.25 1.3 0.4
vertex 1.3 2.25 0.4
vertex 2.25 1.3 1.8
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 1.3 2.25 1.8
vertex 2.25 1.3 1.8
vertex 1.3 2.25 0.4
endloop
endfacet
facet normal 0.26 0.26 0.93
outer loop
vertex 2.25 1.3 1.8
vertex 1.3 2.25 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 0.26 0.97 0
outer loop
vertex 1.3 2.25 0.4
vertex 0 2.6 0.4
vertex 1.3 2.25 1.8
endloop
endfacet
facet normal 0.26 0.97 0
outer loop
vertex 0 2.6 1.8
vertex 1.3 2.25 1.8
vertex 0 2.6 0.4
endloop
endfacet
facet normal 0.1 0.36 0.93
outer loop
vertex 1.3 2.25 1.8
vertex 0 2.6 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.26 0.97 0
outer loop
vertex 0 2.6 0.4
vertex -1.3 2.25 0.4
vertex 0 2.6 1.8
endloop
endfacet
facet normal -0.26 0.97 0
outer loop
vertex -1.3 2.25 1.8
vertex 0 2.6 1.8
vertex -1.3 2.25 0.4
endloop
endfacet
facet normal -0.1 0.36 0.93
outer loop
vertex 0 2.6 1.8
vertex -1.3 2.25 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -1.3 2.25 0.4
vertex -2.25 1.3 0.4
vertex -1.3 2.25 1.8
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex -2.25 1.3 1.8
vertex -1.3 2.25 1.8
vertex -2.25 1.3 0.4
endloop
endfacet
facet normal -0.26 0.26 0.93
outer loop
vertex -1.3 2.25 1.8
vertex -2.25 1.3 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.97 0.26 0
outer loop
vertex -2.25 1.3 0.4
vertex -2.6 0 0.4
vertex -2.25 1.3 1.8
endloop
endfacet
facet normal -0.97 0.26 0
outer loop
vertex -2.6 0 1.8
vertex -2.25 1.3 1.8
vertex -2.6 0 0.4
endloop
endfacet
facet normal -0.36 0.1 0.93
outer loop
vertex -2.25 1.3 1.8
vertex -2.6 0 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -2.6 0 0.4
vertex -2.25 -1.3 0.4
vertex -2.6 0 1.8
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -2.25 -1.3 1.8
vertex -2.6 0 1.8
vertex -2.25 -1.3 0.4
endloop
endfacet
facet normal -0.36 -0.1 0.93
outer loop
vertex -2.6 0 1.8
vertex -2.25 -1.3 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -2.25 -1.3 0.4
vertex -1.3 -2.25 0.4
vertex -2.25 -1.3 1.8
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -1.3 -2.25 1.8
vertex -2.25 -1.3 1.8
vertex -1.3 -2.25 0.4
endloop
endfacet
facet normal -0.26 -0.26 0.93
outer loop
vertex -2.25 -1.3 1.8
vertex -1.3 -2.25 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex -1.3 -2.25 0.4
vertex 0 -2.6 0.4
vertex -1.3 -2.25 1.8
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex 0 -2.6 1.8
vertex -1.3 -2.25 1.8
vertex 0 -2.6 0.4
endloop
endfacet
facet normal -0.1 -0.36 0.93
outer loop
vertex -1.3 -2.25 1.8
vertex 0 -2.6 1.8
vertex 0 0 2.8
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex 22.32 -0.5 1.49
vertex 22.28 -0.5 0.49
vertex 22.32 0.5 1.49
endloop
endfacet
facet normal 1 0 -0.04
outer loop
vertex 22.28 -0.5 0.49
vertex 22.28 0.5 0.49
vertex 22.32 0.5 1.49
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -0.28 0.5 2.31
vertex -0.32 0.5 1.31
vertex -0.28 -0.5 2.31
endloop
endfacet
facet normal -1 0 0.04
outer loop
vertex -0.32 0.5 1.31
vertex -0.32 -0.5 1.31
vertex -0.28 -0.5 2.31
endloop
endfacet
facet normal 0.04 0 1
outer loop
vertex -0.28 0.5 2.31
vertex -0.28 -0.5 2.31
vertex 22.32 0.5 1.49
endloop
endfacet
facet normal 0.04 0 1
outer loop
vertex -0.28 -0.5 2.31
vertex 22.32 -0.5 1.49
vertex 22.32 0.5 1.49
endloop
endfacet
facet normal -0.04 0 -1
outer loop
vertex -0.32 -0.5 1.31
vertex -0.32 0.5 1.31
vertex 22.28 -0.5 0.49
endloop
endfacet
facet normal -0.04 0 -1
outer loop
vertex -0.32 0.5 1.31
vertex 22.28 0.5 0.49
vertex 22.28 -0.5 0.49
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.28 -0.5 2.31
vertex -0.32 -0.5 1.31
vertex 22.32 -0.5 1.49
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -0.32 -0.5 1.31
vertex 22.28 -0.5 0.49
vertex 22.32 -0.5 1.49
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22.32 0.5 1.49
vertex 22.28 0.5 0.49
vertex -0.28 0.5 2.31
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22.28 0.5 0.49
vertex -0.32 0.5 1.31
vertex -0.28 0.5 2.31
endloop
endfacet
facet normal 0.67 0 -0.74
outer loop
vertex 23.47 -0.5 0.11
vertex 22.73 -0.5 -0.56
vertex 23.47 0.5 0.11
endloop
endfacet
facet normal 0.67 0 -0.74
outer loop
vertex 22.73 -0.5 -0.56
vertex 22.73 0.5 -0.56
vertex 23.47 0.5 0.11
endloop
endfacet
facet normal -0.67 0 0.74
outer loop
vertex 22.17 0.5 1.56
vertex 21.43 0.5 0.89
vertex 22.17 -0.5 1.56
endloop
endfacet
facet normal -0.67 0 0.74
outer loop
vertex 21.43 0.5 0.89
vertex 21.43 -0.5 0.89
vertex 22.17 -0.5 1.56
endloop
endfacet
facet normal 0.74 0 0.67
outer loop
vertex 22.17 0.5 1.56
vertex 22.17 -0.5 1.56
vertex 23.47 0.5 0.11
endloop
endfacet
facet normal 0.74 0 0.67
outer loop
vertex 22.17 -0.5 1.56
vertex 23.47 -0.5 0.11
vertex 23.47 0.5 0.11
endloop
endfacet
facet normal -0.74 0 -0.67
outer loop
vertex 21.43 -0.5 0.89
vertex 21.43 0.5 0.89
vertex 22.73 -0.5 -0.56
endloop
endfacet
facet normal -0.74 0 -0.67
outer loop
vertex 21.43 0.5 0.89
vertex 22.73 0.5 -0.56
vertex 22.73 -0.5 -0.56
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22.17 -0.5 1.56
vertex 21.43 -0.5 0.89
vertex 23.47 -0.5 0.11
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 21.43 -0.5 0.89
vertex 22.73 -0.5 -0.56
vertex 23.47 -0.5 0.11
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 23.47 0.5 0.11
vertex 22.73 0.5 -0.56
vertex 22.17 0.5 1.56
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22.73 0.5 -0.56
vertex 21.43 0.5 0.89
vertex 22.17 0.5 1.56
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 23.4 -0.5 -8.7
vertex 22.4 -0.5 -8.7
vertex 23.4 0.5 -8.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.4 -0.5 -8.7
vertex 22.4 0.5 -8.7
vertex 23.4 0.5 -8.7
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 23.4 0.5 0.3
vertex 22.4 0.5 0.3
vertex 23.4 -0.5 0.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 22.4 0.5 0.3
vertex 22.4 -0.5 0.3
vertex 23.4 -0.5 0.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 23.4 0.5 0.3
vertex 23.4 -0.5 0.3
vertex 23.4 0.5 -8.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 23.4 -0.5 0.3
vertex 23.4 -0.5 -8.7
vertex 23.4 0.5 -8.7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22.4 -0.5 0.3
vertex 22.4 0.5 0.3
vertex 22.4 -0.5 -8.7
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 22.4 0.5 0.3
vertex 22.4 0.5 -8.7
vertex 22.4 -0.5 -8.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 23.4 -0.5 0.3
vertex 22.4 -0.5 0.3
vertex 23.4 -0.5 -8.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 22.4 -0.5 0.3
vertex 22.4 -0.5 -8.7
vertex 23.4 -0.5 -8.7
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 23.4 0.5 -8.7
vertex 22.4 0.5 -8.7
vertex 23.4 0.5 0.3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 22.4 0.5 -8.7
vertex 22.4 0.5 0.3
vertex 23.4 0.5 0.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.43 -2.1 -17.2
vertex 22.9 -2.6 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal 0.3 -0.94 0.18
outer loop
vertex 22.9 -2.6 -17.2
vertex 24.43 -2.1 -17.2
vertex 22.9 -1.2 -10
endloop
endfacet
facet normal 0.3 -0.94 0.18
outer loop
vertex 23.61 -0.97 -10
vertex 22.9 -1.2 -10
vertex 24.43 -2.1 -17.2
endloop
endfacet
facet normal 0.31 -0.94 -0.16
outer loop
vertex 22.9 -1.2 -10
vertex 23.61 -0.97 -10
vertex 22.9 -1.4 -8.8
endloop
endfacet
facet normal 0.31 -0.94 -0.16
outer loop
vertex 23.72 -1.13 -8.8
vertex 22.9 -1.4 -8.8
vertex 23.61 -0.97 -10
endloop
endfacet
facet normal 0.16 -0.49 0.86
outer loop
vertex 22.9 -1.4 -8.8
vertex 23.72 -1.13 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.37 -0.8 -17.2
vertex 24.43 -2.1 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal 0.8 -0.58 0.18
outer loop
vertex 24.43 -2.1 -17.2
vertex 25.37 -0.8 -17.2
vertex 23.61 -0.97 -10
endloop
endfacet
facet normal 0.8 -0.58 0.18
outer loop
vertex 24.04 -0.37 -10
vertex 23.61 -0.97 -10
vertex 25.37 -0.8 -17.2
endloop
endfacet
facet normal 0.8 -0.58 -0.16
outer loop
vertex 23.61 -0.97 -10
vertex 24.04 -0.37 -10
vertex 23.72 -1.13 -8.8
endloop
endfacet
facet normal 0.8 -0.58 -0.16
outer loop
vertex 24.23 -0.43 -8.8
vertex 23.72 -1.13 -8.8
vertex 24.04 -0.37 -10
endloop
endfacet
facet normal 0.42 -0.3 0.86
outer loop
vertex 23.72 -1.13 -8.8
vertex 24.23 -0.43 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 25.37 0.8 -17.2
vertex 25.37 -0.8 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal 0.98 0 0.18
outer loop
vertex 25.37 -0.8 -17.2
vertex 25.37 0.8 -17.2
vertex 24.04 -0.37 -10
endloop
endfacet
facet normal 0.98 0 0.18
outer loop
vertex 24.04 0.37 -10
vertex 24.04 -0.37 -10
vertex 25.37 0.8 -17.2
endloop
endfacet
facet normal 0.99 0 -0.16
outer loop
vertex 24.04 -0.37 -10
vertex 24.04 0.37 -10
vertex 24.23 -0.43 -8.8
endloop
endfacet
facet normal 0.99 0 -0.16
outer loop
vertex 24.23 0.43 -8.8
vertex 24.23 -0.43 -8.8
vertex 24.04 0.37 -10
endloop
endfacet
facet normal 0.52 0 0.86
outer loop
vertex 24.23 -0.43 -8.8
vertex 24.23 0.43 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 24.43 2.1 -17.2
vertex 25.37 0.8 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal 0.8 0.58 0.18
outer loop
vertex 25.37 0.8 -17.2
vertex 24.43 2.1 -17.2
vertex 24.04 0.37 -10
endloop
endfacet
facet normal 0.8 0.58 0.18
outer loop
vertex 23.61 0.97 -10
vertex 24.04 0.37 -10
vertex 24.43 2.1 -17.2
endloop
endfacet
facet normal 0.8 0.58 -0.16
outer loop
vertex 24.04 0.37 -10
vertex 23.61 0.97 -10
vertex 24.23 0.43 -8.8
endloop
endfacet
facet normal 0.8 0.58 -0.16
outer loop
vertex 23.72 1.13 -8.8
vertex 24.23 0.43 -8.8
vertex 23.61 0.97 -10
endloop
endfacet
facet normal 0.42 0.3 0.86
outer loop
vertex 24.23 0.43 -8.8
vertex 23.72 1.13 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.9 2.6 -17.2
vertex 24.43 2.1 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal 0.3 0.94 0.18
outer loop
vertex 24.43 2.1 -17.2
vertex 22.9 2.6 -17.2
vertex 23.61 0.97 -10
endloop
endfacet
facet normal 0.3 0.94 0.18
outer loop
vertex 22.9 1.2 -10
vertex 23.61 0.97 -10
vertex 22.9 2.6 -17.2
endloop
endfacet
facet normal 0.31 0.94 -0.16
outer loop
vertex 23.61 0.97 -10
vertex 22.9 1.2 -10
vertex 23.72 1.13 -8.8
endloop
endfacet
facet normal 0.31 0.94 -0.16
outer loop
vertex 22.9 1.4 -8.8
vertex 23.72 1.13 -8.8
vertex 22.9 1.2 -10
endloop
endfacet
facet normal 0.16 0.49 0.86
outer loop
vertex 23.72 1.13 -8.8
vertex 22.9 1.4 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.37 2.1 -17.2
vertex 22.9 2.6 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal -0.3 0.94 0.18
outer loop
vertex 22.9 2.6 -17.2
vertex 21.37 2.1 -17.2
vertex 22.9 1.2 -10
endloop
endfacet
facet normal -0.3 0.94 0.18
outer loop
vertex 22.19 0.97 -10
vertex 22.9 1.2 -10
vertex 21.37 2.1 -17.2
endloop
endfacet
facet normal -0.31 0.94 -0.16
outer loop
vertex 22.9 1.2 -10
vertex 22.19 0.97 -10
vertex 22.9 1.4 -8.8
endloop
endfacet
facet normal -0.31 0.94 -0.16
outer loop
vertex 22.08 1.13 -8.8
vertex 22.9 1.4 -8.8
vertex 22.19 0.97 -10
endloop
endfacet
facet normal -0.16 0.49 0.86
outer loop
vertex 22.9 1.4 -8.8
vertex 22.08 1.13 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.43 0.8 -17.2
vertex 21.37 2.1 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal -0.8 0.58 0.18
outer loop
vertex 21.37 2.1 -17.2
vertex 20.43 0.8 -17.2
vertex 22.19 0.97 -10
endloop
endfacet
facet normal -0.8 0.58 0.18
outer loop
vertex 21.76 0.37 -10
vertex 22.19 0.97 -10
vertex 20.43 0.8 -17.2
endloop
endfacet
facet normal -0.8 0.58 -0.16
outer loop
vertex 22.19 0.97 -10
vertex 21.76 0.37 -10
vertex 22.08 1.13 -8.8
endloop
endfacet
facet normal -0.8 0.58 -0.16
outer loop
vertex 21.57 0.43 -8.8
vertex 22.08 1.13 -8.8
vertex 21.76 0.37 -10
endloop
endfacet
facet normal -0.42 0.3 0.86
outer loop
vertex 22.08 1.13 -8.8
vertex 21.57 0.43 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 20.43 -0.8 -17.2
vertex 20.43 0.8 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal -0.98 0 0.18
outer loop
vertex 20.43 0.8 -17.2
vertex 20.43 -0.8 -17.2
vertex 21.76 0.37 -10
endloop
endfacet
facet normal -0.98 0 0.18
outer loop
vertex 21.76 -0.37 -10
vertex 21.76 0.37 -10
vertex 20.43 -0.8 -17.2
endloop
endfacet
facet normal -0.99 0 -0.16
outer loop
vertex 21.76 0.37 -10
vertex 21.76 -0.37 -10
vertex 21.57 0.43 -8.8
endloop
endfacet
facet normal -0.99 0 -0.16
outer loop
vertex 21.57 -0.43 -8.8
vertex 21.57 0.43 -8.8
vertex 21.76 -0.37 -10
endloop
endfacet
facet normal -0.52 0 0.86
outer loop
vertex 21.57 0.43 -8.8
vertex 21.57 -0.43 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 21.37 -2.1 -17.2
vertex 20.43 -0.8 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal -0.8 -0.58 0.18
outer loop
vertex 20.43 -0.8 -17.2
vertex 21.37 -2.1 -17.2
vertex 21.76 -0.37 -10
endloop
endfacet
facet normal -0.8 -0.58 0.18
outer loop
vertex 22.19 -0.97 -10
vertex 21.76 -0.37 -10
vertex 21.37 -2.1 -17.2
endloop
endfacet
facet normal -0.8 -0.58 -0.16
outer loop
vertex 21.76 -0.37 -10
vertex 22.19 -0.97 -10
vertex 21.57 -0.43 -8.8
endloop
endfacet
facet normal -0.8 -0.58 -0.16
outer loop
vertex 22.08 -1.13 -8.8
vertex 21.57 -0.43 -8.8
vertex 22.19 -0.97 -10
endloop
endfacet
facet normal -0.42 -0.3 0.86
outer loop
vertex 21.57 -0.43 -8.8
vertex 22.08 -1.13 -8.8
vertex 22.9 0 -8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 22.9 -2.6 -17.2
vertex 21.37 -2.1 -17.2
vertex 22.9 0 -17.2
endloop
endfacet
facet normal -0.3 -0.94 0.18
outer loop
vertex 21.37 -2.1 -17.2
vertex 22.9 -2.6 -17.2
vertex 22.19 -0.97 -10
endloop
endfacet
facet normal -0.3 -0.94 0.18
outer loop
vertex 22.9 -1.2 -10
vertex 22.19 -0.97 -10
vertex 22.9 -2.6 -17.2
endloop
endfacet
facet normal -0.31 -0.94 -0.16
outer loop
vertex 22.19 -0.97 -10
vertex 22.9 -1.2 -10
vertex 22.08 -1.13 -8.8
endloop
endfacet
facet normal -0.31 -0.94 -0.16
outer loop
vertex 22.9 -1.4 -8.8
vertex 22.08 -1.13 -8.8
vertex 22.9 -1.2 -10
endloop
endfacet
facet normal -0.16 -0.49 0.86
outer loop
vertex 22.08 -1.13 -8.8
vertex 22.9 -1.4 -8.8
vertex 22.9 0 -8
endloop
endfacet
endsolid assignly_cap
```

## Privacy

```mermaid
flowchart TB
    You([You]) -- password --> Phone[(Your phone)]
    Phone -- encrypted connection --> Uni[The university]
    Uni -- marks, files, fees --> Phone
    Phone -. once a day: a code, the app version<br>and the install time .-> Dev[Developer's<br>server]
    classDef safe fill:#0E9384,color:#fff,stroke:#0b7468
    class Phone safe
```

- Your password is encrypted with a key from the Android Keystore and is sent only to the university.
- Timetable, marks and files stay on your phone. Backups to the cloud are switched off.
- Once a day the app tells the developer's server that it is in use. It sends a code made from your registration
  number, the app version and the install time, so that each student is counted once. Your name, number, password and
  marks are never sent. The code is a pseudonym: someone who knows a registration number could work out its code.

More in the [privacy policy](PrivacyPolicy.md).

## Source code

> [!WARNING]
> **The source code in this repository is not what the published release is built with.**
> The code here is from version 2.5 and older. Every version since 2.6 is built from a separate, private code base, which
> [How it works](#how-it-works) and [Architecture](#architecture) describe. Building the code here does not give you the released app.

Found a problem? [Open an issue](https://github.com/danycli/Assignly/issues).

## Disclaimer

Assignly is a student project. It is not made, endorsed or supported by COMSATS University Islamabad. For anything
official, such as a deadline, a mark or a payment, the student portal has the last word.
