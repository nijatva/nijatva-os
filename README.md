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

# Building a new app

This is the part worth reading twice. Every repository you need, in the order you need it.

## Step 0 — the four you must understand first

| Repository | What it gives you | Read |
|---|---|---|
| **nijatva-design** | the palette, the radius, the icons, the contrast check | [BUILDING-WITH](https://github.com/nijatva/nijatva-design/blob/main/BUILDING-WITH.md) |
| **nijatva-core** | `:signature` theme, `:ui` view builders, `:logging` | [BUILDING-WITH](https://github.com/nijatva/nijatva-core/blob/main/BUILDING-WITH.md) |
| **nijatva-templates** | the project every new app starts from | [BUILDING-WITH](https://github.com/nijatva/nijatva-templates/blob/main/BUILDING-WITH.md) |
| **nijatva-qa** | the checks a release must pass | [BUILDING-WITH](https://github.com/nijatva/nijatva-qa/blob/main/BUILDING-WITH.md) |

## Step 1 — generate the project

```bash
pip install copier
copier copy gh:nijatva/nijatva-templates ./nijatva-myapp
```

Answer the questions. `signing_cert_sha256` is the one people skip, and the app will build but never
publish without it.

The template already gives you a working screen, the privacy banner, Hindi strings, the CI
workflows, the permission policy, and the five traps that have broken a build in this suite.

## Step 2 — pick a class, then the permissions

The class decides what the app may ask for. It is not a label; CI fails the build if the manifest
asks for anything outside it.

```
utility         no network, no storage beyond its own
media           reads media, no network
media-online    reads media, network on demand
phone           calls, SMS, contacts
browser         network, unrestricted by class
file-manager    broad storage
vault           the vault permission, nothing else
launcher        contacts, wallpaper, usage stats
```

**Change the policy table first, then the manifest.** Never the other way round.

## Step 3 — the theme

```java
SignatureTheme.background(context)   // the window
SignatureTheme.surface(context)      // a card
SignatureTheme.accent(context)       // the chosen accent
SignatureTheme.onAccent(accent)      // text on an accent fill — measured, never white
SignatureTheme.onSurface(context)    // body text
SignatureTheme.muted(context)        // secondary text
SignatureTheme.hairline(context)     // borders
```

Compose apps use Material You on API 31+ and these colours below it. `nijatva-settings` is the
reference: one theme, no accent picker, the wallpaper decides.

## Step 4 — add the cross-app pieces, only if the app needs them

| Repository | Add it when | Read |
|---|---|---|
| **nijatva-hub** | the app's content should appear in the launcher's search | [BUILDING-WITH](https://github.com/nijatva/nijatva-hub/blob/main/BUILDING-WITH.md) |
| **nijatva-unisearch** | the app should answer the phone's search button | [BUILDING-WITH](https://github.com/nijatva/nijatva-unisearch/blob/main/BUILDING-WITH.md) |
| **nijatva-vault** | the app stores something a person would not want in a backup | [BUILDING-WITH](https://github.com/nijatva/nijatva-vault/blob/main/BUILDING-WITH.md) |
| **nijatva-reader-engine** | the app needs to extract an article from a web page | source |
| **nijatva-web-store** | the app is the browser and needs userscripts | source |

Most apps need **none** of these. Adding the hub to a calculator is how a suite becomes a pile.

## Step 5 — ship it

| Repository | What it does | Read |
|---|---|---|
| **nijatva-suite** | the signed index. A release is not published until the index says so. | [BUILDING-WITH](https://github.com/nijatva/nijatva-suite/blob/main/BUILDING-WITH.md) |
| **nijatva-appstore** | installs from that index after verifying the APK and its certificate | [BUILDING-WITH](https://github.com/nijatva/nijatva-appstore/blob/main/BUILDING-WITH.md) |
| **nijatva-index** | the crawler that packs the index | source |
| **nijatva-appstore-catalog** | the catalogue the index is built from | source |
| **nijatva-interop-tests** | proves the new app did not break a contract with an existing one | [BUILDING-WITH](https://github.com/nijatva/nijatva-interop-tests/blob/main/BUILDING-WITH.md) |

**Tag; never create a release by hand.** `gh release create` makes the CI publish job fail with
`a release with the same tag name already exists`, and the release then has no APK.

## The whole path, on one line

```
design -> core -> templates -> [class + permissions] -> [hub | vault | unisearch]
       -> suite -> appstore -> interop-tests
```

## What a new app must never do

```
copy SignatureTheme into the app      depend on com.nijatva:signature
write a colour literal                read the theme
commit a keystore or an APK           CI holds the key
create a release by hand              push a tag
ask for a permission outside its class  change the policy table first
add the hub when it has nothing to search  leave it out
```

---

## The layers

```
SHELL        launcher · settings · keyboard · appstore
APPS         notes files photos camera music video contacts dialer messages
             clock calendar tasks expenses pdf qr recorder rss calc translate
FOUNDATION   core · design · qa · templates · suite · hub · unisearch
             interop-tests · vault · reader-engine · web-store · index
             appstore-catalog
OTHER        .github (org profile) · os (this page) · WorkSpace · github.io (website)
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
| **Launcher** | 57 files, five screens, At a Glance, hub search — release build blocked on the signing secret |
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

**Vault** — the crypto lives inside Notes today; the repository holds a working app
**Sampark** — contacts, dialer and messages as one Kotlin app
**Gallery** — superseded by Photos, kept for the archive

---

## Feature matrix against stock Android

| Stock Android feature | Nijatva | Notes |
|---|---|---|
| Material You dynamic colour | **yes** | launcher and settings; the rest follow as they migrate |
| Home-screen glance block | **yes** | time, date, next alarm. Calendar is blocked on a permission |
| App drawer with search | **yes** | local, plus a hub that searches inside notes, files and photos |
| Long-press shortcuts | **yes** | `QuickActions.kt` |
| Folders, dock, widgets | **yes** | |
| Quick Settings shade | **partial** | the launcher has its own; the system one is Android's |
| Recents / overview | **no** | needs `PACKAGE_USAGE_STATS`, which the policy already allows |
| Adaptive icon masks | **partial** | `IconShapes.kt`, not confirmed against the system mask |
| Wallpaper-based theming | **yes** | Material You, API 31+ |
| Google apps | **no** | by design — nothing to sign into |

---

## Known problems, today

A page that lists only successes is a page nobody trusts.

| Repository | Problem | Cause |
|---|---|---|
| **launcher** | release build fails | `KeytoolException: Failed to read key nijatva` — the signing secret |
| **templates** | "the generated files are well formed" fails | the check ran against the repo root, not `template/` — fixed, needs a run |
| **calc** | CI fails | cloned `nijatva/no-gms-check`, which does not exist — fixed, needs a run |
| **index** | "Crawl and pack" fails | under investigation |
| **clock** | `verify-indexed` fails | historical: it ran before the APK was attached |
| **.github, os, sampark, interop-tests, appstore-catalog** | no CI | no workflow |

**34 of 45 repositories are green.**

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
