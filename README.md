<div align="center">

# Nijatva OS

**Not an operating system. The map of one.**

A suite of Android apps that each install alone, work offline, show no ads and never track you —
built so a phone feels like one thing instead of thirty.

[Website](https://nijatva.github.io) · [Apps](https://nijatva.github.io/apps.html) · [Architecture](https://nijatva.github.io/architecture.html)

</div>

---

## What this repository is

One page that answers three questions: **what exists, what works, and what is broken.**

The suite lives in 45 repositories. Before this page, finding out whether a feature existed meant
opening them one by one. This is the index.

## What it is not

**It is not a ROM.** Nijatva does not replace Android. It is a shell — a launcher, a settings app, a
keyboard — plus apps that hold Android's default roles. No system privileges, no kernel, no AOSP fork.

That distinction decides what is possible:

| A custom ROM can | An ordinary app can |
|---|---|
| toggle Wi-Fi and Bluetooth | open the screen where you do it |
| change the refresh rate | nothing |
| set Do Not Disturb | open the screen where you do it |
| freeze an app | nothing |
| replace the lock screen | nothing |

Every feature below is in the right-hand column, or it is not here.

---

## The layers

```
SHELL        launcher · settings · keyboard · appstore
APPS         notes files photos camera music video contacts dialer messages
             clock calendar tasks expenses pdf qr recorder rss calc translate
FOUNDATION   core · design · qa · templates · suite · hub · unisearch
             interop-tests · vault · reader-engine · web-store
```

The foundation is what makes thirty apps feel like one. Without it they are thirty apps with thirty
palettes, which is what they were three weeks ago.

---

## The apps

**Twelve ship a release. Thirteen have code. Three are planned.**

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
| **Settings** | v0.1.0 | 18 categories of system screens, every suite app in one list |

### Built, no release yet

| App | State |
|---|---|
| **Launcher** | 57 files, five screens, At a Glance, hub search — build failing on signing |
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

**Vault** — the crypto lives inside Notes today, and the repository holds a working app
**Sampark** — contacts, dialer and messages as one Kotlin app
**Appstore** — installs from the signed index

---

## The foundation

| Repository | What it is | Doc |
|---|---|---|
| **core** | `:signature` theme and identity, `:ui` view builders, `:logging` crash capture. No AndroidX, no Compose, no Kotlin — so a Java app and a Kotlin app use it the same way. | [BUILDING-WITH](https://github.com/nijatva/nijatva-core/blob/main/BUILDING-WITH.md) |
| **design** | the tokens, the icons, and the scripts that prove the palette still passes 4.5:1 | [BUILDING-WITH](https://github.com/nijatva/nijatva-design/blob/main/BUILDING-WITH.md) |
| **qa** | APK scanning, permission policy, crash grouping, UI drift | [BUILDING-WITH](https://github.com/nijatva/nijatva-qa/blob/main/BUILDING-WITH.md) |
| **templates** | the copier project every new app starts from | [BUILDING-WITH](https://github.com/nijatva/nijatva-templates/blob/main/BUILDING-WITH.md) |
| **suite** | the signed index and the release policy | [BUILDING-WITH](https://github.com/nijatva/nijatva-suite/blob/main/BUILDING-WITH.md) |
| **hub** | the local search index behind a signature permission | [BUILDING-WITH](https://github.com/nijatva/nijatva-hub/blob/main/BUILDING-WITH.md) |
| **unisearch** | answers Android's own search intent | [BUILDING-WITH](https://github.com/nijatva/nijatva-unisearch/blob/main/BUILDING-WITH.md) |
| **interop-tests** | the contracts between apps, which no single build checks | [BUILDING-WITH](https://github.com/nijatva/nijatva-interop-tests/blob/main/BUILDING-WITH.md) |
| **vault** | AES-256-GCM storage behind a signature provider | [BUILDING-WITH](https://github.com/nijatva/nijatva-vault/blob/main/BUILDING-WITH.md) |
| **appstore** | installs from the signed index after verifying the APK | [BUILDING-WITH](https://github.com/nijatva/nijatva-appstore/blob/main/BUILDING-WITH.md) |

**Start here to build an app:** read `templates/BUILDING-WITH.md`, generate the project, then
`core/BUILDING-WITH.md` for the theme and the view kit.

---

## Feature matrix against a Pixel

| Pixel feature | Nijatva | Notes |
|---|---|---|
| Material You dynamic colour | **yes** | launcher and settings; the rest follow as they migrate |
| At a Glance | **yes** | time, date, next alarm. Calendar is blocked on a permission |
| App drawer with search | **yes** | local, plus a hub that searches inside notes, files and photos |
| Long-press shortcuts | **yes** | `QuickActions.kt` |
| Folders, dock, widgets | **yes** | |
| Quick Settings shade | **partial** | the launcher has its own; the system one is Android's |
| Recents / overview | **no** | needs `PACKAGE_USAGE_STATS`, which the policy already allows |
| Adaptive icon masks | **partial** | `IconShapes.kt`, not confirmed against the system mask |
| Wallpaper-based theming | **yes** | Material You, API 31+ |
| Google apps | **no** | by design — no Play Services, no account |

---

## Known problems, today

This section exists because a page that lists only successes is a page nobody trusts.

| Repository | Problem | Cause |
|---|---|---|
| **launcher** | release build fails | `KeytoolException: Failed to read key nijatva` — the signing secret |
| **templates** | "the generated files are well formed" fails | a generated app does not match the template |
| **calc** | CI fails | `could not read Username for github.com` — the sibling checkout has no token |
| **index** | "Crawl and pack" fails | needs investigating |
| **clock** | `verify-indexed` fails | historical: it ran before the APK was attached to the release |
| **.github, os, sampark, interop-tests, appstore-catalog** | no CI at all | no workflow |

Everything else — **34 repositories** — is green.

## The rule everything follows

> **No ads. No tracking.**

Android and Google libraries are fine. Ad SDKs are the only ban. Seven apps hold `INTERNET`, and
each one uses it only when you press something.

## How it is built

| | |
|---|---|
| **Language** | Kotlin for new apps, Java for the framework-only shared modules |
| **UI** | Jetpack Compose and Material 3 |
| **Design** | one token set: 12 colour roles, three themes, four accents, 28dp cards |
| **Signing** | one key for the whole suite, held in CI secrets, never in a repository |
| **Quality** | every app: lint, a copy guard, a contrast check, an APK scan |

The rules, including the ten traps that have already broken a build, are in
[AI-PROMPT.md](https://github.com/nijatva/nijatva-os/blob/main/AI-PROMPT.md).

---

<div align="center">

**Made in India · No ads · No tracking · Offline-first**

</div>
