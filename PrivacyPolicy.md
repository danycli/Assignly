# Privacy Policy

**Assignly for Android, version 2.7**
**Effective date:** December 27, 2026

Assignly for Android is a free app by danycli for students of COMSATS University Islamabad, Abbottabad Campus. It is a student project, not made, endorsed or supported by the university. This page says what the app keeps, what it sends, and to whom.

Using a computer? Assignly for Windows has [its own privacy policy](https://github.com/danycli/AssignlyDesktop/blob/main/PrivacyPolicy.md). The earlier policy, for version 2.5 and older, is [still available here](https://github.com/danycli/Assignly/blob/52eaae8ff14e254a283d5845fd0c32bc7ca21af1/PrivacyPolicy.md).

## In short

- Your password is encrypted on your phone and is sent only to the university.
- Your marks, attendance, fees and files are kept on your phone. The developer never receives them.
- Once a day, when you open it, the app tells the developer's server that it is in use, with a code made from your registration number.
- There are no ads and no tracking of what you do in the app.

## What is kept on your phone

| What | How |
|---|---|
| Your passwords for the university's sign-ins | Encrypted with a key from the Android Keystore, the phone's secure storage |
| The key of your current session, your registration number, profile, photo, courses, timetable, attendance, marks, results, fees and assignments | In the app's private storage, which other apps cannot open. Assignly does not encrypt them itself. |
| Registration numbers used on this phone | Up to 10, to suggest them on the sign-in page. You can turn this off in Settings, and remove each one on the sign-in page. |
| Cookies of the university's portals | To keep you signed in there, and to remember that the portal's security check was passed |
| Settings and the app's list of notifications | In the app's private storage |
| Files you save | In the folder `Assignly Downloads` in your Downloads. On Android 9 and older they may be in the app's own folder instead. |

Backup of this data to the cloud is switched off.

**App lock** uses your phone's own fingerprint, face, PIN or pattern. Android checks it and only tells Assignly whether it was right. Assignly never receives your fingerprint, face or PIN.

**Notifications** can contain marks, courses and fees. Whether they can be read on the locked screen depends on your phone's settings.

## What is sent, and to whom

### The university

The app signs in, reads your data and hands in the files you choose directly with the university's servers, over HTTPS:

- `mobiapi7878.cuiatd.edu.pk`, the university's app service
- `sis.cuiatd.edu.pk`, the student portal
- `atd-vc.comsats.edu.pk` and `atd-student.comsats.edu.pk`, the portal for hybrid courses, only if you connect it

Nothing of this passes through a server of the developer.

### Security checks on the portals

The student portal is protected by Cloudflare, and the sign-in of the hybrid portal uses Google reCAPTCHA. As in any browser, these companies receive technical data such as your IP address when their check runs. Only you can answer such a check; Assignly never does it for you.

Portal pages are opened with WebView, the browser that is part of Android. It has its own protection against dangerous websites, for which it may contact Google.

### Counting users

To know how many students use Assignly, the app contacts the developer's server (`assignly-analytics.vercel.app`) once a day, when you open it while signed in. It sends:

- a code made from your registration number
- that you use the Android app, and its version
- when the app was first installed on this phone

The server also stores the time of each contact. Your name, registration number, password, marks and files are **not** sent.

The code is always the same for the same student, so that someone who installs Assignly again, or uses it on a phone and a computer, is counted once. It does not show your registration number, but it is not fully anonymous: someone who has the stored codes could find out whether a certain registration number is among them.

The server runs on Vercel and its database on Supabase. Like every website, they receive your IP address when they are contacted. The app does not send it separately, and the developer's program does not store it in the database. There is currently no switch to turn the counting off, and no fixed time after which the entries are deleted.

### Looking for updates

About once a day, and whenever you tap "Check for updates", the app asks `assignly.site` whether there is a new version, and GitHub if that gives no answer. Turning off "App updates" in Settings stops the notifications and the check in the background, but the app still looks when you open it. The website runs on Vercel. It and GitHub receive your IP address, but nothing about you from the app.

## Permissions

| Permission | What it is for |
|---|---|
| Internet and network state | Reading your data, and noticing when you are offline |
| Notifications | News and reminders, if you allow them |
| Exact alarms, start after a restart, keep awake | Reminders and background updates that come on time |
| Biometrics | The app lock, if you turn it on |

Assignly does not ask for your location, contacts, camera, microphone or access to all your files. When you hand in work, it only gets the file you choose.

## Deleting your data

- **Signing out** removes your academic data, photo, notifications and session from the app. If you chose "Remember me", your registration number and encrypted password stay for the next sign-in. The suggested registration numbers and what the student portal's security check remembers about this phone also stay.
- **Uninstalling** removes everything the app keeps in its private storage.
- **Files in `Assignly Downloads`** stay until you delete them yourself. Files in the app's own folder are removed with the app.

What the university stores about you is up to the university; its own policies apply.

## Security

Connections use HTTPS, and passwords are encrypted. Still, no app and no phone is completely safe. Protect your phone with a screen lock, and download Assignly only from [assignly.site](https://www.assignly.site) or the [releases on GitHub](https://github.com/danycli/Assignly/releases).

## Changes

If the app starts to handle data differently, this page is updated along with it, and the date at the top changes. Earlier versions can be seen in the history of this file.

## Contact

Questions or concerns? [Open an issue](https://github.com/danycli/Assignly/issues). Issues are public, so please do not write your registration number, password or other personal data there.
