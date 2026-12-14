<div align="center">

# Nijatva OS

**Not an operating system. The map of one.**

A suite of Android apps that each install alone, work offline, show no ads and never track you —
built so the phone feels like one thing instead of thirty.

[Website](https://nijatva.github.io) · [Apps](https://nijatva.github.io/apps.html) · [Architecture](https://nijatva.github.io/architecture.html)

</div>

---

## What this repository is

A single page that answers one question: **what exists, what works, and what is missing.**

The suite lives in 28 separate repositories. Before this page, knowing whether a feature existed
meant opening them one by one. This is the index.

## What this repository is not

**It is not a ROM.** Nijatva does not replace Android. It is a shell — a launcher, a settings app, a
keyboard — plus apps that hold Android's default roles. No system privileges, no custom kernel, no
AOSP fork.

That distinction matters for what is possible:

| A custom ROM can | An ordinary app can |
|---|---|
| toggle Wi-Fi and Bluetooth | open the screen where you do |
| change the refresh rate | nothing |
| set Do Not Disturb | open the screen where you do |
| freeze apps | nothing |
| replace the lock screen | nothing |

Every feature on this page is in the right-hand column, or it is not here.

---

## The layers

```
SHELL        launcher · settings · keyboard · appstore
APPS         notes files photos camera music video contacts dialer messages
             clock calendar tasks expenses pdf qr recorder rss calc translate
FOUNDATION   core (theme, UI kit, logging) · design (tokens, icons) · qa · templates
             suite (signed index) · hub (local search) · interop-tests
```

The foundation is what makes thirty apps feel like one. Without it they would be thirty apps with
thirty palettes, which is what they were three weeks ago.

---

## The apps

Twelve ship a release. Thirteen have code and no release. Three are planned.

### Released

| App | Version | What it does |
|---|---|---|
| **Photos** | v1.0.0 | local library, albums, on-device labels, vault, trash |
| **Camera** | v0.4.10 | Camera2, manual controls, RAW, night stacking |
| **Browser** | v2.0.3 | WebView browser, containers, tracker blocking, reader mode |
| **Dialer** | v1.6 | phone, call log, blocked list, fake call |
| **Contacts** | v1.3 | contacts, VCF import and export |
| **Messages** | v1.3 | SMS, categories, OTP detection |
| **Music** | v1.1.2 | offline playback |
| **Photo Editor** | v1.6.0 | crop, adjust, filters |
| **Calculator** | v1.0.1 | history, unit conversion |
| **Notes** | v0.3.0 | Markdown, encrypted vault, publishes to the hub |
| **Clock** | v0.1.0 | world clock, alarms, timer, stopwatch |
| **Settings** | v0.1.0 | every suite app in one list, 18 categories of system screens |

### Built, not yet released

| App | State |
|---|---|
| **Launcher** | 57 files, five screens, At a Glance, hub search — build in progress |
| **Files** | 22 screens, the most complete app that has never shipped |
| **Keyboard** | Hinglish transliteration, learned word store |
| **Tasks** | four filters, reminders — CI green |
| **Calendar** | month grid, day list — CI green |
| **Expenses** | ledger in integer paise, CSV — CI green |
| **PDF** | platform renderer — CI green |
| **QR** | ZXing core — CI green |
| **Recorder** | microphone capture — CI green |
| **RSS** | on-demand feeds — CI green |
| **Video** | Media3 playback |
| **AI** | 89 files, 13 screens — needs a decision on on-device vs API |
| **Translate** | Indian languages |

### Planned

**Vault** (the crypto lives inside notes today) · **Appstore** · **Sampark** (contacts, dialer and
messages as one Kotlin app)

---

## Feature matrix against a Pixel

What a Pixel has, and where Nijatva stands.

| Pixel feature | Nijatva | Notes |
|---|---|---|
| Material You dynamic colour | **yes** | launcher, settings; the rest follow as they migrate |
| At a Glance | **yes** | time, date, next alarm. Calendar is blocked on a permission |
| App drawer with search | **yes** | local, plus a hub that searches inside notes, files and photos |
| Long-press shortcuts | **yes** | `QuickActions.kt` |
| Folders, dock, widgets | **yes** | |
| Quick Settings shade | **partial** | the launcher has its own shade; the system one is Android's |
| Recents / overview | **no** | needs `PACKAGE_USAGE_STATS`, which the policy allows |
| Adaptive icon masks | **partial** | `IconShapes.kt`; not confirmed against the system mask |
| Wallpaper-based theming | **yes** | Material You, API 31+ |
| Google apps | **no** | by design — no Play Services, no account |

---

## The rule everything follows

> **No ads. No tracking.**

Android and Google libraries are fine. Ad SDKs are the only ban. Seven apps hold `INTERNET` and each
one uses it only when you press something.

## How it is built

| | |
|---|---|
| **Language** | Kotlin for new apps, Java for the framework-only shared modules |
| **UI** | Jetpack Compose and Material 3 |
| **Design** | one token set: 12 colour roles, three themes, four accents, 28dp cards |
| **Signing** | one key for the whole suite, held in CI secrets, never in a repository |
| **Quality** | every app: lint, a copy guard, a contrast check, an APK scan |

The full rules, including the ten traps that have already broken a build, are in
[`nijatva-ai-prompt.md`](https://github.com/nijatva/nijatva-os/blob/main/AI-PROMPT.md).

---

## Where to start reading

| Repository | Why |
|---|---|
| [nijatva-core](https://github.com/nijatva/nijatva-core) | the theme, the UI kit, the logging |
| [nijatva-launcher](https://github.com/nijatva/nijatva-launcher) | the home screen |
| [nijatva-design](https://github.com/nijatva/nijatva-design) | tokens, icons, the validators |
| [nijatva-qa](https://github.com/nijatva/nijatva-qa) | how a release is checked |

<div align="center">

**Made in India · No ads · No tracking · Offline-first**

</div>
